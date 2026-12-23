# Matériel : lunettes M02S

## Ma paire (à remplir avant tout)
| Champ | Valeur |
|---|---|
| Nom Bluetooth (sans l'adresse MAC) | |
| Version firmware Bluetooth | |
| Version matérielle | |
| Version firmware Wi-Fi | |
| Application utilisée pour lire ces valeurs | |

## Vérifié sur ma paire
Rien pour l'instant : les lunettes n'ont pas encore été allumées.

## Vu ailleurs (à confirmer)
- Famille HeyCyan, deux puces (Allwinner V821 pour la caméra, Jieli ou Bluetrum selon les fiches).
- [nisaetus](https://github.com/pepebot-space/nisaetus), testé sur `M02S_D1BA` : service `de5bf728-...`, write `de5bf72a`, notify `de5bf729`, paquets avec CRC16/MODBUS, micro Opus (cmd `0x59`), miniature JPEG (cmd `0xFD`), photo, batterie.
- [Rapport live preview](https://gist.github.com/vortex1024/2a9e0bada7692900a3bb4285362d8a2a), firmware `A02S_1.00.17_251030`, Android en Wi-Fi Direct : RTSP H.264 1600x1200 30 i/s, chauffe notable. Mode hotspot non testé.
- [CyanBridge](https://github.com/FerSaiyan/Alternative-HeyCyan-App-and-SDK) : médias via Wi-Fi et HTTP local.
- [SDK HeyCyan](https://github.com/ebowwa/HeyCyanSmartGlassesSDK) : propriétaire.

## Hors sujet ou non lu
- `ai-smart-glasses-e09-reverse` : autre modèle (Eyevue E09), protocole différent.
- `moyoung-re-toolkit` : pas encore lu.

## Inconnues
- [ ] Photo et micro en BLE sur mon firmware
- [ ] Haut-parleurs et micro en audio Bluetooth sur iOS
- [ ] Audio écran verrouillé
- [ ] Hotspot et vidéo sur iOS
- [ ] Boutons / gestes utilisables comme déclencheur
