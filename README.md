# SAE KerLogis – Analyse de risques et maquette d'infrastructure

Dépôt de l'équipe **BreizhOps Conseil** pour la SAE R5 (parcours **PilPro**).

Notre client, KerLogis (logistique et transport, Brest / Lorient, bientôt Rennes), doit prouver à un client grand compte et à son assureur qu'il maîtrise ses risques cyber et qu'il sait reprendre son activité après un incident. On travaille en Kanban, par releases de deux semaines, avec une démo client à la fin de chacune.

## L'équipe

| Membre | Rôle principal | Coordination du flux |
| --- | --- | --- |
| Yolan | Sécurité plateforme / réseau, étude financière (R3) | R0 |
| Melvin | Référent EBIOS RM | R3 |
| Benjamin | Référent technique (Proxmox, sauvegardes, supervision) | R2 |
| Elouan | Référent documentation, étude financière (R2) | R1 |

Le détail des rôles par release et la répartition des stories sont dans le [dossier de cadrage](docs/cadrage/dossier-cadrage-R0.md#0-léquipe-prestataire).

## Planning

```mermaid
gantt
    title Plan de release KerLogis
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Releases
    R0 Cadrage                  :r0, 2026-11-23, 2026-12-04
    R1 Socle (MVP), S3          :r1a, 2026-12-07, 2026-12-11
    Pause entreprise (S51 à S2) :crit, p, 2026-12-14, 2027-01-17
    R1 Socle (MVP), S4          :r1b, 2027-01-18, 2027-01-22
    R2 Sécuriser                :r2, 2027-01-25, 2027-01-29
    R3 Prouver et décider       :r3, 2027-02-01, 2027-02-05
    section Démos client
    Revue R0                    :milestone, 2026-12-04, 0d
    Revue R1 (MVP)              :milestone, 2027-01-22, 0d
    Revue R2                    :milestone, 2027-01-29, 0d
    Revue R3                    :milestone, 2027-02-05, 0d
    Restitution finale          :milestone, 2027-02-08, 0d
```

Le projet est en pause pendant la période en entreprise (semaines 51 à 53 de 2026 et 1 à 2 de 2027) et reprend le 18/01. Restitution finale le lundi 08/02/2027 (dernière séance de SAE). Tous les livrables sont déposés dans ce dépôt.

**MVP (R1)** : le WMS (Odoo + PostgreSQL) tourne sur Proxmox, l'administration se fait avec des comptes nominatifs + MFA, il est sauvegardé chaque nuit avec PBS et la restauration est testée et chronométrée. Ateliers EBIOS 1 et 2 livrés.

## Organisation du dépôt

```
backlog/              Product Backlog versionné (v0 = R0, v1 = 01/12), CSV + JSON
docs/cadrage/         Analyse de la demande, parties prenantes, story map, DoD, Kanban, plan de release
docs/ebios/           Ateliers EBIOS RM 1 à 5, tableau de risques, plan de traitement
docs/technique/       Procédures (installation, restauration, exploitation) et schémas draw.io
docs/etude-pilpro/    Étude financière : sur site vs cloud, Rennes, pics de saison
gestion-projet/       Journal de bord, comptes rendus PO, release notes, mails
scripts/              Script d'initialisation du tableau GitHub Projects
```

## Fonctionnement Kanban

- Tableau : GitHub Projects du dépôt, partagé en lecture avec le PO.
- Colonnes : À faire → Analyse (WIP 3) → En cours (WIP 3) → À vérifier (WIP 2) → Terminé, + étiquette `bloqué`.
- Classes de service : `expedite`, `date-fixe`, `standard`, `intangible`.
- Une carte = une story du backlog, avec un responsable et un relecteur différent.
- Règles de sortie et Definition of Done : voir le [dossier de cadrage](docs/cadrage/dossier-cadrage-R0.md#5-tableau-kanban).

Pour créer les cartes à partir du backlog :

```bash
gh auth refresh -s project
python3 scripts/kanban_setup.py <owner>/<repo> <numéro-du-projet> --dry-run   # vérifier
python3 scripts/kanban_setup.py <owner>/<repo> <numéro-du-projet>
```

## Conventions

- Commits en français, au présent : `ajoute la procédure de restauration PBS (US-31)`.
- On cite l'ID de la story dans le commit ou la PR quand c'est lié à une carte.
- Toute décision qui touche le périmètre, le planning ou l'architecture va dans le [journal de bord](gestion-projet/journal-de-bord.md).
- Pas de mot de passe ni de clé dans le dépôt.
