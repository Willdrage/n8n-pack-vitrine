# Pack Freelance n8n

**15 workflows n8n reliés entre eux pour automatiser l'activité d'un développeur ou consultant freelance en France** : demandes de contact, devis et relances, factures et relances d'impayés, accueil client, suivi du temps, rapport mensuel de chiffre d'affaires et de cotisations, surveillance de sites, sauvegardes, veille de missions et prospection locale.

> **Site de présentation : [willdrage.github.io/n8n-pack-vitrine](https://willdrage.github.io/n8n-pack-vitrine/)**
>
> Ce dépôt est une **vitrine** : il présente l'architecture et les choix techniques du projet. Les workflows eux-mêmes ne sont pas publiés ici.

![Architecture du pack](visuels/architecture.png)

## En chiffres

| | |
|---|---|
| Workflows | 15 (4 socle + 11 métier), environ 390 nœuds |
| Données | 7 Data tables n8n : clients, devis, factures, temps, sites, missions, prospects |
| Entrées | 10 formulaires (2 publics, 8 internes protégés) et 1 webhook |
| Réglages | 48, tous centralisés dans un seul workflow de configuration |
| Version | 1.0.0 (octobre 2026), testée sur n8n 2.43.7 |

## Architecture

- **Un socle commun** que tous les workflows appellent : `A · Config` charge les réglages, `B · Notifier` envoie les notifications par e-mail ou Telegram, `C · Alerte erreurs` est le workflow d'erreur partagé, qui prévient dès qu'un traitement échoue. `Setup` crée les tables à l'installation.
- **Des workflows métier**, numérotés de 1 à 11 dans l'ordre de l'activité et regroupés en trois familles : trouver et signer (missions, prospection, leads, devis, onboarding), produire et encaisser (temps, factures, rapport, brief du matin), surveiller et protéger (sites, sauvegardes).
- **Des workflows qui s'enchaînent** : un devis accepté lance automatiquement l'onboarding du client ; les sauvegardes archivent les tables et les workflows via l'API n8n.
- **Des sources publiques sans clé** : flux RSS Codeur.com, BOAMP, annuaire des entreprises (INSEE / RNE) et RDAP pour l'expiration des noms de domaine.

![Workflow 4 · Devis : saisie, réponse du client et relances automatiques](visuels/wf-11-devis.png)

## Fiabilité et qualité

- **Banc de test isolé** : une seconde instance n8n dans Docker, avec un faux serveur mail (Mailpit), et des scripts de tests de bout en bout (Node.js) qui installent le pack sur une instance vierge, soumettent les formulaires et vérifient les e-mails envoyés, sans jamais toucher à l'instance de production.
- **Validation automatique** de chaque workflow avant import : types et versions de nœuds, paramètres, connexions et références entre nœuds.
- **Relances sûres** : une relance n'est comptée que si l'e-mail est vraiment parti ; jamais deux relances le même jour ; un récapitulatif unique par exécution.
- **Respect des règles** : les entreprises qui s'opposent à la prospection (diffusion partielle INSEE) sont toujours écartées.

## Installation et distribution

- **Chemin A** : n8n auto-hébergé avec Docker Compose, import des workflows en ligne de commande avec conservation des identifiants internes.
- **Chemin B** : n8n Cloud ou sans ligne de commande, grâce à un workflow « installateur » qui recrée workflows, identifiants et liens via l'API n8n, vérifie l'instance cible et ne crée rien en double.
- **Packaging** : archive versionnée (SemVer, changelog), guides d'installation et d'utilisation, scripts de génération du paquet et des visuels.

![Workflow 1 · Missions : collecte, filtrage et score des annonces](visuels/wf-19-veille-missions.png)

## Stack

n8n 2.x · Docker / Docker Compose · JavaScript (Code nodes, Luxon) · Node.js (tests de bout en bout) · PowerShell · API REST n8n · SMTP / Telegram · RSS

## Méthode

Projet personnel conçu et piloté avec **Claude** (développement assisté par IA) : rédaction d'une spécification commune, génération des workflows, puis validation et tests systématiques sur le banc isolé avant chaque version.

## Auteur

Ariel Gravelet, développeur back-end. [LinkedIn](https://www.linkedin.com/in/ariel-gravelet) · [GitHub](https://github.com/Willdrage)
