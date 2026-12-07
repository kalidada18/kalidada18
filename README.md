<div align="center">

# Sujal Lamichhane

**SOC Analyst · Certified Ethical Hacker · Offensive security learner · Tool builder**

*Simulate it. Detect it. Defend it.*

<a href="https://sujallamichhane.com.np/"><img src="https://img.shields.io/badge/Portfolio-sujallamichhane.com.np-A78BFA?style=for-the-badge&labelColor=0D1117&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
<a href="https://github.com/CryptoGenNepal"><img src="https://img.shields.io/badge/GitHub_Org-CryptoGenNepal-A78BFA?style=for-the-badge&labelColor=0D1117&logo=github&logoColor=white" alt="CryptoGenNepal"></a>
<img src="https://img.shields.io/badge/CEH-Certified-A78BFA?style=for-the-badge&labelColor=0D1117" alt="CEH Certified">
<img src="https://img.shields.io/badge/Kathmandu-Nepal-A78BFA?style=for-the-badge&labelColor=0D1117" alt="Kathmandu, Nepal">

</div>

---

## 👋 About

- 🎯 SOC analyst by day, attacker-in-a-lab by night — I run the attacks hands-on (web/API exploitation, network and wireless techniques) so I know exactly what each one leaves behind in the logs
- 🏦 SOC experience in the **banking & financial sector**: SIEM operations, threat triage and detection engineering with FortiSIEM, LogPoint, LogRhythm and Wazuh
- 🤖 Currently exploring **LLM security** — prompt injection, guardrails and how AI shifts the attacker's playbook
- 🧪 Hands-on lab work with firewalls (Sophos XG, pfSense), DNS security (Cisco Umbrella) and storage clustering (iSCSI, Windows Server failover)
- 🏢 Part of **[CryptoGenNepal](https://github.com/CryptoGenNepal)** — IS audit, VAPT, threat analysis and incident response
- 🌐 Portfolio: **[sujallamichhane.com.np](https://sujallamichhane.com.np/)**

> [!IMPORTANT]
> Every offensive repository here is for **authorized testing, isolated labs and education only**. Nothing here should ever touch a system you don't own or lack written permission to test.

## 🧰 Skills & toolbox

| Domain | Focus | Tools |
|:---|:---|:---|
| 🔴 **Offensive** | Attack simulation & exploitation | Python tooling · Nmap · Wireshark · web/API exploitation · wireless attacks · ransomware behavior simulation · honeypot deployment |
| 🟣 **Defensive** | SIEM & network defense | Wazuh · Suricata · pfSense · Sophos XG · FortiSIEM · LogPoint · LogRhythm · Cisco Umbrella · OpenEDR |
| 🟡 **Detection & response** | Triage, intel & automation | TheHive · Shuffle SOAR · MISP · IOC enrichment (VirusTotal, AbuseIPDB, AlienVault OTX) |
| 🟢 **Infrastructure** | Networks, storage & systems | Zabbix · Cisco · iSCSI SAN · Windows Server 2022 failover clustering · VirtualBox/VMware · Linux |
| ⚙️ **Languages** | Scripting & tool building | Python · Java · JavaScript |

## 🏆 Projects

| Type | Project | Focus |
|:---|:---|:---|
| **Major** | [Unified SOC Framework](https://github.com/kalidada18/Integration-of-Open-Source-Security-Tools-for-a-Unified-SOC-Framework) | Final-year team project: detection → enrichment → automated blocking → case handling with pfSense, Suricata, Wazuh, Shuffle, MISP and TheHive |
| **Minor** | [Multi-Layer Security with SIEM](https://github.com/kalidada18/Multi-Layer-Security-Integration-Based-on-SIEM-Solutions) | Defense-in-depth with Wazuh, Suricata and pfSense against OWASP Juice Shop attacks |
| **Tool** | [Ransomware-Simulation](https://github.com/kalidada18/Ransomware-Simulation) | Educational ransomware behavior simulator — file encryption, ransom note delivery and C2 key exfiltration, built for isolated lab study |
| **Tool** | [honeypot-java](https://github.com/kalidada18/honeypot-java) | Single-file, multi-protocol honeypot (FTP, SSH, HTTP, RDP) with credential capture and an attack-statistics web dashboard |
| Small | [sophos-xg-firewall-lab](https://github.com/kalidada18/sophos-xg-firewall-lab) | Sophos XG firewall lab |
| Small | [cisco-umbrella-wireshark-lab](https://github.com/kalidada18/cisco-umbrella-wireshark-lab) | Cisco Umbrella DNS filtering with Wireshark traffic analysis |
| Small | [iscsi-setup-mini-project](https://github.com/kalidada18/iscsi-setup-mini-project) | iSCSI storage setup |
| Small | [windows-server-2022-san-failover-cluster](https://github.com/kalidada18/windows-server-2022-san-failover-cluster) | Windows Server 2022 failover cluster on SAN storage |
| **Org** | [CVE-KEV-RSS](https://github.com/CryptoGenNepal/CVE-KEV-RSS) | CryptoGenNepal: CISA's KEV catalog turned into a plain-language threat-intel feed that plugs into existing tooling |

## 🏗️ Unified SOC Framework — architecture

Alerts don't stop at detection: anything with severity > 7 flows from **Wazuh** into **Shuffle**, gets enriched with threat intel, opens a case in **TheHive**, pings analysts on **Discord**, and pushes a block back to **pfSense** — the loop closes end-to-end.

```mermaid
flowchart LR
    E[Endpoints<br>OpenEDR] -->|agent logs| W[Wazuh SIEM]
    F[pfSense firewall] --> S[Suricata IDS/IPS]
    S -->|EVE JSON| W
    W -->|webhook, severity > 7| SH[Shuffle SOAR]
    SH <-->|IOC lookup| M[MISP]
    SH -->|enrichment| V[VirusTotal · AbuseIPDB · OTX]
    SH -->|create case| T[TheHive]
    SH -->|notify analysts| D[Discord]
    SH -->|block IP via REST API| F
```

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats-rho-two.vercel.app/api?username=kalidada18&show_icons=true&hide_border=true&bg_color=0D1117&title_color=A78BFA&icon_color=A78BFA&text_color=C9D1D9&include_all_commits=true" width="49%" alt="GitHub stats">
  <img src="https://streak-stats.demolab.com/?user=kalidada18&hide_border=true&background=0D1117&ring=A78BFA&fire=A78BFA&currStreakNum=C9D1D9&currStreakLabel=A78BFA&sideNums=C9D1D9&sideLabels=C9D1D9&dates=C9D1D9" width="49%" alt="GitHub streak">
</p>
<p align="center">
  <img src="https://github-readme-stats-rho-two.vercel.app/api/top-langs/?username=kalidada18&layout=compact&hide_border=true&bg_color=0D1117&title_color=A78BFA&text_color=C9D1D9&langs_count=8" width="42%" alt="Top languages">
</p>

---

<div align="center"><sub>© 2026 Sujal Lamichhane · Kathmandu, Nepal · <a href="https://sujallamichhane.com.np/">sujallamichhane.com.np</a></sub></div>
