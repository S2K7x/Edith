---
paths:
  - "tools/**"
  - "ios/**"
---
# Règles BLE
- Toute fonction qui écrit sur les lunettes est séparée de la lecture et demande une confirmation.
- N'envoyer que des commandes documentées dans `docs/hardware.md`. Pas de fuzzing d'identifiants, rien qui touche à l'OTA.
- Journaliser chaque trame envoyée et reçue (hex) dans `captures/` (ignoré par git).
- Masquer les adresses MAC avant tout copier-coller dans un fichier suivi.
