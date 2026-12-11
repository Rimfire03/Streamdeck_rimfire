# Plugin Stream Deck – Team Rimfire

Quatre actions (Node 24 intégré à Stream Deck, aucune dépendance) :

- **Stream Launcher** : lance `StreamLauncher.exe --profile|--start|--stop "<profil>"` (bascule, lancer ou fermer).
- **Roue à tourner** : POST sur l’adresse de lancement `/api/overlay/wheel/<jeton>/spin` (copiée depuis l’onglet Roue du panneau) ; le résultat tiré s’affiche sur la touche.
- **Dernier événement** (Stream Deck +, écran tactile) : affiche le dernier follow, sub, raid, bits… en interrogeant `/api/overlay/alerts/<jeton>` toutes les 2 s ; molette = 10 derniers événements, appui = retour au dernier.
- **Panneau streamer** : active/désactive/bascule des modules du panneau Team Rimfire via `/api/remote/<jeton>/modules` ; la touche reflète l'état (vert = actif).

## Installation (dev)

Copier ou lier `fr.tomline.rimfire.sdPlugin` dans `%APPDATA%\Elgato\StreamDeck\Plugins\`, puis redémarrer Stream Deck.

## Réglages

Jeton : panneau streamer du site, section « Télécommande Stream Launcher » (généré côté site). Collé une fois dans le champ commun de l'action ; stocké dans les réglages globaux Stream Deck.
