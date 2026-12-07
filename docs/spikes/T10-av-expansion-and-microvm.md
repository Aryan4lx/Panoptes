# T10 spike: AV expansion + container isolation R&D - status: RESEARCH (not yet built)

Date: 2026-12-07. Trigger: user R&D pass - "look at https://www.youtube.com/watch?v=lOqIh3iZy6U
for ways to improve, research more good AVs, and ways to activate ESET". Video identified as
NetworkChuck's Docker Sandboxes episode (micro-VM sandboxing, sponsored by Docker).

## 1. What the video actually is, and what transfers

The video is about **Docker Sandboxes** (`sbx` CLI): every AI-agent session runs in a dedicated
micro-VM with its own kernel and a private Docker daemon, "no path back to the host", fast cold
starts. Primary source: https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes

What transfers to Panoptes and what does not:

| Video idea | Transfer? |
|---|---|
| Per-session micro-VM isolation (hardware boundary) | **Yes, partially** - our engine containers scan untrusted malware with root privileges on a shared kernel. gVisor gives a kernel-boundary without nested virt (section 2). Docker Sandboxes itself is an agent-session product - not usable as a malware-scanning isolation layer. |
| Disposable environment per run | **Already have it** - MMS backends run each scan in an ephemeral container that is destroyed after. Nothing to add. |
| Security boundary defined by infrastructure, not by the workload | **Already have it partially** (compose-defined mounts/network); the missing layer is kernel isolation + capability stripping (sections 2-3). |
| Full docker-in-sandbox for coding agents | Not our problem - irrelevant to Panoptes. |

## 2. gVisor (`runsc`) - kernel isolation for the engine containers

**The gap today:** engine containers run as root on the deployment VM's kernel. AV engines do
untrustworthy things with untrusted samples (emulation, unpacking, format parsing). A single
kernel bug reachable from a sample or from the engine = host compromise. The VM boundary
(.26 ESXi guest) is one layer; containers currently add none.

**Proposal:** install gVisor and pin scan containers to it. runsc implements the Linux ABI in
userspace, intercepting every syscall - the container never talks to the real kernel. Unlike
Firecracker/Kata it needs **no nested virtualization** (ptrace platform works on any Linux),
so it runs on the ESXi guest as-is.

Install (Ubuntu guest):

    curl -fsSL https://gvisor.dev/gvisor.key | sudo gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
    echo "deb [signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" | sudo tee /etc/apt/sources.list.d/gvisor.list
    sudo apt-get update && sudo apt-get install -y runsc
    sudo runsc install                     # registers runsc in /etc/docker/daemon.json
    sudo systemctl restart docker

Compose (per engine service):

    services:
      clamav-scanner:
        runtime: runsc

**Risks / caveats (be honest before adopting):**
- Per-engine smoke test required. Engines that load kernel modules will fail under runsc -
  KESL may try to load its real-time-protection module even in scan-only use; Dr.Web configd
  uses inotify (supported by gVisor, but verify). Fallback: pin failing engines to default runc,
  keep runsc only for engines that pass. The isolation win does not need 100% coverage.
- CPU/mem overhead roughly 10-30% per scan; sample mounts and docker exec work under runsc.
- Vendor DB updates inside the container (freshclam, drweb updater, KESL update) must still
  work under runsc's network stack - same smoke test covers it.

**Test protocol (when scheduled):** install runsc on .26, set `runtime: runsc` on clamav only,
`e2e clamav`, then one engine per day up the stack (drweb -> escan -> mcafee -> padvish -> kes
-> eset). Any engine that fails: revert that service, note it here.

Kata Containers is the heavier alternative (true micro-VM per container) but requires the ESXi
guest to be given hardware-assisted virtualization ("Expose hardware-assisted virtualization"
checkbox) - only worth it if gVisor proves too leaky or slow. Not recommended first.

## 3. Cheap hardening bundle (independent of gVisor)

Apply to every engine service regardless of runtime:

```yaml
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    read_only: false            # most engines write state dirs; start permissive, tighten per engine
    tmpfs: [/run, /tmp]
```

`cap_drop ALL` + `no-new-privileges` is the 80/20: engines run their daemons as root but none of
them legitimately need privileged capabilities (setuid, raw sockets, module loading) for
scan-only operation. Same per-engine smoke test gates it.

## 4. New engine candidates (researched 2026-12-07, reachability tested from the deployment network)

Ranked by value/effort:

### 4.1 Sanesecurity third-party ClamAV signatures - free, no new engine (best ratio)
- `clamav-unofficial-sigs` ecosystem (https://sanesecurity.com/usage/linux-scripts,
  https://github.com/extremeshok/clamav-unofficial-sigs) adds hourly-updated phishing/scam/
  malware signature DBs (`.ndb`/`.hsb`/`.ldb`) from Sanesecurity + MalwarePatrol-class feeds
  on top of base ClamAV. sanesecurity.com reachable from the deployment network (HTTP 200).
- Integration point: `MalwareMultiScan.Backends/Dockerfiles/Clamav.Dockerfile` - COPY the
  third-party DBs into `/var/lib/clamav/` next to the vendored CVDs (same pattern as
  `vendor/clamav/*.cvd`), plus a daily fetch loop in the entrypoint before `freshclam -d`
  and a `clamd` reload after fetch. Baseline ClamAV misses large amounts of email/phishing
  malware; these DBs are exactly the missing slice.
- Effort: ~half a day including e2e. Zero licensing.

### 4.2 VBA32 Console Scanner for Linux (VirusBlokAda, Belarus) - free-ish, independent engine
- Real Linux CLI product, documented with full flag table
  (https://distribution.anti-virus.by/storage/docs/en/Vba32%20User%20Guide.pdf - host
  reachable). Invocation: `vba32w.exe [paths] [/M=3 /AF /HA=2 /AR /R+ ...]`, suspects moved
  to `/var/virus` by default. Genuinely independent signature base (the SandboxEscape/
  DarkVortex-class AVs VT lists as "VBA32").
- **Limit:** demo mode (no key) still detects but **updates only once** - then frozen bases,
  same class as our Defender/KES-frozen engines. Free trial keys are issued via the vendor's
  web form (anti-virus.by) when they answer; otherwise it is a once-frozen bonus engine.
- Verdict: worth a small spike only if we want another free independent engine; accept the
  frozen-DB caveat up front or chase a trial key first.

### 4.3 WithSecure Linux Security 64 (ex-F-Secure) - paid, alive, reachable
- Product alive and actively updated (Linux Security 64, changelogs show 26.x in 2026);
  official CLI scanning documented
  (https://support.withsecure.com/userguides/product.html?business/linux-protection/latest/en/scanning_manually-latest-en);
  downloads at https://support.withsecure.com/en/download/linux-security - reachable from the
  deployment network (HTTP 200, tested 2026-12-07).
- Licensing: subscription key from a reseller license certificate -> WithSecure Elements
  Security Center portal account. No frictionless self-serve trial like ESET/Kaspersky;
  trial goes through a form or reseller. Finnish vendor, no regional blocking observed.
- Verdict: good next *paid* engine (strong independent detection, clean Linux CLI), but only
  after ESET is settled - ESET's trial path is cheaper to operate.

### 4.4 Rejected / dead ends (do not revisit without new evidence)
- **Sophos (SAVDI / savscan / Sophos Protection for Linux):** sophos.com times out from the
  deployment network entirely - dead candidate in our region, same class as other vendors
  that refuse this network.
- **Bitdefender Antivirus Scanner for Unices (bdscan):** discontinued years ago; binaries
  circulate but DATs no longer update -> frozen-DB engine with a dead vendor. Skip.
- **Avira scancl / Avast Linux:** both product lines discontinued; no current Linux CLI
  product exists. Skip.
- **KVRT (Kaspersky Virus Removal Tool):** already spiked - T9, parked (update edge
  unreachable from this network). No change.
- **MetaDefender Core / ReversingLabs:** exactly this product category (local multi-engine)
  but enterprise-priced; we already have the architecture, we are just short engines.
- **Linux Malware Detect (maldet):** wraps clamscan with its own sigs - becomes redundant
  once Sanesecurity DBs are loaded (its own sigs are small and web-shell-focused). Optional
  at best.

## 5. ESET activation - the three legitimate paths

Product reminder: Panoptes installs `efs.x86_64.bin` = **ESET Server Security for Linux**
(business line). Activation is `lic --key <KEYCODE>`; what matters is the *type* of keycode.

### 5.1 Free business trial (works today, zero cost) - recommended default
- `eset.com/us/business/trial` (or any regional ESET site - www.eset.com reachable from the
  deployment network, HTTP 200, tested 2026-12-07). Portal account + form -> 30-day full
  keycode for business products including Server Security. Renewable by registering new
  trial accounts (same operating model as our Kaspersky trial keys - documented in
  LICENSES.md). The set-key flow (`./scripts/panoptes.sh set-key eset <KEY>` -> rebuild)
  is already wired and waiting.

### 5.2 Buying a keycode in rial from Iranian resellers
- Verified offers (2026-12-07): inod.site sells "ESET Server Security" network licenses from
  ~1,880,000 Toman, delivered via their support channel, claims to be ESET's representative
  in Iran (self-reported; e-trust emblem, since 2009). Similar shops: irnod32.com,
  esetshop.ir ("نماینده انحصاری"), shop.parandco.com. A Kaspersky-pattern purchase: pay in
  rial, receive a business keycode.
- **Critical detail:** these shops mostly list *Windows* Server products. When buying, state
  explicitly that the keycode must activate **ESET Server Security for Linux** (business
  seat in the ESET PROTECT ecosystem - keycodes are per-seat and cross-platform there, so a
  server-seat keycode should activate EFS; confirm with the shop before paying).
- Consumer NOD32 keys sold everywhere cheaply (ESET HOME Security line) will **not** activate
  EFS - different product family. This is exactly what happened with the earlier blocked
  key (C67DA... had a 1-activation restriction - consumer-shaped).

### 5.3 On "free keys lying around the internet"
Not a path worth taking, briefly why: leaked/listed keycodes get blacklisted by ESET's
activation servers within days (the scanner would die mid-operation and the deployment IP
risks an activation ban), and the key-leak sites themselves are a well-known malware
distribution vector - the last thing a malware-scanning box needs. The 5.1 trial path gives
the same outcome (working ESET engine, fresh keys every 30 days) for free and legitimately.
No piracy route is documented here on purpose.

## 6. Decisions / next actions (proposed order)

1. **Sanesecurity DBs into the ClamAV engine** (4.1) - free detection uplift, half a day.
2. **ESET via business trial keycode** (5.1) - user registers at eset.com/business/trial,
   `set-key eset <KEY>` already wired; ESET backend starts scanning.
3. **gVisor smoke test** (2) - one engine at a time on .26; keep runc fallback per engine.
4. **Hardening bundle** (3) - cap_drop/no-new-privileges rollout after the gVisor test (same
   test protocol gates both).
5. Optional: VBA32 spike (4.2) for another free independent engine; WithSecure (4.3) as the
   next paid purchase decision.

Open question for the user: none blocking - 1 and 2 are user-side actions (register trial),
3-4 are mine when scheduled on .26.
