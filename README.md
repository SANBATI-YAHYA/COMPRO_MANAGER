<div align="center">

# COMPRO_MANAGER

### Piloter l’activité. Clarifier les priorités. Faire avancer les projets.

Une proposition d’application de gestion d’entreprise qui réunit projets, tâches et équipes dans un espace de travail organisé.

<br>

**Concept fonctionnel · Architecture cible · Documentation de présentation**

</div>

---

## Sommaire

- [Le projet](#le-projet)
- [Le problème à résoudre](#le-problème-à-résoudre)
- [Objectifs](#objectifs)
- [Fonctionnalités envisagées](#fonctionnalités-envisagées)
- [Architecture cible](#architecture-cible)
- [Parcours utilisateur](#parcours-utilisateur)
- [Modèle métier](#modèle-métier)
- [Principes de conception](#principes-de-conception)
- [État et prochaines étapes](#état-et-prochaines-étapes)

## Le projet

COMPRO_MANAGER a pour ambition de simplifier la coordination du travail au sein d’une entreprise. La solution proposée rassemble le suivi des projets, la répartition des tâches et la visibilité sur les responsabilités dans un outil central.

L’idée directrice est simple : chaque membre doit pouvoir comprendre **ce qui doit être fait, qui en est responsable et où en est le travail**.

> **À propos de cette documentation**  
> Le fichier `Prompt.txt` fourni est vide et aucun code applicatif n’est présent dans ce dossier. Ce README décrit donc une proposition de produit et d’architecture, pas des fonctionnalités déjà implémentées.

## Le problème à résoudre

Lorsque les informations de travail sont réparties entre plusieurs fichiers, messages ou outils, il devient difficile de garder une vue commune sur les priorités. Les responsabilités et les échéances peuvent manquer de clarté, et le suivi de l’avancement demande des échanges supplémentaires.

COMPRO_MANAGER propose de répondre à ces difficultés en offrant un point de référence commun pour :

| Besoin | Réponse proposée |
|---|---|
| Comprendre les priorités | Un tableau de bord synthétique et des échéances visibles |
| Répartir le travail | Des tâches attribuées à des responsables identifiés |
| Suivre l’avancement | Des états de projet et de tâche cohérents |
| Piloter l’activité | Des indicateurs construits à partir des données de suivi |

## Objectifs

1. **Centraliser** les informations essentielles relatives aux projets et aux tâches.
2. **Clarifier** les responsabilités, les priorités et les échéances.
3. **Suivre** l’avancement du travail avec une information partagée.
4. **Faciliter** la prise de décision grâce à une vue synthétique de l’activité.
5. **Préparer** une base évolutive, structurée autour de règles métier clairement définies.

## Fonctionnalités envisagées

### Tableau de bord

Vue d’ensemble des projets actifs, des tâches à traiter, des échéances proches et de l’avancement global.

### Gestion des projets

Création et consultation de projets avec description, responsable, dates importantes et état d’avancement.

### Suivi des tâches

Création de tâches liées à un projet, attribution à un collaborateur, définition d’une priorité et d’une échéance, puis mise à jour du statut.

### Gestion des utilisateurs

Organisation des comptes et des rôles afin d’adapter l’accès aux responsabilités de chacun.

### Rapports d’activité

Synthèse des informations disponibles pour aider les responsables à repérer les retards, les charges et l’état des projets.

Ces fonctionnalités constituent un périmètre initial à valider avec les utilisateurs avant la réalisation.

## Architecture cible

Pour une première version, un **monolithe modulaire** est proposé : il conserve un déploiement simple tout en séparant les responsabilités et les domaines fonctionnels. Cette approche évite d’introduire prématurément la complexité de services distribués.

```mermaid
flowchart TB
    U[Administrateur · Responsable · Collaborateur]
    UI[Interface utilisateur]
    APP[Couche applicative<br/>Cas d’utilisation et autorisations]
    DOMAIN[Domaine métier<br/>Projets · Tâches · Utilisateurs]
    INFRA[Infrastructure<br/>Persistance · Journalisation · Intégrations]
    DB[(Base de données)]

    U --> UI
    UI --> APP
    APP --> DOMAIN
    DOMAIN --> INFRA
    INFRA --> DB
```

### Rôle de chaque couche

| Couche | Responsabilité |
|---|---|
| Interface utilisateur | Présenter les informations et recueillir les actions de l’utilisateur |
| Couche applicative | Orchestrer les cas d’utilisation et vérifier les autorisations |
| Domaine métier | Porter les règles, les validations et les transitions d’état |
| Infrastructure | Gérer le stockage, la journalisation et les intégrations techniques |

### Modules fonctionnels

```text
COMPRO_MANAGER
├── Utilisateurs et rôles
├── Projets
├── Tâches et affectations
├── Tableau de bord
└── Rapports
```

Les choix de langage, de framework, de base de données et de déploiement restent à déterminer. Ils devront être documentés une fois la stack technique définie.

## Parcours utilisateur

```mermaid
flowchart LR
    A[Configurer l’espace<br/>et les utilisateurs]
    B[Créer un projet<br/>et ses objectifs]
    C[Décomposer en tâches<br/>et attribuer les responsables]
    D[Mettre à jour<br/>l’avancement]
    E[Consulter les indicateurs<br/>et ajuster le plan]

    A --> B --> C --> D --> E
    E -. nouveau cycle .-> C
```

1. L’administrateur prépare l’espace de travail et les accès.
2. Le responsable crée un projet, précise son objectif et fixe ses échéances.
3. Les tâches sont définies et attribuées aux membres concernés.
4. Les collaborateurs mettent à jour l’état de leurs tâches.
5. Le responsable examine l’avancement et ajuste les priorités si nécessaire.

## Modèle métier

```mermaid
erDiagram
    ROLE ||--o{ UTILISATEUR : attribue
    UTILISATEUR ||--o{ PROJET : "responsable de"
    PROJET ||--|{ TACHE : contient
    UTILISATEUR ||--o{ TACHE : "prend en charge"

    ROLE {
        int id
        string nom
    }
    UTILISATEUR {
        int id
        string nom
        string email
    }
    PROJET {
        int id
        string titre
        string statut
        date date_debut
        date date_echeance
    }
    TACHE {
        int id
        string titre
        string priorite
        string statut
        date date_echeance
    }
```

Ce modèle est volontairement conceptuel. Les règles précises — par exemple la réattribution, l’archivage, l’historique des modifications et la suppression — restent à définir.

## Principes de conception

- **Séparation des responsabilités :** garder l’interface, les traitements métier et la persistance indépendants.
- **Autorisations explicites :** contrôler les actions selon le rôle, sans se limiter au masquage d’éléments dans l’interface.
- **Données cohérentes :** valider les entrées et encadrer les changements d’état.
- **Traçabilité adaptée :** conserver l’historique des changements importants lorsque le besoin le justifie.
- **Évolutivité pragmatique :** commencer par des modules bien séparés et faire évoluer l’architecture selon les besoins réels.
- **Qualité vérifiable :** prévoir des tests pour les règles métier et les parcours principaux.

Ces éléments sont des principes recommandés pour la conception ; leur présence dans une application devra être confirmée lors de l’implémentation.

## État et prochaines étapes

### État actuel

Ce document constitue une base de présentation et de cadrage. Le périmètre fonctionnel, les technologies, les écrans et les procédures d’installation ne sont pas encore confirmés.

### Étapes proposées

1. Confirmer le problème métier et les utilisateurs cibles.
2. Prioriser les fonctionnalités de la première version.
3. Définir les règles de gestion, les rôles et les états possibles.
4. Choisir la stack technique et concevoir les écrans principaux.
5. Réaliser un premier parcours complet : création d’un projet, attribution de tâches et suivi.
6. Ajouter les tests, la documentation d’installation et des captures d’écran réelles.

## Présentation en une phrase

> **COMPRO_MANAGER est une proposition d’outil de gestion qui rassemble projets, tâches et responsabilités afin d’offrir aux équipes une vision claire du travail à accomplir et de son avancement.**
