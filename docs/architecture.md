# Architecture proposée (non validée)

```
Lunettes M02S
  |  BLE (commandes, miniatures, micro Opus)
  |  Audio Bluetooth classique (haut-parleurs, micro) - à vérifier
  |  Wi-Fi (médias pleine résolution, vidéo) - à vérifier sur iOS
App iOS native (Swift)  <- cœur du système
  |  HTTPS / WebSocket via Tailscale
EDITH Core (FastAPI, Postgres, Docker sur le Pi)
  |  API IA cloud (STT, LLM vision, TTS)
Interface web -> parle uniquement au backend
```

## Choix
- L'app native porte le BLE, l'audio et le réseau. La web app ne communique jamais directement avec elle.
- Pas de Redis tant qu'aucun besoin n'est démontré.
- Le Pi orchestre ; l'inférence lourde reste dans le cloud au début.

## Contraintes iOS
- Pas de Web Bluetooth dans Safari.
- Temps d'exécution en arrière-plan limité : tester l'audio écran verrouillé très tôt.
- Pas de Wi-Fi Direct ; seul le hotspot des lunettes est envisageable.
- L'API de connexion à un hotspot demande un compte développeur payant ; un compte gratuit expire tous les 7 jours.
