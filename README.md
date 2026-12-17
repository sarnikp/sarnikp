### Hi, I'm Patryk 👋

**I build open-source tools for defending industrial control systems (OT/ICS).**

<!-- PLACEHOLDER: add your current role, focus area or what you're looking for, e.g. "OT security engineer | open to ICS security roles" -->

This profile is a connected portfolio of **14 defensive OT security projects**. Together they cover the
whole defender's loop on an industrial network: build a realistic lab, know what's on the network,
detect attacks, assess the design against IEC 62443, and train the people who respond. Every project
is lab-only, uses fictional plants and synthetic data, and is tested in CI.

---

## 🗺️ How the projects fit together

```mermaid
flowchart LR
  subgraph LAB["🧪 Lab & data"]
    lab["ot-lab-in-a-box"]
    ds["ics-traffic-dataset"]
    ref["ot-reference-architecture"]
  end
  subgraph DET["🛡️ Visibility & detection"]
    inv["ot-asset-inventory"]
    rules["ics-detection-rules"]
    ad["ics-anomaly-detector"]
    hp["ics-process-honeypot"]
  end
  subgraph ASSESS["📐 Assessment & hardening"]
    adv["ics-advisory-tracker"]
    a62443["iec62443-assessor"]
    seg["ot-segmentation-validator"]
    opc["opcua-security-auditor"]
    st["plc-st-linter"]
  end
  subgraph TRAIN["🎓 Threat intel & training"]
    inc["ics-incident-attack-mapping"]
    ctf["ics-ctf-and-tabletops"]
  end

  lab -- "captures" --> inv
  lab -- "test bed" --> rules
  ds -- "labeled train/test PCAPs" --> ad
  inv -- "assets.csv" --> adv
  ref -- "zones & conduits" --> a62443
  ref -- "zones & conduits" --> seg
  inc -- "real-world TTPs" --> ctf
```

---

## 🧪 Lab & data: a safe place to practise

| Project | What it is |
|---|---|
| [**ot-lab-in-a-box**](https://github.com/sarnikp/ot-lab-in-a-box) | A complete ICS lab on one laptop with Docker Compose: OpenPLC runtimes, a live simulated water plant, HMI, historian and Purdue-model zones behind one firewall. Speaks Modbus, S7comm, DNP3, EtherNet/IP and OPC UA. |
| [**ics-traffic-dataset**](https://github.com/sarnikp/ics-traffic-dataset) 🔒 | A reproducible, labeled Modbus/TCP dataset and its generator. Per-packet and per-flow labels mapped to MITRE ATT&CK for ICS, plus process ground truth. Same seed gives byte-identical PCAPs. |
| [**ot-reference-architecture**](https://github.com/sarnikp/ot-reference-architecture) 🔒 | A full OT security design package for a fictional water plant: asset register, zones and conduits, firewall rulebase, remote access, threat model and controls matrix, mapped to IEC 62443 and NIST SP 800-82. Design-as-data, validated in CI. |

## 🛡️ Visibility & detection: know what's there, spot what's wrong

| Project | What it is |
|---|---|
| [**ot-asset-inventory**](https://github.com/sarnikp/ot-asset-inventory) | Strictly passive asset inventory from PCAPs or a live interface, a modern successor to the ideas behind GRASSMARLIN. Recovers vendor, model, firmware and serials from Modbus, S7comm, EtherNet/IP, DNP3, IEC 104, BACnet, OPC UA and PROFINET. |
| [**ics-detection-rules**](https://github.com/sarnikp/ics-detection-rules) | 27 network detections for Modbus, UMAS, DNP3, S7comm and OPC UA across Suricata, Zeek and Sigma, mapped to 15 ATT&CK for ICS techniques. Every rule is tested in CI against attack and benign PCAPs. |
| [**ics-anomaly-detector**](https://github.com/sarnikp/ics-anomaly-detector) 🔒 | Explainable baseline anomaly detection for Modbus/TCP. Learns normal polling, function codes, registers and values, then flags deviations in plain language. No black-box ML. |
| [**ics-process-honeypot**](https://github.com/sarnikp/ics-process-honeypot) | A process-aware Modbus honeypot backed by a physics simulation of a water booster station. Writes have real consequences in the simulation, and every session is logged as ECS JSON tagged with ATT&CK for ICS. |

## 📐 Assessment & hardening: reduce the attack surface

| Project | What it is |
|---|---|
| [**ics-advisory-tracker**](https://github.com/sarnikp/ics-advisory-tracker) | Matches CISA ICS advisories (CSAF 2.0) against your asset inventory and ranks findings with CVSS, CISA KEV, EPSS and asset criticality. Zero dependencies, works offline for air-gapped sites. |
| [**iec62443-assessor**](https://github.com/sarnikp/iec62443-assessor) 🔒 | Describe zones and conduits in YAML and get an IEC 62443-style assessment: model validation, 62443-3-2 risk assessment and SL-T vs SL-A gap analysis against 62443-3-3. |
| [**ot-segmentation-validator**](https://github.com/sarnikp/ot-segmentation-validator) | `otseg` checks firewall rules (and optionally captured traffic) against a Purdue / IEC 62443 zone and conduit policy, and reports DMZ bypasses and flows that shouldn't exist. |
| [**opcua-security-auditor**](https://github.com/sarnikp/opcua-security-auditor) | A read-only auditor for OPC UA server configuration: security policies, user tokens and certificates, with a fix for each finding. Ships with weak and hardened demo servers. |
| [**plc-st-linter**](https://github.com/sarnikp/plc-st-linter) | A security linter for IEC 61131-3 Structured Text, mapped to the Top 20 Secure PLC Coding Practices. Outputs SARIF for GitHub code scanning and ships as a GitHub Action. |

## 🎓 Threat intel & training: learn from real incidents, rehearse the response

| Project | What it is |
|---|---|
| [**ics-incident-attack-mapping**](https://github.com/sarnikp/ics-incident-attack-mapping) | Sourced case studies of 16 major ICS incidents, from Maroochy (2000) to 2026, each mapped technique-by-technique to ATT&CK for ICS with citations, lessons learned and Navigator layers. |
| [**ics-ctf-and-tabletops**](https://github.com/sarnikp/ics-ctf-and-tabletops) | A defender training pack: 6 CTF challenges in ICS network, PLC logic and historian forensics, plus 4 OT incident response tabletop exercises mapped to ATT&CK for ICS. |

<sub>🔒 = being polished, public soon.</sub>

---

## 🧰 What this work covers

**Protocols:** Modbus/TCP · Schneider UMAS · Siemens S7comm · DNP3 · EtherNet/IP (CIP) · OPC UA · IEC 60870-5-104 · BACnet/IP · PROFINET DCP

**Standards & frameworks:** IEC 62443-3-2 / 3-3 · MITRE ATT&CK for ICS · NIST SP 800-82r3 · NIST CSF 2.0 · Purdue model / ISA-95 · CSAF 2.0 · Top 20 Secure PLC Coding Practices

**Tooling:** Python · Docker Compose · OpenPLC · Suricata · Zeek · Sigma · Scapy · InfluxDB · Grafana · MkDocs · GitHub Actions · SARIF

## ✅ Ground rules for every project

- **Defensive and lab-only.** Nothing here scans, attacks or connects to real equipment.
- **Fictional plants, synthetic data.** No real customer or site data, ever.
- **Tested.** Every repo runs CI. Detections must fire on attack traffic and stay quiet on benign traffic.
- **Explainable.** Findings say *why*: which rule, baseline fact, advisory or requirement they come from.

---

<!-- PLACEHOLDER: add how to reach you, for example:
📫 **Get in touch:** [LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE) · your.email@example.com
-->
