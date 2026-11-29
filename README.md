<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,100:1a1a2e&fontColor=FF003C&fontSize=48&height=160&width=900&text=Infrastructure%20Windows%20multi-forêt&section=header&animation=fadeIn" alt="Header"/>
</p>

![VMware Workstation](https://img.shields.io/badge/VMware%20Workstation-green?logo=vmware&logoColor=white&color=%23607078)
![VyOS](https://img.shields.io/badge/VyOS-green?color=%23607078)
![Windows Server 2025](https://img.shields.io/badge/Windows%20Server%202025-green?color=%2380B3FF)
![Windows 11](https://img.shields.io/badge/Windows%2011-green?color=%2380B3FF)
![Active Directory](https://img.shields.io/badge/Active%20Directory-green?color=%2380B3FF)
![Windows Admin Center](https://img.shields.io/badge/Windows%20Admin%20Center-green?color=%2380B3FF)
![PowerShell](https://img.shields.io/badge/PowerShell-green?logo=powershell&logoColor=white&color=%2380B3FF)

> [!NOTE]
> Ce dépôt est référencé depuis [**SysNet Practice Labs**](https://github.com/SybillLabs/sysnet-practice-labs), le hub central de mes labs d'administration d'infrastructure sécurisée.

## `> overview`
NOVALYS (Lille) vient d'acquérir ALTARIS (Paris). Chaque entreprise dispose de sa propre infrastructure Active Directory, et la collaboration doit se mettre en place progressivement, sans migration immédiate des comptes d'ALTARIS.

Ce dépôt documente la conception et le déploiement d'une infrastructure Windows Server multi-forêts répondant à ce besoin : deux forêts (`novalys.local` et `altaris.local`) hébergées sur deux sites interconnectés par un routeur VyOS, puis reliées par une approbation de forêt unidirectionnelle. Les utilisateurs d'ALTARIS peuvent accéder à des ressources ciblées de NOVALYS, sans que l'inverse soit possible.

Le périmètre couvre l'annuaire et la sécurité Active Directory (FGPP, LAPS, accès temporaire), les stratégies de groupe, les services de fichiers (DFS, FSRM), l'administration centralisée (WAC, IPAM), l'intégration inter-forêts, et en complément le contrôle d'accès dynamique (DAC).

> [!NOTE]
> Dans Active Directory, la forêt constitue la frontière de sécurité. Le modèle multi-forêts permet à chaque entreprise de conserver son annuaire, ses administrateurs et ses politiques. L'approbation unidirectionnelle applique le principe du moindre privilège : NOVALYS fait confiance aux comptes d'ALTARIS pour l'accès à ses ressources, mais ALTARIS ne reçoit aucun accès en retour.

## `> initial_model`
![initial_model](/ressources/images_readme/initial_model.png)

## `> addressing_plan`

Deux réseaux interconnectés par le routeur : Lille `172.20.10.0/24` (novalys.local) et Paris `172.20.20.0/24` (altaris.local).

| Équipement | Adresse IP / Mode                  | Rôles                                                            | Réseau VMware      | PC Hôte |
| ---------- | ---------------------------------- | ---------------------------------------------------------------- | ------------------ | ------- |
| RTR-VyOS   | WAN : DHCP                         | Routeur interface Internet                                       | NAT : VMnet08      | PC1     |
|            | LAN 1 : 172.20.10.254/24           | Routeur interface Novalys                                        | LAN : VMnet03      |         |
|            | LAN 2 : 172.20.20.254/24           | Routeur interface Altaris                                        | PONT : LAB-PONT-PC |         |
| LIL-DC01   | 172.20.10.1/24                     | DC / AD-DS / DHCP / DNS / GPO / LAPS / PSO / DFS-R / Approbation | LAN : VMnet03      | PC1     |
| LIL-SRV01  | 172.20.10.2/24                     | NTFS / Partage de fichiers / DFS / Réplication / FSRM / IPAM     | LAN : VMnet03      | PC1     |
| LIL-ADM01  | 172.20.10.51/24 (Réservation DHCP) | Poste d'administration Novalys / WAC                             | LAN : VMnet03      | PC1     |
| LIL-CLI01  | Dynamique DHCP                     | Poste client Windows 11 Novalys                                  | LAN : VMnet03      | PC1     |
| PAR-DC01   | 172.20.20.1/24                     | DC / AD-DS / DHCP / DNS / GPO / Approbation                      | PONT : LAB-PONT-PC | PC2     |
| PAR-CLI01  | Dynamique DHCP                     | Poste client Windows 11 Altaris                                  | PONT : LAB-PONT-PC | PC2     |

> [!NOTE]
> `LAB-PONT-PC` est un réseau VMware en pont sur la carte Ethernet physique de chaque PC, les deux cartes étant reliées par un câble direct. Il prolonge le LAN Altaris du routeur VyOS (PC1) jusqu'aux machines de Paris (PC2).
>
>  Les deux PC accèdent à Internet par le Wi-Fi via la box ; la liaison Ethernet est dédiée au labo et isolée du réseau de la box. Cette répartition sur deux PC permet de lancer toutes les machines virtuelles en même temps, et tout le trafic entre Lille et Paris transite par le routeur.

## `> vm_resources`

| Machine   | OS                  | vCPU | RAM | Disque |
| --------- | ------------------- | ---- | --- | ------ |
| RTR-VyOS  | VyOS 2026.03        | 2    | 2   | 10 Go  |
| LIL-DC01  | Windows Server 2025 | 2    | 4   | 100 Go |
| LIL-SRV01 | Windows Server 2025 | 2    | 4   | 100 Go |
| LIL-ADM01 | Windows 11          | 2    | 4   | 64 Go  |
| LIL-CLI01 | Windows 11          | 2    | 4   | 64 Go  |
| PAR-DC01  | Windows Server 2025 | 2    | 4   | 100 Go |
| PAR-CLI01 | Windows 11          | 2    | 4   | 64 Go  |

## `> index`

1. 🛠️ [Construire et sécuriser Novalys](/docs/01-novalys-securite/README.md)
    - [ ] Annuaire et services de base
    - [ ] Sécurité Active Directory
    - [ ] Stratégies de groupe
    - [ ] Gestion des administrateurs locaux
    - [ ] Accès temporaire d'un intervenant externe
2. 📂 [Services de fichiers Novalys](/docs/02-services-fichiers/README.md)
    - [ ] Groupes et permissions NTFS
    - [ ] Partage, espace de noms et réplication
    - [ ] FSRM : quotas, filtrage, classification et archivage
    - [ ] Administration centralisée : WAC et IPAM
3. 🛠️ [Déploiement Altaris](/docs/03-altaris-deployment/README.md)
    - [ ] Annuaire et services de base
    - [ ] Stratégies de groupe
4. 🧬 [Intégrer les deux entreprises](/docs/04-integration/README.md)
    - [ ] Relation d'approbation
    - [ ] Résolution DNS
    - [ ] GPO de restriction
    - [ ] Accès au dossier Commercial
    - [ ] Restriction d'accès
5. 🔄 [Changement d'approche](/docs/05-dac/README.md)
    - [ ] Dynamic Access Control
    - [ ] Configuration

## `> final_model`
![maquette_VM](/ressources/images_readme/maquette_VM.jpg)

---

<p align="center">
    <a href="https://github.com/SybillLabs">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,100:0d0d0d&fontColor=FF003C&fontSize=32&height=100&width=900&text=%5BEOF%20-%20From%20SybillLabs%5D&section=footer"/>
    </a>
</p>