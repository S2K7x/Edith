# EDITH

Assistant IA personnel sur lunettes connectées M02S. Développé en solo.

**Phase actuelle : découverte matérielle. Aucun code produit tant que la phase 1 de @docs/roadmap.md n'est pas validée.**

## À lire selon la tâche
- Matériel, BLE, Wi-Fi : `docs/hardware.md` (source de vérité sur ce qui est vérifié)
- Architecture : `docs/architecture.md` et `docs/decisions/`
- Objectifs et fonctionnalités : `docs/vision.md`

## Règles
- Trois statuts seulement : **vérifié sur ma paire**, **vu ailleurs**, **supposition**. Un résultat obtenu sur un autre M02S reste « vu ailleurs ».
- Lunettes : lecture seule par défaut. Demander avant toute écriture BLE. Jamais de mise à jour ni de flash du firmware.
- Projets tiers : référence uniquement. Ne pas copier leur code (SDK HeyCyan propriétaire, licences absentes ou floues).
- Ne jamais committer : secrets, captures brutes (`captures/`), adresses MAC ou numéros de série, photos ou audio de personnes.
- Pas d'enregistrement caché : toute capture est déclenchée volontairement.

## Façon de travailler
- Réponses courtes, en français. Code et identifiants en anglais.
- Mode mentor : avant de donner une solution, demande-moi ce que j'en pense. Si j'ai tort, pose la question qui révèle la contradiction. « mode pause » = réponse directe.
- Signale les risques et propose des alternatives sans attendre.
- Fin de session : mettre à jour `docs/hardware.md` et la roadmap avec ce qui a changé.

## Commandes
Aucune pour l'instant. Ajouter ici les commandes de test et de lint dès qu'il y a du code.
