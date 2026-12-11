# Welcome to the SCMPi Workstream

**SCMPi (Secure Control Management Plane)** is an open workstream of the [OCP OpenRMC Subproject](https://github.com/opencomputeproject/OCP-HM-OpenRMC-DM/wiki), under the OCP Hardware Management Project.

SCMPi defines an open, vendor-neutral, trust-anchored control plane for AI and high-density data center infrastructure. Where OpenRMC defines how a rack is **managed** (monitoring, telemetry, Redfish APIs, operational policy and scaling from rack to POD), SCMPi defines how a rack is **coordinated with trust**: given verified device state, which authority may act, how actions compose across control domains, and how every outcome is proven.

SCMPi was announced at the OCP Global Summit 2026 (October 13, 2026) and was established as an OpenRMC workstream in November 2026. The workstream builds on existing OCP and industry standards, including Caliptra, OCP S.A.F.E., DMTF SPDM, MCTP, PLDM and Redfish, and does not reinvent them.

> **Please do not submit any confidential information to the SCMPi workstream.** All presentation materials, proposals, meeting minutes and recordings are published on this wiki and are open to the public in accordance with the OCP Bylaws and IP Policy, available on the [OCP Policies page](https://www.opencompute.org/about/ocp-policies). All contributions are made under the OCP contribution license.

---

## Contents

- [Co-Leads](#co-leads)
- [Get Involved](#get-involved)
- [Meetings](#meetings)
- [Why SCMPi](#why-scmpi)
- [Scope](#scope)
- [Use Cases](#use-cases)
- [Relationship to OpenRMC](#relationship-to-openrmc)
- [Roadmap](#roadmap)
- [Documents](#documents)
- [Presentations and Other Documents](#presentations-and-other-documents)
- [Founding Companies](#founding-companies)
- [Meeting Recordings](#meeting-recordings)

---

## Co-Leads

| Role | Name | Company |
|---|---|---|
| Workstream lead | *[Name]* | AMI |
| Workstream co-lead | *[Name]* | Lattice Semiconductor |
| Operator co-lead | *To be nominated* | — |

Workstream leads report to the OpenRMC Subproject leads. Leadership is nominated by SCMPi contributors and confirmed through the OpenRMC process.

---

## Get Involved

SCMPi is open to all OCP participants, including cloud and enterprise operators, silicon and root-of-trust suppliers, BMC and firmware vendors, OEMs, ODMs and system integrators.

- **Mailing list:** join the SCMPi group at [ocp-all.groups.io/g/ocp-scmp](https://ocp-all.groups.io/g/ocp-scmp/) to receive meeting invitations, agendas and discussion threads.
- **Workstream page:** [Secure Control Management Plane on opencompute.org](https://www.opencompute.org/projects/hardware-management/openrmc/secure-control-management-plane/).
- **Repository:** [OCP-HM-OpenRMC-SCMPi](https://github.com/opencomputeproject/OCP-HM-OpenRMC-SCMPi) for the charter, use cases, profiles and specification drafts.
- **Contribute:**
  1. Sign the OCP Contributor License Agreement (CLA) for your organization, if not already in place.
  2. Subscribe to the mailing list and attend the workstream calls.
  3. Propose use cases, specification text or reference integrations by opening an issue or pull request in the repository.
  4. Comment on working documents linked in the [Documents](#documents) section.
- **Parent project:** SCMPi topics are also reported at the monthly [OpenRMC](https://github.com/opencomputeproject/OCP-HM-OpenRMC-DM/wiki) call.

---

## Meetings

| Item | Details |
|---|---|
| Inaugural call | December 3, 2026 |
| Regular cadence | *To be confirmed by the workstream; will be published here and on the mailing list once meetings are regularized* |
| Calendar and dial-in | [SCMPi workstream page calendar](https://www.opencompute.org/projects/hardware-management/openrmc/secure-control-management-plane/) (synchronized from the groups.io calendar) |
| Agenda and minutes | *[Link to shared agenda and minutes document]* |

Meetings are recorded via audio and video. By participating, you consent that these recordings may be made publicly available. Recordings are listed under [Meeting Recordings](#meeting-recordings).

---

## Why SCMPi

AI infrastructure now operates as one interdependent system. Clusters exceed 100,000 accelerators, rack power is approaching one megawatt, and every element in the rack (GPU, CPU, DPU, NIC, management controllers, power shelves, cooling units) carries its own firmware and trust state. A decision made at one element now has consequences across the rack, the cluster and the facility.

Today, several areas of infrastructure control remain unspecified or vendor-specific:

| Gap | What SCMPi defines |
|---|---|
| **Bring-up above the device boundary is unspecified** | The control authority and the attestation-gated bring-up sequence that govern how a rack is booted, verified and supplied with firmware |
| **Control interfaces are fragmented** | A standard control authority interface and delegation model, so compliant implementations are interchangeable |
| **Attestation stops at the device boundary** | How component identities compose into a verifiable trust chain at rack and POD level |
| **Recovery, ownership and revocation are undefined across vendors** | Trusted recovery, ownership transfer and revocation as open, verifiable interfaces |
| **Facility controllers are reached over unauthenticated protocols** | Minimum secure transport, identity and command authorization for CDUs, power shelves, PDUs and leak detection controllers |
| **Long-lived hardware faces post-quantum risk** | Crypto agility and PQC readiness requirements for firmware signing, device identity and evidence |

### Operating loop

Every SCMPi scenario follows the same loop:

```
State  ──►  Policy  ──►  Action  ──►  Verified outcome
  ▲                                         │
  └─────────────── signed evidence ─────────┘
```

Verified trust state is a first-class input to every decision, and every authorized action is confirmed and recorded as signed evidence.

---

## Scope

### In scope

SCMPi acts only where a decision depends on a change in **trust state**: identity, attestation, authorization or custody.

- Device identity and attestation as inputs to rack and POD control decisions
- Attestation-gated rack bring-up and signed bring-up records
- Measured firmware delivery, update staging, post-update measurement and anti-rollback
- Trusted, cross-vendor recovery and re-admission
- Trust admission criteria for composed systems and for reassignment of pooled resources (including CXL memory)
- As-built topology attestation and substitution detection
- Ownership and custody transfer across the hardware lifecycle
- Security properties of component-to-component and facility-controller interfaces
- Telemetry provenance and tamper-evident failure evidence
- Trust-state change events for the OpenRMC telemetry interfaces
- Crypto agility and post-quantum cryptography requirements, referencing PQC as adopted in SPDM, Caliptra and TLS

### Out of scope

These areas remain with OpenRMC or other OCP projects:

- Rack manager hosting, deployment and migration
- Controller hardware selection
- Power, thermal and cooling behavior, including setpoints, leak response and power capping
- Predictive failure models and workload-aware optimization
- Northbound API definition (SCMPi contributes trust-state event definitions only)
- Security of AI agents in the management stack (an optional SCMPi profile may be offered to OpenRMC)
- New cryptographic mechanisms or protocols

### Implementation model: roles, not a product

SCMPi is specified as a set of roles with conformance criteria. Like SPDM or secure boot, it is realized in a distributed way across existing rack elements and mandates no single implementation.

| Role | Responsibility | Typically realized in |
|---|---|---|
| **Trust source** | Provides identity, measurement and attestation | Roots of trust (Caliptra, OCP openPRoT) using SPDM |
| **Control authority** | Evaluates policy against verified state and authorizes actions | OpenRMC rack manager (firmware, host or container) |
| **Enforcement point** | Carries out quarantine, image delivery, trusted recovery and secure command acceptance | BMCs, fabric manager, power shelf, CDU controllers |
| **Evidence consumer** | Uses attested state and signed records | Orchestrators, operators, auditors |

### Deliverables

- **Normative:** SCMPi profiles, state models and authority semantics, with conformance criteria for each role
- **Non-normative:** co-validated reference realizations across a root of trust, a BMC and an OpenRMC rack manager
- **Conformance:** a means for a vendor to claim that its root of trust, BMC, fabric manager or rack manager meets an SCMPi role profile

Deliverables are published within the OpenRMC reference architecture.

---

## Use Cases

The charter defines ten initial use cases. Use cases 2, 6 and 8 are proposed as the first co-validated reference realizations.

| # | Use case | SCMPi decision |
|---|---|---|
| 1 | Coordinated accelerator management | Rack-wide trust verdict: hold, isolate or proceed degraded |
| 2 | **Verified rack bring-up** | Attestation gates admission; signed bring-up record |
| 3 | Trusted firmware streaming | Measured image bound to an attested requester |
| 4 | Cross-vendor trusted recovery | Detect, permit, restore, re-verify |
| 5 | Trusted communication with facility-interface controllers | Secure transport and authorized control commands (see tiers below) |
| 6 | **Firmware update orchestration** | Attested staging, post-update measurement, anti-rollback |
| 7 | Composing a trusted system | Trust admission criteria for composed resources |
| 8 | **Reassignment of pooled resources** | Eligibility after verified sanitization and re-attestation |
| 9 | As-built topology verification | Signed topology manifest; substitution detection |
| 10 | Ownership and custody | New anchors, key revocation and erasure at each handover |

In every use case, SCMPi decides only the trust element. Operational actions (isolation, sequencing, scheduling, allocation, link discovery) remain with OpenRMC, the fabric manager or the orchestrator.

### Use case 5: facility-interface controller tiers

| Tier | Description |
|---|---|
| Tier 0 | Legacy equipment behind a gateway on an isolated link; secure interface northbound, listed register writes only |
| Tier 1 | Native secure transport: Redfish over TLS, Modbus/TCP Security, BACnet Secure Connect, SNMPv3 |
| Tier 2 | Native secure transport plus device identity and attested firmware |

---

## Relationship to OpenRMC

SCMPi is a chartered workstream of OpenRMC rather than a separate subproject, so that the industry has one rack management and control model instead of two. OpenRMC provides the reference realization of the SCMPi control authority role.

| Area | OpenRMC | SCMPi role |
|---|---|---|
| Operational policy and automated response | Owns | Trust state as an input only |
| Power, thermal and cooling behavior | Owns | None |
| AI agent security | Owns | None claimed; optional profile offered |
| Implementation, hosting, controller hardware | Owns | Role conformance criteria only |
| Telemetry and northbound APIs | Owns | Trust-state change event definitions |
| Predictive failure analysis and health | Owns | Telemetry provenance; tamper-evident evidence |
| Firmware update | Shared | Attested staging, measurement, anti-rollback |
| Recovery and self-healing | Shared | Trust-changing recovery and re-admission |
| Component-to-component interfaces | Shared | Security properties of interfaces |
| Topology and POD representation | Shared | As-built attestation; substitution detection |

Shared areas are reviewed jointly by OpenRMC and SCMPi. Liaison with the OCP Security Project and DMTF is coordinated through OpenRMC.

---

## Roadmap

*Tentative; subject to workstream agreement.*

| Timeframe | Milestone |
|---|---|
| Q4 2026 | Inaugural call (December 3); OpenRMC presentation (December 8); agree meeting cadence and leadership; begin use case review |
| OCP EMEA Summit, April 6–8, 2027, Hamburg | Charter progress and community use cases; specification outline and first profile drafts |
| OCP APAC Summit, August 2027, Taipei | Draft profiles for community review; reference realization progress |
| OCP Global Summit, October 4–7, 2027, San Francisco | Target SCMPi specification v1.0 and a co-validated reference realization demonstration |

---

## Documents

### Contributions

*None yet. Approved contributions will be listed here.*

### Working Documents

| Document | Description | Status |
|---|---|---|
| [SCMPi Charter v0.1](https://github.com/opencomputeproject/OCP-HM-OpenRMC-SCMPi) | Scope, use cases, boundary with OpenRMC and governance | Accepted by OpenRMC leadership, November 2026 |
| Use case descriptions | Detailed write-ups for use cases 1–10 | *Planned* |
| Facility-interface controller profile | Tiers and requirements for use case 5 | *Planned* |
| Pooled resource eligibility criteria | Requirements for use case 8 | *Planned* |
| Crypto agility and PQC requirements | Cross-cutting requirements | *Planned* |
| Role conformance criteria | Conformance for each SCMPi role | *Planned* |

### Related Standards

| Standard | Relevance to SCMPi |
|---|---|
| DMTF Redfish and PLDM | Expose platform state and manage the platform |
| DMTF SPDM and MCTP | Authenticate, measure and carry management traffic |
| Caliptra and OCP openPRoT | Device roots of trust |
| OCP S.A.F.E. | Independent firmware-security assurance |
| NIST SP 800-193 | Platform firmware resiliency |
| NIST FIPS 203, 204, 205 | Post-quantum algorithms (ML-KEM, ML-DSA, SLH-DSA) |

### Open Source Repositories

| Repository | Description |
|---|---|
| [OCP-HM-OpenRMC-SCMPi](https://github.com/opencomputeproject/OCP-HM-OpenRMC-SCMPi) | SCMPi charter, profiles and specification drafts |
| [Rack-Manager](https://github.com/opencomputeproject/Rack-Manager) | OpenRMC open-source rack manager (reference realization of the control authority role) |

---

## Presentations and Other Documents

### External Presentations

| Date | Event | Title | Materials |
|---|---|---|---|
| October 13, 2026 | OCP Global Summit 2026, San Jose | Lattice and AMI keynote: launch of the SCMP workstream | *[Recording]* · *[Slides]* |

### Community Presentations

| Date | Forum | Title | Materials |
|---|---|---|---|
| December 8, 2026 | OpenRMC monthly call | SCMPi charter and boundary with OpenRMC | *[Slides]* |

---

## Founding Companies

SCMPi launched with the following founding companies, each bringing expertise across silicon, firmware, manufacturing and operations:

AMD · AMI · Arm · ASPEED · Intel · Jabil · Lattice Semiconductor · Microsoft · NXP

Companies that join the workstream are listed here once they have confirmed their participation.

---

## Meeting Recordings

| Date | Recording | Agenda / documents |
|---|---|---|
| December 3, 2026 | *[Recording]* | Inaugural call: welcome, purpose and scope, charter walkthrough, next steps |
