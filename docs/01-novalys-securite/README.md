<h1 align="center">
    🛠️ Construire et sécuriser Novalys
</h1>

## `> quickstart`
Mettre en place une infrastructure de domaine exploitable par une PME : annuaire structuré, délégation, stratégies, administration distante, gestion sécurisée des comptes locaux et services réseau.

## `> org_chart`

```mermaid
flowchart TD
    HD["<b>Henri Delacroix</b><br/>Directeur général"]

    CF["<b>Claire Fontaine</b><br/>Assistante de direction"]
    AR["<b>Antoine Rousseau</b><br/>Secrétaire général"]

    IG["<b>Isabelle Garnier</b><br/>Responsable RH"]
    TP["<b>Thomas Perrin</b><br/>Chargé de recrutement"]
    NH["<b>Nadia Haddad</b><br/>Gestionnaire administration du personnel"]

    PM["<b>Philippe Mercier</b><br/>Responsable comptable"]
    ED["<b>Émilie Dupuis</b><br/>Comptable"]
    YC["<b>Yanis Cherif</b><br/>Comptable fournisseurs"]

    SL["<b>Sophie Lambert</b><br/>Responsable commerciale"]
    JM["<b>Julien Moulin</b><br/>Commercial grands comptes"]
    AMR["<b>Amandine Roche</b><br/>Assistante commerciale"]

    DGI["<b>David Girard</b><br/>Responsable support"]
    LC["<b>Léa Carpentier</b><br/>Technicienne support N1"]
    MA["<b>Mehdi Aubert</b><br/>Technicien support N1"]

    OB["<b>Olivier Blanc</b><br/>Responsable technique"]
    CAM["<b>Camille Fabre</b><br/>Ingénieure systèmes"]
    RV["<b>Romain Vidal</b><br/>Développeur"]

    HD --> CF
    HD --> AR
    HD --> IG
    HD --> PM
    HD --> SL
    HD --> DGI
    HD --> OB

    IG --> TP
    IG --> NH
    PM --> ED
    PM --> YC
    SL --> JM
    SL --> AMR
    DGI --> LC
    DGI --> MA
    OB --> CAM
    OB --> RV

    classDef direction fill:#80B3FF,stroke:#3D6FB8,color:#0B1220
    classDef rh fill:#B39DDB,stroke:#7E57C2,color:#0B1220
    classDef compta fill:#81C784,stroke:#43A047,color:#0B1220
    classDef commercial fill:#FFB74D,stroke:#F57C00,color:#0B1220
    classDef support fill:#4DD0E1,stroke:#00838F,color:#0B1220
    classDef technique fill:#F48FB1,stroke:#C2185B,color:#0B1220

    class HD,CF,AR direction
    class IG,TP,NH rh
    class PM,ED,YC compta
    class SL,JM,AMR commercial
    class DGI,LC,MA support
    class OB,CAM,RV technique
```

> [!NOTE]
> NOVALYS est une entreprise fictive. Ses salariés, présentés dans cet organigramme, sont fictifs et leurs noms ont été générés par IA. Toute ressemblance avec des personnes ou des entreprises réelles serait fortuite.

## `> naming_convention`

La gestion des droits suit le modèle AGDLP : les comptes (**A**ccounts) sont placés dans des groupes globaux (**G**lobal), eux-mêmes membres de groupes de domaine local (**D**omain **L**ocal), auxquels sont attribuées les permissions (**P**ermissions) sur les ressources. Aucun droit n'est donné directement à un utilisateur.

Exemple : `sophie.lambert` → `GG_COMMERCIAL` → `GDL_COMMERCIAL_M` → permission Modification sur le dossier COMMERCIAL.

### Account

- Utilisateurs : `prenom.nom`, en minuscules et sans accents (`sophie.lambert`).
- Comptes d'administration : préfixe `adm-` (`adm-domaine`, `adm-n2`).
- Comptes externes : préfixe `ext-` (`ext-prestataire`).

### Global

Les groupes globaux regroupent les comptes selon leur rôle dans l'entreprise.

- Service : `GG_<SERVICE>` (`GG_COMMERCIAL`).
- Responsables de service : `GG_<SERVICE>_RESP` (`GG_COMMERCIAL_RESP`).

### Domain Local

Les groupes de domaine local représentent un niveau d'accès à une ressource : `GDL_<RESSOURCE>_<NIVEAU>` (`GDL_COMMERCIAL_M`).

### Permission

Le suffixe du groupe de domaine local détermine la permission NTFS appliquée au dossier.

| Suffixe | Niveau       | Permission NTFS            |
| ------- | ------------ | -------------------------- |
| `R`     | Lecture      | Lecture et exécution       |
| `M`     | Modification | Modification               |
| `FC`    | Contrôle     | Contrôle total             |

> [!NOTE]
> Cette section est détaillée dans le guide dédié aux permissions NTFS.

## `> tech_docs`
- **[Annuaire et services de base](/docs/01-novalys-securite/tech_docs/annuaire-services-base.md)**
    - Mise en place du domaine `novalys.local`, de l'arborescence d'OU, des comptes, des groupes, du DNS et du DHCP.
- **[Sécurité Active Directory](/docs/01-novalys-securite/tech_docs/securite-ad.md)**
    - Politiques de mot de passe différenciées, délégation au support, magasin central de modèles d'administration et corbeille AD.
- **[Stratégies de groupe](/docs/01-novalys-securite/tech_docs/strategies-groupe.md)**
    - GPO appliquées aux utilisateurs et aux postes : verrouillage, restrictions, lecteur réseau, Firefox, bannière et administration distante.
- **[Gestion des administrateurs locaux](/docs/01-novalys-securite/tech_docs/administrateurs-locaux.md)**
    - Gestion centralisée et rotation des mots de passe administrateur local avec Windows LAPS.
- **[Accès temporaire d'un intervenant externe](/docs/01-novalys-securite/tech_docs/acces-temporaire.md)**
    - Accès LAPS de 30 minutes pour un prestataire externe, retiré automatiquement à expiration.

---

<p align="center">
  <a href="/README.md"><img alt="Retour à l'index" src="https://img.shields.io/badge/↩_Retour-Index_du_projet-607078"></a>
</p>