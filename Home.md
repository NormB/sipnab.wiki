# sipnab

**SIP & RTP capture, analysis, and security for VoIP** — one Rust binary covering an interactive TUI, CLI batch mode, NDJSON, a REST API, and an MCP server.

This wiki mirrors the in-repo [`docs/`](https://github.com/NormB/sipnab/blob/main/docs) directory and is regenerated automatically on every change to `main`. For the polished documentation site see **[https://sipnab.com](https://sipnab.com)**.

## Quick start

```bash
# Install: detects OS/CPU/glibc, verifies the sha256, installs to
# /usr/local/bin (see Installation for .deb, .rpm and manual options)
curl -fsSL https://sipnab.com/install.sh | sh

sudo sipnab --setup-caps      # one-time: live capture without sudo (Linux)

sipnab                        # live TUI on the default interface
sipnab -I capture.pcap        # open a pcap in the TUI
sipnab -N -I capture.pcap --problems   # headless: only problem calls
```

## Start here

New to sipnab? Read in this order:

1. [[Installation]] — packages, capture permissions, feature flags
2. [[Cookbook]] — copy-paste recipes for triage, filtering, recording, security
3. [[Keybindings]] — driving the TUI: call list, call flow, RTP streams, search
4. [[Filter DSL|Filter-DSL]] — narrowing to the calls you care about
5. [[CLI Reference|CLI-Reference]] and [[Output Formats|Output-Formats]] — headless use and NDJSON pipelines
6. [[Troubleshooting]] — symptom → command when a call misbehaves
7. [[REST API|REST-API]] and [[MCP]] — programmatic access and AI-agent integration

## All pages

### Getting started

- [[Installation]]
- [[First CLI Triage|First-CLI-Triage]]
- [[Glossary]]
- [[Cookbook]]
- [[Runnable Examples|Runnable-Examples]]
- [[Real World Captures|Real-World-Captures]]
- [[Troubleshooting]]
- [[Measure Call Quality|Measure-Call-Quality]]
- [[Run as a Service|Run-as-a-Service]]
- [[Tuning Capture|Tuning-Capture]]
- [[Encapsulations]]
- [[Capture With Least Privilege|Capture-With-Least-Privilege]]
- [[Turn On The Sandbox And Syscall Filter|Turn-On-The-Sandbox-And-Syscall-Filter]]
- [[Collect and Forward HEP|Collect-and-Forward-HEP]]
- [[Read Captures From Archives|Read-Captures-From-Archives]]
- [[Rtpengine Relays|Rtpengine-Relays]]
- [[Ask a Media Relay About Itself|Ask-a-Media-Relay-About-Itself]]
- [[Ask Each Calls rtpengine Engine|Ask-Each-Calls-rtpengine-Engine]]
- [[Laws On Capturing And Recording Calls|Laws-On-Capturing-And-Recording-Calls]]
- [[Backers]]

### Using the TUI

- [[TUI Walkthrough|TUI-Walkthrough]]
- [[Keybindings]]
- [[Theme Guide|Theme-Guide]]

### CLI & automation

- [[CLI Reference|CLI-Reference]]
- [[Error Messages|Error-Messages]]
- [[Capture Queries|Capture-Queries]]
- [[Expectations]]
- [[Filter DSL|Filter-DSL]]
- [[Follow A Call|Follow-A-Call]]
- [[Output Formats|Output-Formats]]
- [[Stability]]
- [[SIP Response Codes|SIP-Response-Codes]]
- [[SIP Methods|SIP-Methods]]
- [[SIP Header Fields|SIP-Header-Fields]]
- [[SIP Parameters|SIP-Parameters]]
- [[SIP Lint Rules|SIP-Lint-Rules]]
- [[MOS and Codecs|MOS-and-Codecs]]

### Configuration

- [[Configuration]]

### Integrations (API & MCP)

- [[REST API|REST-API]]
- [[Prometheus Metrics|Prometheus-Metrics]]
- [[Authentication]]
- [[Require Client Certificates|Require-Client-Certificates]]
- [[Post Quantum TLS|Post-Quantum-TLS]]
- [[Use the CNSA 2.0 TLS Profile|Use-the-CNSA-2.0-TLS-Profile]]
- [[MCP]]
- [[MCP Deployment|MCP-Deployment]]
- [[MCP Across an Estate|MCP-Across-an-Estate]]
- [[Manage Many Instances|Manage-Many-Instances]]
- [[MCP Tools|MCP-Tools]]
- [[MCP Tools Core|MCP-Tools-Core]]
- [[MCP Tools Signaling|MCP-Tools-Signaling]]
- [[MCP Tools Captures|MCP-Tools-Captures]]
- [[MCP Tools Security|MCP-Tools-Security]]
- [[MCP Tools Media|MCP-Tools-Media]]
- [[MCP Tools Relay|MCP-Tools-Relay]]
- [[MCP Tools TFPS|MCP-Tools-TFPS]]
- [[MCP Tools Server|MCP-Tools-Server]]
- [[MCP Tools vCon|MCP-Tools-vCon]]
- [[MCP Tools TLS|MCP-Tools-TLS]]
- [[MCP Protocol|MCP-Protocol]]
- [[Uprobe Walkthrough|Uprobe-Walkthrough]]
- [[Capture SIP over TLS|Capture-SIP-over-TLS]]
- [[WASM Plugins|WASM-Plugins]]
- [[Run Commands and Send Alerts|Run-Commands-and-Send-Alerts]]
- [[vCon Export|vCon-Export]]
- [[vCon Capture Stack|vCon-Capture-Stack]]
- [[G729 Decoding|G729-Decoding]]

### Your SIP server

- [[Use OpenSIPS as the SIP Server|Use-OpenSIPS-as-the-SIP-Server]]
- [[Run sipnab beside OpenSIPS|Run-sipnab-beside-OpenSIPS]]
- [[Use Kamailio as the SIP Server|Use-Kamailio-as-the-SIP-Server]]
- [[Run sipnab beside Kamailio|Run-sipnab-beside-Kamailio]]
- [[Use Asterisk as the PBX|Use-Asterisk-as-the-PBX]]
- [[Run sipnab beside Asterisk|Run-sipnab-beside-Asterisk]]
- [[Use FreeSWITCH in the Voice Stack|Use-FreeSWITCH-in-the-Voice-Stack]]
- [[Run sipnab beside FreeSWITCH|Run-sipnab-beside-FreeSWITCH]]

### Add to your voice stack

- [[Add a vCon Server|Add-a-vCon-Server]]
- [[Send vCons to a vCon Server|Send-vCons-to-a-vCon-Server]]
- [[Send vCons to vcon store|Send-vCons-to-vcon-store]]
- [[Store vCons in vcon server|Store-vCons-in-vcon-server]]
- [[Add TFPS|Add-TFPS]]
- [[Control TFPS from sipnab|Control-TFPS-from-sipnab]]
- [[Ban SIP Scanners with fail2ban|Ban-SIP-Scanners-with-fail2ban]]
- [[Feed fail2ban from sipnab|Feed-fail2ban-from-sipnab]]
- [[Add rtpengine|Add-rtpengine]]
- [[Name rtpengine Media with sipnab|Name-rtpengine-Media-with-sipnab]]
- [[Add rtpproxy|Add-rtpproxy]]
- [[Name rtpproxy Media with sipnab|Name-rtpproxy-Media-with-sipnab]]
- [[Add Homer|Add-Homer]]
- [[Connect sipnab to Homer|Connect-sipnab-to-Homer]]
- [[Add Prometheus and Grafana|Add-Prometheus-and-Grafana]]
- [[Add sipnab Metrics to Prometheus|Add-sipnab-Metrics-to-Prometheus]]

### Development & internals

- [[Internals Index|Internals-Index]]
- [[Internals Subsystem Guide|Internals-Subsystem-Guide]]
- [[Internals Invariants|Internals-Invariants]]
- [[Internals Testing|Internals-Testing]]
- [[Internals Walkthroughs|Internals-Walkthroughs]]
- [[Internals Build CI Release|Internals-Build-CI-Release]]
- [[Internals Profiling|Internals-Profiling]]
- [[Internals Domain Primer|Internals-Domain-Primer]]
- [[Library API|Library-API]]
- [[Benchmarks]]
- [[Fault Model|Fault-Model]]
- [[Threat Model|Threat-Model]]
- [[Assurance Case|Assurance-Case]]
- [[Architecture]]
- [[Internals Threading|Internals-Threading]]
- [[Internals TUI Testing|Internals-TUI-Testing]]
- [[Internals Zero Copy Payloads|Internals-Zero-Copy-Payloads]]
- [[Internals Uprobe Capture|Internals-Uprobe-Capture]]
- [[Internals Rtpengine Control Plane|Internals-Rtpengine-Control-Plane]]
- [[Internals Relay Control Decoding|Internals-Relay-Control-Decoding]]
- [[Internals vCon Exporter|Internals-vCon-Exporter]]
- [[Internals Operator Guide Notes|Internals-Operator-Guide-Notes]]
- [[Internals Postmortems|Internals-Postmortems]]
- [[Internals Code Map|Internals-Code-Map]]
- [[Internals Lint Rules|Internals-Lint-Rules]]
- [[Internals Encapsulation Decoding|Internals-Encapsulation-Decoding]]
- [[Internals MCP Design Notes|Internals-MCP-Design-Notes]]
- [[Internals Metrics And Output Notes|Internals-Metrics-And-Output-Notes]]
