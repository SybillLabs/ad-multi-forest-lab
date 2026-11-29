<h1 align="center">
    🛠️ Construire et sécuriser Novalys
</h1>

## `> quickstart`
Mettre en place une infrastructure de domaine exploitable par une PME : annuaire structuré, délégation, stratégies, administration distante, gestion sécurisée des comptes locaux et services réseau.

## `> company_organizational_chart`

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

## `> naming_convention`

### Account

### Global

### Domain Local

### Permission




## `> guides`
- [Annuaire et services de base](/docs/01-novalys-securite/guides/annuaire-services-base.md)
- [Sécurité Active Directory](/docs/01-novalys-securite/guides/securite-ad.md)
- [Stratégies de groupe](/docs/01-novalys-securite/guides/strategies-groupe.md)
- [Gestion des administrateurs locaux](/docs/01-novalys-securite/guides/administrateurs-locaux.md)
- [Accès temporaire d'un intervenant externe](/docs/01-novalys-securite/guides/acces-temporaire.md)