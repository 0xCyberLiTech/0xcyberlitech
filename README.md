<!-- MASTER-HEADER-START -->
<div align="center">

<a href="https://0xcyberlitech.com/">
  <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/headers/header-0xcyberlitech.svg" alt="0XCYBERLITECH // ARCHITECTURE SOUVERAINE" width="100%" />
</a>

<p align="center">
  <a href="https://0xcyberlitech.com/"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-portal.svg" alt="Portail 0xCyberLiTech.com" width="24%" /></a>
  <a href="https://0xcyberlitech.com/soc-rd.html"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-soc-rd.svg" alt="Livre Blanc SOC Cockpit" width="24%" /></a>
  <a href="https://0xcyberlitech.com/jarvis-rd.html"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-jarvis-rd.svg" alt="Livre Blanc JARVIS IA" width="24%" /></a>
  <a href="https://github.com/0xCyberLiTech?tab=repositories"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-github.svg" alt="Catalogue des 24 Dépôts" width="24%" /></a>
</p>
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/divider-hud.svg" alt="" width="100%" />
</div>
<!-- MASTER-HEADER-END -->

<div align="center">

<a href="https://0xcyberlitech.com/">
  <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/hero-sanctuary-3d.svg" alt="Synoptique 3D du Double Sanctuaire 0xCyberLiTech — SOC Cockpit v5.5 & JARVIS Stark Mark-VII" width="100%" />
</a>

</div>

---

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 00 // DOSSIER LABO PHARE — QWEN 4 35B MoE SUR `llama-server b13171` (12 / 16 / 24 Go VRAM)
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

> **Ne pas « poser un LLM et débrouille-toi » :** retour d'expérience complet mesuré en **Chambre Blanche (`A / B / C`)** puis en **Production Live** — remplacement de `Gemma 4 26B` (`54,4 tok/s`) par **`Qwen 4 35B-A3B MoE`** sur la branche officielle **`llama-server b13171`** (fork `Strata` écarté pour crashs Windows), **audit KV-Cache 5 causes** (`0 % → 82,8–94,5 %`), **grille de calibrage 12 / 16 / 24 Go VRAM**, extraits sanitisés (`models-preset.ini` + `KV_DYNAMIC_BOUNDARY`) et **Explorateur Architectural Interactif 9 vues**.

| Indicateur Mesuré (Banc RTX 5080 16 Go + 64 Go DDR5) | Avant (`Gemma 4` / Non Audité) | Après (`Qwen 4 MoE` · `b13171`) | Gain Prouvé |
|:---|:---:|:---:|:---:|
| **Débit Génération Live** | `54,4 tok/s` (`Gemma 4`) | **`95,1 tok/s`** | **`+74,8 %`** |
| **TTFT Chambre Blanche / Prod** | `3 109 ms` / `5 020 ms` | **`765 ms` / `1 344 ms`** | **`2,16×` à `3,7×`** |
| **KV-Cache Prompt Hit (Audit 5 Causes)** | `0,0 %` en prod | **`82,8 %` – `94,5 %`** | **`+82,8 pts`** |
| **Durée Réponse Complète Live** | `21,0 s` (double prefill) | **`1,71 s`** | **`12×` plus rapide** |
| **VRAM Libre & Interface Holo 3D** | Risque OOM | **`3,8 Go libres` · `142,2 FPS`** | **`0` freeze `> 100 ms`** |

<div align="center">

[**[DOSSIER LABO] Lire l'Étude Complète Qwen 4 MoE (Benchmarks, Calibrage 12/16/24 Go & Extraits Code) sur 0xcyberlitech.com →**](https://0xcyberlitech.com/labo-qwen4-moe.html)

[**[BLUEPRINT] Explorer le Circuit Vivant Interactif JARVIS (9 Vues, 12 Skills & Traceur Fibres Optiques) →**](https://0xcyberlitech.com/blueprint-jarvis.html)

</div>

---

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 01 // LE DOUBLE SANCTUAIRE R&D (PRODUCTION 24/7)
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

> *"On n'apprend pas la cybersécurité en lisant. On l'apprend en défendant une infrastructure réelle exposée 24h/24 aux attaques d'Internet."*

Chaque brique présentée sur ce profil tourne en **production réelle 24h/24 et 7j/7** sur une dorsale **Proxmox VE 9** souveraine, sans aucun cloud tiers, gouvernée par une discipline d'**ingénierie déterministe (Dette Technique Zéro)**. Les dossiers d'architecture complets et blueprints matériels sont publiés sur le portail officiel **[0xcyberlitech.com](https://0xcyberlitech.com/)**.

| Sanctuaire | Architecture & Spécifications Clés | Portail R&D (`0xcyberlitech.com`) | Dépôt & Tuto GitHub |
|:---|:---|:---:|:---:|
| [**SOC COCKPIT**](https://github.com/0xCyberLiTech/SOC)<br/>*Extreme HUD v5.5* | **38 tuiles télémétriques temps réel** sur 5 pages · **Suricata IDS** (90k+ sig.) · **CrowdSec WAF** · **Falco `modern_ebpf` EDR (4/4 VMs)** · **Wazuh SIEM** · Riposte noyau `< 1 s` · **Studio Back-Office** | [**Livre Blanc SOC →**](https://0xcyberlitech.com/soc-rd.html) | [**Dépôt GitHub SOC →**](https://github.com/0xCyberLiTech/SOC)<br/>[<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer SOC sur GitHub" />](https://github.com/0xCyberLiTech/SOC) |
| [**JARVIS MARK-VII**](https://github.com/0xCyberLiTech/JARVIS)<br/>*Orchestrateur IA Local* | **Triple LLM Plug &amp; Play** (**Qwen 4 35B-A3B MoE `b13171` 95 tok/s**, **Ministral 3 14B**, **Qwen 3.5 9B**) sur **RTX 5080 16 Go** · **56 règles `< 50 ms` (Zabbix 8 MCP)** · **12 Skills + Aile Veille** · **12 scènes Holo 3D (Fibres Optiques &amp; Bibliothèque)** · **Hermès RAG** &amp; **22 outils MCP** | [**Dossier Labo Qwen 4 →**](https://0xcyberlitech.com/labo-qwen4-moe.html)<br/>[**Blueprint &amp; Circuit 9 Vues →**](https://0xcyberlitech.com/blueprint-jarvis.html)<br/>[**Livre Blanc JARVIS →**](https://0xcyberlitech.com/jarvis-rd.html) | [**Dépôt GitHub JARVIS →**](https://github.com/0xCyberLiTech/JARVIS)<br/>[<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer JARVIS sur GitHub" />](https://github.com/0xCyberLiTech/JARVIS) |

<div align="center">

| **Tunnel Kill Chain 6 Arches (Verre Borosilicate)** | **Bastion 3D · Carte Mère Vectorielle &amp; Falco eBPF** | **Bâtiment 3D Synoptique Vivant (AST 690/690)** |
|:---:|:---:|:---:|
| [![Tunnel Kill Chain 6 Arches](https://raw.githubusercontent.com/0xCyberLiTech/JARVIS/main/assets/jarvis-holo-killchain.png)](https://0xcyberlitech.com/blueprint-jarvis.html#bp-holo3d) | [![Bastion 3D Falco eBPF](https://raw.githubusercontent.com/0xCyberLiTech/JARVIS/main/assets/jarvis-holo-bastion.png)](https://0xcyberlitech.com/blueprint-jarvis.html#bp-holo3d) | [![Synoptique 3D AST 690/690](https://raw.githubusercontent.com/0xCyberLiTech/JARVIS/main/assets/jarvis-holo-synoptic.png)](https://0xcyberlitech.com/blueprint-jarvis.html#bp-holo3d) |

[**Lancer la Démo Cinéma Holo 3D V3.8 (HD 1080p · 7m07 · Coquille HUD Vectorielle) sur 0xcyberlitech.com →**](https://0xcyberlitech.com/blueprint-jarvis.html#bp-holo3d)

</div>

---


<details>
<summary><b>[SYNOPTIQUE INTERACTIF] Ouvrir le Graphe d'Architecture (Technologie GitHub Mermaid Zoom/Pan)</b></summary>

```mermaid
flowchart LR
    WAN["[WAN] Flux Internet Hostiles 24/7"] --> FW["[DEFENSE] Filtrage Perimetrique<br/>Suricata IDS · CrowdSec WAF"]
    FW --> PVE["[HYPERVISEUR] Dorsale Proxmox VE 9<br/>Isolation VLAN & VMs Dediees"]
    PVE --> SOC["[SOC] Cockpit Extreme HUD v5.5<br/>38 Tuiles · Falco eBPF EDR · Studio"]
    PVE --> JARVIS["[IA] JARVIS Stark Mark-VII + 12 Holo 3D<br/>Triple LLM (Qwen 4 35B MoE) · RTX 5080 16GB"]
    SOC <-->|"Bus Telemetrique Read-Only < 200ms"| JARVIS
    JARVIS --> VOICE["[AUDIO] Boucle Vocale Souveraine<br/>Faster-Whisper STT · Antoine HD TTS"]
    SOC --> PORTAL["[PORTAIL] Portail R&D Officiel<br/>https://0xcyberlitech.com"]
    JARVIS --> PORTAL
```

</details>

---

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 02 // CARTOGRAPHIE 3D DES CONTRIBUTIONS & TÉLÉMÉTRIE D'INGÉNIERIE
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

<div align="center">

<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/github-metrics.svg" alt="Cartographie isométrique 3D des contributions et télémétrie GitHub 0xCyberLiTech" width="58%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/telemetry-activity-hud.svg" alt="Télémétrie d'ingénierie et courbe d'activité souveraine 0xCyberLiTech" width="100%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/radar-mastery-hud.svg" alt="Radar polygonal de maîtrise technologique et répartition des 138 tutoriels et 203 pages" width="100%" />

</div>

---

## <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/icons/wire-plan.svg" width="18" height="18" align="absmiddle" alt="" /> 03 // CATALOGUE DES ATELIERS TECHNIQUES & RUNBOOKS (DEBIAN 12 · 13 · 14)
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/glow-section-cyan.svg" width="100%" alt="" />

L'ensemble des procédures d'infrastructure, de durcissement et de supervision ci-dessous est maintenu selon le principe de **Vérité Vraie** (`Debian 12 Bookworm · Debian 13 Trixie · Debian 14 Forky`, `Docker Compose v2`, `systemd`, `nftables`/`ufw`).

| Domaine | Atelier Technique | Périmètre Opérationnel & Technologies | Dossiers | Accès Direct |
|:---|:---|:---|:---:|:---:|
| **SANCTUAIRE R&D** | [**JARVIS Mark-VII**](https://github.com/0xCyberLiTech/JARVIS) | Orchestrateur IA souverain Triple LLM Plug &amp; Play (Qwen 4 35B MoE `b13171` / Ministral 14B / Qwen 9B), 12 Skills, 12 scènes Holo 3D, Zabbix 8 MCP | `Vitrine` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer JARVIS" />](https://github.com/0xCyberLiTech/JARVIS) |
| **SANCTUAIRE R&D** | [**SOC Cockpit v5.5**](https://github.com/0xCyberLiTech/SOC) | Poste de commandement Cyberdéfense 38 tuiles, Suricata IDS, CrowdSec WAF, Falco `modern_ebpf` EDR, Wazuh SIEM | `Vitrine` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer SOC" />](https://github.com/0xCyberLiTech/SOC) |
| **CYBERDÉFENSE** | [**Cybersécurité**](https://github.com/0xCyberLiTech/Cybersecurite) | Durcissement Debian 12, 13 & 14, Suricata 7 IDS/IPS, CrowdSec ipset noyau, sécurisation | `18` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Cybersécurité" />](https://github.com/0xCyberLiTech/Cybersecurite) |
| **CYBERDÉFENSE** | [**Firewall**](https://github.com/0xCyberLiTech/Firewall) | Filtrage réseau Netfilter, `nftables` Zero-Trust, `ufw`, `iptables`, cloisonnement DMZ/VLAN | `4` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Firewall" />](https://github.com/0xCyberLiTech/Firewall) |
| **CYBERDÉFENSE** | [**Proxy**](https://github.com/0xCyberLiTech/Proxy) | Filtrage HTTP/HTTPS avec Squid Proxy, SSL Bump, HAProxy sous Debian 12, 13 & 14 | `9` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Proxy" />](https://github.com/0xCyberLiTech/Proxy) |
| **CYBERDÉFENSE** | [**OpenVAS**](https://github.com/0xCyberLiTech/OpenVAS) | Scanner de vulnérabilités Greenbone (GVM), audit CVE & remédiation | `7` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer OpenVAS" />](https://github.com/0xCyberLiTech/OpenVAS) |
| **CYBERDÉFENSE** | [**SSH**](https://github.com/0xCyberLiTech/SSH) | Bastion OpenSSH, authentification par clés Ed25519, tunnels sécurisés | `3` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer SSH" />](https://github.com/0xCyberLiTech/SSH) |
| **CYBERDÉFENSE** | [**Cryptographie**](https://github.com/0xCyberLiTech/Cryptographie) | Chiffrement symétrique/asymétrique, PKI X.509, certificats TLS OpenSSL | `2` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Cryptographie" />](https://github.com/0xCyberLiTech/Cryptographie) |
| **SIEM & NOC** | [**Graylog**](https://github.com/0xCyberLiTech/Graylog) | Centralisation SIEM des journaux Linux/Windows, pipelines et dashboards | `13` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Graylog" />](https://github.com/0xCyberLiTech/Graylog) |
| **SIEM & NOC** | [**Zabbix**](https://github.com/0xCyberLiTech/Zabbix) | Supervision d'infrastructure Zabbix 8.0 LTS & Serveur MCP officiel (`piOS`), triggers et alertes | `10` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Zabbix" />](https://github.com/0xCyberLiTech/Zabbix) |
| **SIEM & NOC** | [**Checkmk**](https://github.com/0xCyberLiTech/Checkmk) | Monitoring multi-nœuds haute précision, agents Linux/Windows et règles | `2` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Checkmk" />](https://github.com/0xCyberLiTech/Checkmk) |
| **SIEM & NOC** | [**Nagios**](https://github.com/0xCyberLiTech/Nagios) | Supervision réseau Nagios Core, plugins NRPE et contrôles de services | `10` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Nagios" />](https://github.com/0xCyberLiTech/Nagios) |
| **SIEM & NOC** | [**Smokeping**](https://github.com/0xCyberLiTech/Smokeping) | Métrologie WAN, mesure de latence/jitter ICMP et graphes RRD | `1` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Smokeping" />](https://github.com/0xCyberLiTech/Smokeping) |
| **SIEM & NOC** | [**Supervision**](https://github.com/0xCyberLiTech/Supervision) | Fondamentaux d'observabilité NOC/SOC, protocoles SNMP et architecture | `1` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Supervision" />](https://github.com/0xCyberLiTech/Supervision) |
| **INFRA & VIRTUALISATION** | [**Proxmox VE 8 & 9**](https://github.com/0xCyberLiTech/Proxmox) | Montage Bare-Metal BIOS/UEFI, ZFS, LVM-Thin, KVM (`qm`), LXC (`pct`), Pare-feu PVE, Sauvegardes PRA (`vzdump`/PBS) & Cluster HA | `10` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Proxmox" />](https://github.com/0xCyberLiTech/Proxmox) |
| **INFRA & CONTENEURS** | [**Docker**](https://github.com/0xCyberLiTech/Docker) | Conteneurisation Docker Engine, `docker compose` v2, Portainer, réseaux/volumes | `23` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Docker" />](https://github.com/0xCyberLiTech/Docker) |
| **INFRA & RÉSEAU** | [**DNS (BIND9)**](https://github.com/0xCyberLiTech/DNS) | Serveurs DNS Maître/Esclave BIND9, zones directes/inverses Debian 12, 13 & 14 | `4` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer DNS" />](https://github.com/0xCyberLiTech/DNS) |
| **INFRA & RÉSEAU** | [**DHCP**](https://github.com/0xCyberLiTech/DHCP) | Attribution dynamique IP, réservations MAC et segmentation sous Debian | `4` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer DHCP" />](https://github.com/0xCyberLiTech/DHCP) |
| **INFRA & RÉSEAU** | [**NTPsec**](https://github.com/0xCyberLiTech/NTPsec) | Synchronisation horaire atomique sécurisée pour corrélation forensique | `1` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer NTPsec" />](https://github.com/0xCyberLiTech/NTPsec) |
| **WEB & DATA** | [**Apache2 / LAMP**](https://github.com/0xCyberLiTech/Apache2) | Stack Web Debian (Apache2, PHP, MariaDB), VirtualHosts SSL/TLS | `7` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Apache2" />](https://github.com/0xCyberLiTech/Apache2) |
| **WEB & DATA** | [**MySQL / MariaDB**](https://github.com/0xCyberLiTech/MySQL) | Administration SGBD relationnel, durcissement des accès et sauvegardes | `1` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer MySQL" />](https://github.com/0xCyberLiTech/MySQL) |
| **IA & SYSTÈME** | [**IA Souveraine**](https://github.com/0xCyberLiTech/IA) | Ollama & `llama-server b13171` GPU Blackwell, Triple LLM (Qwen 4 35B MoE / Ministral 14B / Qwen 9B), RAG SQLite-vec, Whisper CUDA | `11` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer IA" />](https://github.com/0xCyberLiTech/IA) |
| **IA & SYSTÈME** | [**Astuces Linux**](https://github.com/0xCyberLiTech/Astuces) | Runbooks d'administration système, diagnostic CLI et automatisation | `7` | [<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/btn-explore.svg" alt="Explorer Astuces" />](https://github.com/0xCyberLiTech/Astuces) |

<!-- MASTER-FOOTER-START -->
<div align="center">
<img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/divider-hud.svg" alt="" width="100%" />

<a href="https://0xcyberlitech.com/">
  <img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/footer-master.svg" alt="0xCyberLiTech — Architecture Cyberdéfense, Ingénierie Déterministe & IA Souveraine" width="100%" />
</a>

<p align="center"><a href="https://0xcyberlitech.com/"><img src="https://raw.githubusercontent.com/0xCyberLiTech/0xcyberlitech/main/assets/badge-antigravity.svg" alt="Architecturé par Marc & Antigravity (Google DeepMind)" width="520" /></a></p>

<sub><b>Architecturé &amp; Forgé par Marc &amp; Antigravity (Google DeepMind)</b> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/"><b>0xcyberlitech.com</b></a> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/soc-rd.html">Architecture SOC Cockpit v5.5</a> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/jarvis-rd.html">Architecture JARVIS Mark-VII</a> &nbsp;·&nbsp; <a href="https://0xcyberlitech.com/blueprint-jarvis.html">Blueprint Matériel RTX 5080</a></sub>

</div>
<!-- MASTER-FOOTER-END -->
