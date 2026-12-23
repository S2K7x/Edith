# 0001 - L'app iOS native est le cœur, la web app est secondaire

Statut : proposée (à confirmer après la phase 2)

**Contexte.** L'idée initiale était une PWA comme interface principale avec un petit pont natif.

**Décision.** L'app Swift gère BLE, audio et réseau et parle directement au backend. La web app (historique, réglages) ne parle qu'au backend.

**Pourquoi.** Safari iOS n'a pas Web Bluetooth, et une liaison locale PWA / app en arrière-plan n'est pas fiable.

**Conséquence.** Plus de Swift que prévu, moins de colle.
