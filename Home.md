# Public Edge Manager Wiki

Public Edge Manager selects healthy public Kubernetes ingress edges and serves
the authoritative DNS answers that direct clients to them. It bases publication
on live readiness, reachability, Gateway, capacity and application-probe
evidence rather than a static address list.

## Documentation

- [Architecture and decision model](Architecture-and-decision-model)
- [Installation and configuration](Installation-and-configuration)
- [Operations and security](Operations-and-security)
- [Releases and artifact verification](Releases-and-artifact-verification)

For the five-minute introduction, supported artifacts and contribution links,
start with the [repository README](https://github.com/public-edge/public-edge-manager#readme).

## Product boundary

Public Edge Manager owns candidate discovery, eligibility, deterministic
selection, authoritative DNS and optional publication adapters. It does not
configure provider routers, NAT, BGP, certificates, application routes or raw
telemetry storage.

Runtime state belongs to Kubernetes. GitHub contains source, desired changes,
release evidence and actionable issues—not private topology or bulk telemetry.
