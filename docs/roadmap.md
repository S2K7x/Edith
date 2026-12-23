# Roadmap

Une phase ne commence que si la précédente est validée.

## 0. Premier contact (sans code)
- [ ] Charger et allumer les lunettes
- [ ] Les connecter à l'iPhone (CyanBridge ou HeyCyan), sans mise à jour du firmware
- [ ] Tester photo, son, micro, écran verrouillé, 4G
- [ ] Remplir `docs/hardware.md`

## 1. Sonde BLE (Mac, Python + bleak)
- [ ] Scanner et lister services et caractéristiques GATT, en lecture seule
- [ ] Comparer avec les UUID de nisaetus
**Validation :** on sait si le protocole connu s'applique.

## 2. Audio iOS
- [ ] Mini-app : enregistrer et jouer via les lunettes, écran verrouillé

## 3. Photo
- [ ] Déclencher et recevoir une photo, depuis le Mac puis depuis Swift

## 4. Boucle complète
- [ ] Question vocale + photo -> backend -> réponse audio, latence mesurée

## 5. Ensuite
Mémoire, interface web, n8n, vidéo.

Raccourci possible : une v0 sans BLE (lunettes en simple casque, bouton sur l'iPhone) pour valider l'assistant.
