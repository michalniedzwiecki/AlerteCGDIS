## [⬇️ Télécharger AlerteSMS-1.10.apk](https://michalniedzwiecki.github.io/AlerteCGDIS/AlerteSMS-1.10.apk)

**Versions précédentes** (en cas de problème bloquant avec la nouvelle version) :

- [AlerteSMS-1.9.apk](https://michalniedzwiecki.github.io/AlerteCGDIS/AlerteSMS-1.9.apk) — 01/12/2026
- [AlerteSMS-1.8.apk](https://michalniedzwiecki.github.io/AlerteCGDIS/AlerteSMS-1.8.apk) — 07/11/2026

> Android refuse d'installer une version plus ancienne par-dessus une plus récente : désinstaller d'abord l'application (les paramètres et l'historique des alertes sont alors perdus), puis installer l'APK choisi.

---

## Nouveautés

- **Correction de la mise à jour** : dans la fenêtre « Version X.Y disponible », le bouton **Télécharger** ne faisait rien (il fermait seulement la fenêtre). Il ouvre maintenant la page de téléchargement dans le navigateur : appuyer sur « Télécharger AlerteSMS-X.Y.apk », ouvrir le fichier téléchargé et confirmer l'installation.

## Installation

Télécharger `AlerteSMS-1.10.apk` sur le téléphone, l'ouvrir et confirmer l'installation.

**Depuis la 1.8 ou la 1.9** : le bouton Télécharger de ces versions ne fonctionne pas. Passer une seule fois par ⚙️ Paramètres › Mises à jour › **Page de téléchargement**, puis télécharger `AlerteSMS-1.10.apk` depuis la page. Les mises à jour suivantes se feront depuis la fenêtre de mise à jour.

**Si la 1.10 téléchargée le 1er ou le 2 décembre a été signalée par Play Protect (« Harmful app »)** : cette première version téléchargeait elle-même l'APK, ce que Play Protect considère comme dangereux. Elle a été remplacée : installer ce nouvel APK par-dessus.

La mise à jour s'installe par-dessus la version existante : paramètres, historique et modèles de traduction sont conservés.

APK pour téléphones ARM uniquement (tous les téléphones Android récents), pas pour les émulateurs x86.

---

## Historique des versions

### Alertes CGDIS 1.9 — 01/12/2026

- **Coordonnées GPS** : quand le SMS contient des coordonnées (ex. `32U 0309837 5497567`), elles sont affichées sous l'adresse (`GPS 49.600733, 6.368161`). Un appui lance la navigation vers ce point exact.
- **Aperçu carte** : l'icône carte à côté des coordonnées ouvre une petite carte (OpenStreetMap) avec un pin rouge sur le lieu de l'intervention et un zoom +/−. Nécessite le réseau.
- **NAVIGUER** : utilise les coordonnées GPS en priorité, sinon l'adresse. Corrige le cas « 1, Rue de Neudorf Lenningen », que Google Maps envoyait à Luxembourg-Ville.
- **Adresse** : un appui ouvre une recherche Google Maps au lieu de la navigation directe ; si l'adresse est ambiguë, Maps peut proposer plusieurs résultats. Vérifier la localité avant de lancer l'itinéraire.
- **Localité seule** reconnue comme lieu (ex. `B2 /  Canach / …`).
- **Traduction** : les coordonnées et les codes (ex. `TG-OB1`, `RE-010`) ne sont plus jamais modifiés ; les retours à la ligne sont conservés. La traduction reste purement informative : adresse, codes et coordonnées sont toujours lus dans le SMS original.
- **Simuler une alerte** : chaque appui envoie un exemple différent (adresse seule, adresse + GPS, GPS seul, Rue de Neudorf, feu avec localité seule).

### Alertes CGDIS 1.8 — 07/11/2026

- **Correction : l'application n'est plus bloquée par Google Play Protect** (« Harmful app blocked », apparu avec la 1.7). L'application n'installe plus elle-même les mises à jour.
- La recherche de mise à jour reste automatique : à l'ouverture, un bandeau vert « Version X.Y disponible » s'affiche quand une nouvelle version existe. **Télécharger** ouvre le téléchargement dans le navigateur ; ouvrir ensuite le fichier téléchargé et confirmer l'installation.
- Paramètres › Mises à jour : rechercher une nouvelle version à la demande ou ouvrir la page de téléchargement.

### Alertes CGDIS 1.6 — 07/11/2026

- **Historique : bouton « Tout effacer » en icône poubelle.** Le menu « ⋮ » de l'en-tête est remplacé par une icône poubelle, à côté des paramètres, qui ouvre directement la confirmation « Tout effacer ? ». Elle n'apparaît que s'il y a des alertes.

### Alertes CGDIS 1.5 — 04/11/2026

- **Correction importante : l'alerte sonne de nouveau.** Depuis l'ouverture automatique de l'écran Alerte, la sonnerie pouvait être coupée immédiatement. L'écran Alerte fait désormais sonner l'alarme lui-même, au volume **Alarmes** du téléphone, avec vibration.
- **Niveaux de sonnerie** (Paramètres › Sonnerie) :
  - **Continue** (par défaut) : l'alarme sonne en boucle jusqu'à un appui sur l'écran, le bouton « ARRÊTER L'ALARME », une touche de volume, le bouton marche/arrêt ou au bout de 3 minutes ;
  - **Sonnerie unique** : la sonnerie retentit une seule fois ;
  - **Discret** : vibration seule, sans aucun son.
- **Son de l'alerte** (Paramètres › Sonnerie) : choix de la sonnerie parmi les sons du téléphone ; par défaut, la sonnerie d'alarme du téléphone.
- Rouvrir une alerte depuis l'historique ne fait plus sonner.

### Alertes CGDIS 1.4 — 04/11/2026

- **Alerte en plein écran même téléphone déverrouillé.** Jusqu'ici, pendant l'utilisation du téléphone, Android n'affichait qu'une bannière ; l'écran Alerte s'ouvre désormais directement, comme sur l'écran verrouillé.
- Nécessite une nouvelle autorisation : **« Afficher par-dessus d'autres applis »** (ligne « Plein écran téléphone déverrouillé » dans Paramètres › Fiabilité › Vérifier les permissions). Android ouvre la liste des applications : choisir **Alerte SMS** et activer l'option. Sans elle, la bannière reste affichée comme avant.
- Xiaomi / MIUI : activer aussi « Afficher les fenêtres pop-up en arrière-plan » pour Alerte SMS.

### Alertes CGDIS 1.3 — 04/11/2026

- **Nouvelle interface** : thème sombre et clair (selon le réglage du téléphone), textes plus lisibles, polices intégrées.
- **Codes d'intervention** : chaque alerte affiche une pastille par code (B, VU, A, S, FR, HELI). Si un code feu ou accident (B, VU) est présent, l'alerte entière passe en **rouge** ; sinon elle est **blanche** (secours à la personne). Les autres codes (ex. RENF) sont ignorés.
- **Écran Alerte** : adresse en grand (appui = navigation), étage / appartement, n° d'intervention, nature de l'intervention, message original, traduction et bouton **NAVIGUER**.
- **Historique** : alertes groupées (Aujourd'hui / Cette semaine / Plus anciennes) avec l'icône du code le plus important (HELI › VU › B › S › A › FR), l'adresse et la nature.
- **Contact surveillé** : un appui sur le bandeau « Surveillance active » permet de changer de contact directement (choisir, saisir manuellement ou retirer).
- **Légende des codes** : Paramètres › Aide › Légende des codes.

### Alertes CGDIS 1.2 — 01/11/2026

- **APK plus léger : 31 Mo au lieu de 78 Mo.** Code optimisé (R8) et bibliothèques limitées aux processeurs des téléphones (ARM).
- Aucun changement fonctionnel par rapport à la 1.1.

### Alertes CGDIS 1.1 — 01/11/2026

- **Alerte confidentielle** (Paramètres › Confidentialité) : téléphone verrouillé, le contenu du SMS n'apparaît ni dans la notification ni sur l'écran Alerte ; le bouton « Ouvrir l'alerte » demande le déverrouillage puis affiche tous les détails.
- **NAVIGUER sur écran verrouillé** : le déverrouillage est demandé avant l'ouverture de Google Maps, sans perdre l'adresse.
- **À propos** (Paramètres) : version et copyright.
