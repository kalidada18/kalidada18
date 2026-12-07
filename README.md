<div align="center">

# Sujal Lamichhane

**Certified Ethical Hacker · Offensive security learner · Tool builder**

*Simulate it. Detect it. Defend it.*

<a href="https://sujallamichhane.com.np/"><img src="https://img.shields.io/badge/Portfolio-sujallamichhane.com.np-22D3EE?style=for-the-badge&logo=googlechrome&logoColor=0B1220" alt="Portfolio"></a>
<a href="https://github.com/CryptoGenNepal"><img src="https://img.shields.io/badge/Org-CryptoGenNepal-0B1220?style=for-the-badge&logo=github&logoColor=22D3EE" alt="CryptoGenNepal"></a>
<img src="https://img.shields.io/badge/CEH-Certified-22D3EE?style=for-the-badge" alt="CEH Certified">
<img src="https://img.shields.io/badge/Kathmandu-Nepal-0B1220?style=for-the-badge" alt="Kathmandu, Nepal">

</div>

## 👋 About

- 🎯 Learning new cyber attacks hands-on: web/API exploitation, network and wireless attacks, and how each one shows up in logs
- 🤖 Currently exploring **LLM security**
- 🧪 Hands-on labs in firewalls (Sophos XG, pfSense), DNS security (Cisco Umbrella) and storage clustering (iSCSI, Windows Server failover)
- 🏢 Part of the **CryptoGenNepal** org
- 🌐 Portfolio: [sujallamichhane.com.np](https://sujallamichhane.com.np/)

> [!IMPORTANT]
> Every offensive repository here is for authorized testing, isolated labs and education only.

## 🏆 Projects

| Type | Project | Focus |
|:---|:---|:---|
| **Major** | [Unified SOC Framework](https://github.com/kalidada18/Integration-of-Open-Source-Security-Tools-for-a-Unified-SOC-Framework) | Final-year team project: detection → enrichment → automated blocking → case handling with pfSense, Suricata, Wazuh, Shuffle, MISP and TheHive |
| **Minor** | [Multi-Layer Security with SIEM](https://github.com/kalidada18/Multi-Layer-Security-Integration-Based-on-SIEM-Solutions) | Defense-in-depth with Wazuh, Suricata and pfSense against Juice Shop attacks |
| Small | [sophos-xg-firewall-lab](https://github.com/kalidada18/sophos-xg-firewall-lab) | Sophos XG firewall lab |
| Small | [cisco-umbrella-wireshark-lab](https://github.com/kalidada18/cisco-umbrella-wireshark-lab) | Cisco Umbrella lab with Wireshark traffic analysis |
| Small | [iscsi-setup-mini-project](https://github.com/kalidada18/iscsi-setup-mini-project) | iSCSI storage setup |
| Small | [windows-server-2022-san-failover-cluster](https://github.com/kalidada18/windows-server-2022-san-failover-cluster) | Windows Server 2022 failover cluster on SAN storage |

## 🏗️ Major project architecture

```mermaid
flowchart LR
    E[Endpoints] -->|agent logs| W[Wazuh SIEM]
    F[pfSense] --> S[Suricata IDS/IPS]
    S -->|EVE JSON| W
    W -->|webhook, severity > 7| SH[Shuffle SOAR]
    SH <-->|IOC lookup| M[MISP]
    SH -->|create case| T[TheHive]
    SH -->|block IP via REST API| F
```

## 📊 GitHub stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/3-stats.svg">
    <img src="profile-summary-card-output/github/3-stats.svg" width="48%" alt="GitHub stats">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/2-most-commit-language.svg">
    <img src="profile-summary-card-output/github/2-most-commit-language.svg" width="48%" alt="Most used languages">
  </picture>
</p>

<div align="center"><sub>© 2026 Sujal Lamichhane · Kathmandu, Nepal</sub></div>
