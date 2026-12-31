### Layer 9 Ops

**Network diagnostics and infrastructure that keeps working.**

I find out why things are slow when every dashboard says they're fine —
and fix it with evidence, not guesses.

---

**What I do**

- **"Why is it slow?" investigations** — intermittent throughput drops, latency spikes, flaky connections between data centers and providers
- **Network monitoring that answers real questions** — synthetic probes, automatic incident snapshots, Telegraf + InfluxDB + Grafana
- **Provider selection and migration by measurement** — test before you move, compare before and after, keep a rollback path
- **Hardening and resilience** — origin behind a CDN, firewall allow-lists, key-only SSH, health-checked failover
- **Ops tooling that stays boring** — log pipelines without leaked secrets, config backups with encrypted secrets, Ansible roles tested in CI

**Case studies**

| | Problem | Result |
|---|---|---|
| [01](https://github.com/layer9ops/case-studies/tree/main/case-01-intermittent-throughput) | Ping was green, throughput was dead | 20–80 → 250–450 Mbit/s; failed probes 5% → 0% |

**Tools**

| | What it does |
|---|---|
| [pathwatch](https://github.com/layer9ops/pathwatch) | Scheduled network path probes with automatic incident snapshots. Bash + systemd, optional Grafana. |
| [vps_baseline](https://github.com/layer9ops/ansible-role-vps-baseline) | Ansible role: safe baseline for a fresh VPS — key-only SSH with a lockout guard, ufw, BBR, auto-updates. |
| [infra-backup](https://github.com/layer9ops/infra-backup) | Back up server configs to git over SSH, secrets encrypted with sops + age. |
| [logtidy](https://github.com/layer9ops/logtidy) | Docker logs via Fluent Bit: secrets masked, tracebacks joined, files finalized when containers stop. |

**Writing**

- [Ping was green, throughput was dead](https://dev.to/layer9ops/ping-was-green-throughput-was-dead-catching-an-intermittent-network-problem-between-two-vps-c86) — catching an intermittent network problem between two VPS providers (dev.to)
- [Readable, secret-free Docker logs with Fluent Bit, and the traps on the way](https://dev.to/layer9ops/readable-secret-free-docker-logs-with-fluent-bit-and-the-traps-on-the-way-4ep6) — masking, multi-line events, replicas sharing one file, and a timer that silently stopped (dev.to)

**Stack**

Linux · TCP/IP · BBR · mtr · iperf3 · Docker · Fluent Bit · Lua · Python · bash · systemd · Ansible · GitHub Actions · Telegraf · InfluxDB · Grafana · sops + age · ufw · CDN

---

<sub>Why "Layer 9"? Layers 1–7 are the OSI model. Layer 8 is the user. Layer 9 is the business — budgets, priorities, and the cost of downtime. Good network work has to make sense on all of them.</sub>
