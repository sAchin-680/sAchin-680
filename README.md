<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=transparent&height=120&text=Sachin%20Indwar&fontSize=48&fontAlignY=40&desc=Software%20engineer%20%C2%B7%20open%20source&descSize=18&descAlignY=75&fontColor=e6edf3" />
  <img width="100%" alt="Sachin Indwar, software engineer and open source contributor" src="https://capsule-render.vercel.app/api?type=transparent&height=120&text=Sachin%20Indwar&fontSize=48&fontAlignY=40&desc=Software%20engineer%20%C2%B7%20open%20source&descSize=18&descAlignY=75&fontColor=1f2328" />
</picture>

<div align="center">

I build and fix infrastructure software: databases, consensus, observability.

[![Email](https://img.shields.io/badge/Email-mrmister680%40gmail.com-informational?style=flat-square&logo=gmail&logoColor=white)](mailto:mrmister680@gmail.com)

</div>

---

## About me

I like infrastructure that stays boring under pressure: systems that explain their own
failures, recover without a human, and don't surprise the people on call. I want bugs
reproducible from a seed, not caught by a lucky log line. I write Go and Rust, and most of my
work goes upstream, where one fix reaches everyone who runs the tool.

## Upstream

<!-- UPSTREAM-SUMMARY:START -->
**49 pull requests merged across 8 projects:** [Podman Desktop](https://github.com/podman-desktop/podman-desktop/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (25) · [Grafana](https://github.com/grafana/grafana/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (11) · [Turso](https://github.com/tursodatabase/turso/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (4) · [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (3) · [AWS CDK](https://github.com/aws/aws-cdk/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (2) · [Kubernetes](https://github.com/kubernetes/kubernetes/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (2) · [kind](https://github.com/kubernetes-sigs/kind/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (1) · [Node Feature Discovery](https://github.com/kubernetes-sigs/node-feature-discovery/pulls?q=is%3Apr+author%3AsAchin-680+is%3Amerged) (1)

[See all merged](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AsAchin-680+-user%3Aobservax-io+-user%3Asachin-680+-repo%3Ahashicorp%2Fterraform-provider-aws+-repo%3Ajaegertracing%2Fjaeger+-repo%3Ajuspay%2Fhyperswitch-control-center&type=pullrequests) · [23 more in review](https://github.com/search?q=is%3Apr+is%3Aopen+author%3AsAchin-680+-user%3Aobservax-io+-user%3Asachin-680+-repo%3Ahashicorp%2Fterraform-provider-aws+-repo%3Ajaegertracing%2Fjaeger+-repo%3Ajuspay%2Fhyperswitch-control-center&type=pullrequests), including 8 in Kubernetes
<!-- UPSTREAM-SUMMARY:END -->

**Highlights**

- **Turso** — in the MVCC engine, a checkpoint that ran while another was in progress did nothing but still reported success, with the data left only in the log. Switching to WAL mode at that moment could crash the commit in progress. Both now return `Busy` ([#12573](https://github.com/tursodatabase/turso/pull/12573)).
- **Kubernetes** — fixed a flaky GPU test in Kubernetes CI. containerd kept cancelling the pull of its 3.9 GB CUDA image, so runs hit the 30-minute timeout, and even passing runs spent up to 24 minutes pulling. On amd64 the test now uses a 90 MB image that has everything it needs. Backports to release branches are open ([#142802](https://github.com/kubernetes/kubernetes/pull/142802)).
- **Grafana** — stacked time series could render the same data differently depending on what loaded first: after a time range change, a series whose values flipped sign stopped stacking with the others until stacking was toggled off and on. The panel now rebuilds its stacking when the data calls for it ([#134791](https://github.com/grafana/grafana/pull/134791)).

<!-- UPSTREAM-RECENT:START -->
**Recently merged**

- **Kubernetes** — [kubelet: stop image GC from pruning pulled records of in-use and pinned images](https://github.com/kubernetes/kubernetes/pull/142801) · Dec 2026
- **Grafana** — [Graphite: Refresh the annotation preview after an edit](https://github.com/grafana/grafana/pull/140665) · Dec 2026
- **Node Feature Discovery** — [test/e2e: retry worker DaemonSet updates on conflict](https://github.com/kubernetes-sigs/node-feature-discovery/pull/2694) · Dec 2026
<!-- UPSTREAM-RECENT:END -->

## Things I've built

- **[Raft KV store with deterministic simulation testing](https://github.com/sAchin-680/Distributed-KV-Store-with-Raft-Deterministic-Simulation-Testing)** (Go) — a linearizable key/value store on Raft I wrote from the paper, including snapshots and joint-consensus membership changes. A deterministic simulator controls time and the network, injects partitions and crashes, and replays any failure from a single seed. It caught 4 real consensus bugs, and the 10,000-seed campaign (1.7 billion events, 83 simulated hours in under 4 minutes) now runs clean. CI plants 25 known Raft bugs and fails unless the tests catch every one. Rolling upgrades on Kubernetes under load pass Porcupine's linearizability check.
- **[eBPF observability agent](https://github.com/sAchin-680/eBPF-observability-agent)** (Go) — HTTP/HTTPS request tracing with no changes to the traced app. It hooks the kernel and TLS libraries (OpenSSL, Go `crypto/tls`) and exports OpenTelemetry traces and metrics. Adds +0.65 ms p50 latency at 1,000 req/s and starts dropping events somewhere between 8,000 and 12,000 events/s. CI runs one build on three kernels in QEMU, and it deploys as a Kubernetes DaemonSet with canary rollouts through ArgoCD.

## Toolbox

|                                |                                                |
| ------------------------------ | ---------------------------------------------- |
| **Languages**                  | Go, Rust, Python, TypeScript                   |
| **Data**                       | PostgreSQL, SQLite, Redis, Kafka               |
| **Testing**                    | Deterministic simulation, differential testing |
| **Systems**                    | Linux, eBPF, gRPC                              |
| **Containers & orchestration** | Kubernetes, Docker, Helm                       |
| **Cloud, IaC & CI/CD**         | AWS, Terraform, GitHub Actions, ArgoCD         |
| **Observability**              | OpenTelemetry, Prometheus, Grafana, Jaeger     |

## GitHub activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sAchin-680/sAchin-680/output/stats-dark.svg" />
    <img height="150" alt="GitHub stats" src="https://raw.githubusercontent.com/sAchin-680/sAchin-680/output/stats-light.svg" />
  </picture>
  &nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sAchin-680/sAchin-680/output/top-langs-dark.svg" />
    <img height="150" alt="Top languages" src="https://raw.githubusercontent.com/sAchin-680/sAchin-680/output/top-langs-light.svg" />
  </picture>
  <br /><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sAchin-680/sAchin-680/output/streak-dark.svg" />
    <img alt="GitHub streak" src="https://raw.githubusercontent.com/sAchin-680/sAchin-680/output/streak-light.svg" />
  </picture>
</div>

---

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=sAchin-680&style=flat-square&color=grey&label=Profile+views)

</div>
