# Documentation technique

Référent : Benjamin (Yolan en R2).

## Procédures prévues

| Procédure | Story | Release |
| --- | --- | --- |
| Installation du lab Proxmox | US-20 | R1 |
| Comptes nominatifs et MFA (Proxmox / PBS) | US-40 | R1 |
| Installation du WMS (Odoo + PostgreSQL) | US-21 | R1 |
| Sauvegarde PBS planifiée | US-30 | R1 |
| Restauration du WMS + PV de test | US-31 | R1 |
| Portail client mis à jour et isolé en DMZ | US-24 | R2 |
| Segmentation VLAN et OPNsense, matrice de flux | US-41 | R2 |
| Montée de version du WMS avec sauvegarde testée avant | US-34 | R2 |
| Sauvegarde des autres services et copie externalisée | US-33 | R2 |
| Simulation d'incident, mesures RTO/RPO et PRA | US-60 | R3 |
| Supervision et alertes (si capacité) | US-50 | R3 |

Contraintes du lab (enseignant, 01/12) : Proxmox fourni, VM installées par l'équipe selon les ressources disponibles (livrées en fin de journée après la demande), pas de virtualisation imbriquée ni de cluster. La haute disponibilité est donc recommandée dans l'étude, pas maquettée. Aucune migration pendant les périodes de pointe de KerLogis (Black Friday, Noël).

Les schémas draw.io (`.drawio` + export `.png`) vont dans `schemas/`.

Rappel : aucun mot de passe ni clé dans le dépôt, les secrets restent dans le coffre de l'équipe.
