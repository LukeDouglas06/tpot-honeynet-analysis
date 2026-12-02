# T-Pot Honeynet Analysis

**What do attackers do after an accepted Cowrie SSH login, and does it differ between regions?**

A distributed [T-Pot](https://github.com/telekom-security/tpotce) honeynet deployed across three cloud regions on AWS and Google Cloud, with the logs analysed in Splunk Enterprise. Final-year *Network Security Analytics* project, TU Dublin (BSc Computing in Digital Forensics & Cyber Security).

**[Read the full report (PDF)](TPot-Honeynet-Analysis-Report.pdf)**

## Setup

| VM | Provider / region | Role |
|---|---|---|
| google02 | Google Cloud, Netherlands | Hive (Elastic Stack + honeypots) |
| AWS | Amazon Web Services, Singapore | Sensor |
| google04-sens | Google Cloud, United States | Sensor |

Hive deployed 16 Sep 2026, with both sensors and the full honeynet live from 11 Oct 2026. The analysis focuses on four honeypots: **Cowrie** (SSH/Telnet), **Honeytrap**, **Heralding** and **H0neytr4p**. Logs were exported from the hive's Elasticsearch and ingested into Splunk, where I built two dashboards: *T-Pot Overview* and *Attacker Behaviour Analysis*.

## Headline findings

- **812,538 events from 4,941 unique source IPs** across the four honeypots.
- The Singapore sensor logged **182,136 events within a day** of going live, so new public IPs are found and attacked almost immediately.
- Cowrie recorded **40,671 login attempts** (`root` was over half of them). Only 492 were accepted, and **78.86%** of accepted sessions went on to run at least one command.
- Post-login behaviour is mostly **automated IoT bots** whose command sequences match the Mirai botnet family.
- Regions differ: the Netherlands hive saw most post-login command activity, the US sensor saw few attackers but some very heavy ones.
- Caveat: IP geolocation shows where an address is registered, not where the attacker is.

## Tools

T-Pot · Cowrie · Honeytrap · Heralding · H0neytr4p · Elastic Stack / Kibana · Splunk Enterprise · AWS · Google Cloud

## Not included

Raw honeypot logs are not published: they contain attacker IP addresses and captured credentials.
