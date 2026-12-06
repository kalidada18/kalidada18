<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0B1220,100:22D3EE&amp;height=190&amp;section=header&amp;text=Sujal%20Lamichhane&amp;fontSize=46&amp;fontColor=ffffff&amp;fontAlignY=38&amp;desc=Cybersecurity%20Professional%20%C2%B7%20Certified%20Ethical%20Hacker&amp;descSize=16&amp;descAlignY=60" width="100%" alt="Sujal Lamichhane — Cybersecurity Professional, Certified Ethical Hacker">

<a href="https://github.com/kalidada18">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=500&amp;size=18&amp;duration=3200&amp;pause=900&amp;color=22D3EE&amp;center=true&amp;vCenter=true&amp;width=640&amp;height=40&amp;lines=Simulate+it.;Detect+it.;Defend+it.;Penetration+testing+%C2%B7+SOC+engineering+%C2%B7+Open-source+tooling" alt="Simulate it. Detect it. Defend it.">
</a>

<br>

<a href="https://sujallamichhane.com.np/"><img src="https://img.shields.io/badge/Portfolio-sujallamichhane.com.np-22D3EE?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=0B1220" alt="Portfolio"></a>
<a href="https://github.com/CryptoGenNepal"><img src="https://img.shields.io/badge/Org-CryptoGenNepal-0B1220?style=for-the-badge&amp;logo=github&amp;logoColor=22D3EE" alt="CryptoGenNepal"></a>
<img src="https://img.shields.io/badge/CEH-Certified-22D3EE?style=for-the-badge&amp;logo=hackthebox&amp;logoColor=0B1220" alt="CEH Certified">
<img src="https://img.shields.io/badge/Kathmandu-Nepal-0B1220?style=for-the-badge&amp;logo=googlemaps&amp;logoColor=22D3EE" alt="Kathmandu, Nepal">
<img src="https://img.shields.io/badge/Status-Available%20for%20security%20projects-22C55E?style=for-the-badge" alt="Available for security projects">

</div>

<br>

```console
sujal@kathmandu:~$ whoami
sujal — pentester · SOC architect · tool builder

sujal@kathmandu:~$ cat principle.txt
Simulate it. Detect it. Defend it.

sujal@kathmandu:~$ ls ~/focus
penetration-testing/  detection-engineering/  honeypots/  malware-behavior/  dns-attacks/  wireless/
```

## ⚡ What I do

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>🗡️ Offensive</h4>
      Web, network and wireless penetration testing. Controlled-lab adversary simulation: DNS attacks, malware behavior, ransomware emulation, Wi-Fi deauthentication.
    </td>
    <td width="33%" valign="top">
      <h4>🛡️ Defensive</h4>
      SOC / SIEM architecture with Wazuh, Suricata and pfSense. Detection pipelines, SOAR automation with Shuffle, case management in TheHive, intel sharing via MISP.
    </td>
    <td width="33%" valign="top">
      <h4>🔧 Tooling</h4>
      Open-source security software in Go, Python, Java and C. Firewall management, GeoIP telemetry, VirusTotal enrichment and deep packet inspection.
    </td>
  </tr>
</table>

## 🚀 Currently

- 🔥 Building **[KaliWall](https://github.com/kalidada18/KaliWall)**: real-time dashboard, CLI, GeoIP telemetry, VirusTotal threat intel and a DPI pipeline on top of Linux firewalling.
- 🧪 Running a public **100 Days of Offensive Security** challenge: one commit a day, a phased curriculum, a self-built lab.
- 🔬 Researching honeypots, malware behavior, DNS attacks, wireless security and network defense.

## 🧩 Featured work

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/kalidada18/KaliWall">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=kalidada18&amp;repo=KaliWall&amp;theme=github_dark&amp;hide_border=true&amp;bg_color=0B1220&amp;title_color=22D3EE&amp;icon_color=22D3EE" alt="KaliWall" width="100%">
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/kalidada18/Integration-of-Open-Source-Security-Tools-for-a-Unified-SOC-Framework">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=kalidada18&amp;repo=Integration-of-Open-Source-Security-Tools-for-a-Unified-SOC-Framework&amp;theme=github_dark&amp;hide_border=true&amp;bg_color=0B1220&amp;title_color=22D3EE&amp;icon_color=22D3EE" alt="Unified SOC Framework" width="100%">
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/kalidada18/honeypot-java">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=kalidada18&amp;repo=honeypot-java&amp;theme=github_dark&amp;hide_border=true&amp;bg_color=0B1220&amp;title_color=22D3EE&amp;icon_color=22D3EE" alt="Honeypot Java" width="100%">
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/kalidada18/ghostimplant">
        <img src="https://github-readme-stats.vercel.app/api/pin/?username=kalidada18&amp;repo=ghostimplant&amp;theme=github_dark&amp;hide_border=true&amp;bg_color=0B1220&amp;title_color=22D3EE&amp;icon_color=22D3EE" alt="Ghostimplant" width="100%">
      </a>
    </td>
  </tr>
</table>

> [!IMPORTANT]
> **Ethics first.** Every offensive security repository here is for authorized testing, isolated labs and education only.

## 🏗️ SOC architecture I build

A simplified view of the unified SOC stack: telemetry flows left to right, intel and cases loop back.

```mermaid
flowchart LR
    A[Endpoints / Juice Shop] -->|agent logs| W[Wazuh]
    N[pfSense firewall] --> S[Suricata IDS/IPS]
    S -->|EVE JSON alerts| W
    W -->|alerts| SH[Shuffle SOAR]
    SH -->|create case| T[TheHive]
    SH <-->|IOC lookup| M[MISP]
    T -.->|enrich observables| M
    SH -->|response actions| N
```

## 🗄️ Security lab archive

<details>
<summary><strong>Explore 12 labs across defense, DNS, malware and wireless</strong></summary>
<br>

**Defense & architecture**

| Lab | Focus | Stack |
|:---|:---|:---:|
| [Multi-Layer SIEM Security](https://github.com/kalidada18/Multi-Layer-Security-Integration-Based-on-SIEM-Solutions) | Defense-in-depth with Wazuh, Suricata and pfSense against Juice Shop attacks | `SIEM` |
| [Site-to-site VPN](https://github.com/kalidada18/sitetositevpn-pfsense-mikrotik-) | pfSense ↔ MikroTik site-to-site VPN | `Network` |
| [AI-Threat-Detection](https://github.com/kalidada18/AI-Threat-Detection) | AI-assisted threat detection | `Python` |
| [trafficscannerforrats](https://github.com/kalidada18/trafficscannerforrats) | RAT-generated traffic analysis | `Python` |
| [Secta-Browerextension](https://github.com/kalidada18/Secta-Browerextension) | Security browser extension | `JavaScript` |

**DNS & network attacks**

| Lab | Focus | Stack |
|:---|:---|:---:|
| [DNS-sink-hole](https://github.com/kalidada18/DNS-sink-hole) | Malicious-domain sinkhole | `Python` |
| [dns-spoofing-tool](https://github.com/kalidada18/dns-spoofing-tool) | DNS spoofing lab | `Python` |
| [dos-attack](https://github.com/kalidada18/dos-attack) | Denial-of-service lab | `Python` |
| [deauth](https://github.com/kalidada18/deauth) | Wi-Fi deauthentication research | `Python` |

**Malware behavior**

| Lab | Focus | Stack |
|:---|:---|:---:|
| [Ransomware-Simulation](https://github.com/kalidada18/Ransomware-Simulation) | Ransomware behavior simulation | `Python` |
| [malwaresimulation](https://github.com/kalidada18/malwaresimulation) | Malware behavior lab suite | `Python` |
| [DiskFiller-malicious-java-program](https://github.com/kalidada18/DiskFiller-malicious-java-program) | Malicious disk-filler analysis | `Java` |

</details>

## 🧰 Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=go,py,java,ts,c,cpp,bash&amp;theme=dark" alt="Languages: Go, Python, Java, TypeScript, C, C++, Bash"><br>
  <img src="https://skillicons.dev/icons?i=linux,docker,git,githubactions,postgres,vim&amp;theme=dark" alt="Platforms: Linux, Docker, Git, GitHub Actions, PostgreSQL, Vim">
</p>

<p>
  <img src="https://img.shields.io/badge/Kali_Linux-0B1220?style=flat-square&amp;logo=kalilinux&amp;logoColor=22D3EE" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Nmap-0B1220?style=flat-square" alt="Nmap">
  <img src="https://img.shields.io/badge/Metasploit-0B1220?style=flat-square" alt="Metasploit">
  <img src="https://img.shields.io/badge/Burp_Suite-0B1220?style=flat-square" alt="Burp Suite">
  <img src="https://img.shields.io/badge/Wireshark-0B1220?style=flat-square&amp;logo=wireshark&amp;logoColor=22D3EE" alt="Wireshark">
  <img src="https://img.shields.io/badge/Wazuh-0B1220?style=flat-square" alt="Wazuh">
  <img src="https://img.shields.io/badge/Suricata-0B1220?style=flat-square" alt="Suricata">
  <img src="https://img.shields.io/badge/pfSense-0B1220?style=flat-square" alt="pfSense">
  <img src="https://img.shields.io/badge/TheHive-0B1220?style=flat-square" alt="TheHive">
  <img src="https://img.shields.io/badge/MISP-0B1220?style=flat-square" alt="MISP">
  <img src="https://img.shields.io/badge/Shuffle_SOAR-0B1220?style=flat-square" alt="Shuffle SOAR">
</p>

## 📊 Activity

<details>
<summary><strong>GitHub stats and contribution graph</strong></summary>
<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=kalidada18&amp;show_icons=true&amp;theme=github_dark&amp;hide_border=true&amp;rank_icon=github&amp;bg_color=0B1220&amp;title_color=22D3EE&amp;icon_color=22D3EE">
    <img width="48%" src="https://github-readme-stats.vercel.app/api?username=kalidada18&amp;show_icons=true&amp;theme=default&amp;hide_border=true&amp;rank_icon=github" alt="GitHub stats">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=kalidada18&amp;layout=compact&amp;theme=github_dark&amp;hide_border=true&amp;bg_color=0B1220&amp;title_color=22D3EE">
    <img width="38%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kalidada18&amp;layout=compact&amp;theme=default&amp;hide_border=true" alt="Top languages">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kalidada18/kalidada18/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kalidada18/kalidada18/output/github-contribution-grid-snake.svg">
    <img alt="GitHub contribution graph" src="https://raw.githubusercontent.com/kalidada18/kalidada18/output/github-contribution-grid-snake.svg">
  </picture>
</p>

</details>

<br>

<div align="center">

<a href="https://sujallamichhane.com.np/"><img src="https://img.shields.io/badge/Let's_talk_security-22D3EE?style=for-the-badge&amp;logoColor=0B1220" alt="Let's talk security"></a>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:22D3EE,100:0B1220&amp;height=110&amp;section=footer&amp;text=SIMULATE%20%C2%B7%20DETECT%20%C2%B7%20DEFEND&amp;fontSize=18&amp;fontColor=ffffff&amp;fontAlignY=65" width="100%" alt="">

<sub>© 2026 Sujal Lamichhane · Kathmandu, Nepal</sub>

</div>
