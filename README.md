# Zeta — navigateur multi-sessions léger

**Une identité par onglet.** Zeta est un navigateur de bureau (Electron) où chaque
onglet peut vivre dans sa propre session : cookies, stockage et cache isolés les
uns des autres — un compte par onglet, sans fenêtre privée ni déconnexion.
Optimisé pour z.ai et Google Drive.

> Les binaires sont **non signés** : Windows montre « Windows a protégé votre
> ordinateur » (SmartScreen) au premier lancement — « Plus d'infos → Exécuter
> quand même ». Chaque pièce porte son sha256, recoupé par Zeta à chaque mise à
> jour et listé dans les notes de la release.

## Télécharger

Dernière version : [releases/latest](https://github.com/alexisfrlopez-debug/zeta_browser/releases/latest)

| Plateforme | Pièce | Remarques |
|---|---|---|
| Windows x64 | `Zeta-Setup-X.Y.Z.exe` | installeur (choix du dossier, raccourci) |
| Windows x64 | `Zeta-X.Y.Z-portable.exe` | autonome, aucune installation |
| Linux x64 | `Zeta-X.Y.Z.AppImage` | `chmod +x Zeta-X.Y.Z.AppImage && ./Zeta-X.Y.Z.AppImage` (sans FUSE : `--appimage-extract-and-run`) |
| Android | `Zeta-IA-…apk` (release `android-v…`) | Zeta IA — l'application Android de Zeta |
| Sources | `zeta-browser-vX.Y.Z.zip` | l'arbre git de la version (MIT) |

## Modules à la carte

Zeta est d'abord **un navigateur**. Ce qui pèse — Tor (9 Mo), yt-dlp (24–41 Mo),
Tectonic/LaTeX (22 Mo), mpv (50 Mo) — **ne vivent plus dans l'installeur** :
Paramètres → **Installations (modules à la carte)** : cochez les modules voulus,
validez — ils arrivent par le canal de mise à jour, vérifiés par leur sha256, et
se désinstallent à la carte. Les moteurs à la demande (Piper, Whisper, llama.cpp,
stable-diffusion.cpp) se prennent au même endroit.

| Module | Apporte |
|---|---|
| Navigation Tor | les sessions en mode Tor routent leur trafic dans le réseau Tor, sans installation système |
| Téléchargement vidéo/audio (yt-dlp) | sauvegarder un flux ou une vidéo ; les listes et flux distants dans le lecteur |
| LaTeX (Tectonic) | compiler un `.tex` en PDF depuis l'éditeur intégré |
| Lecteur multimédia (mpv) | lire audio et vidéo : bibliothèque, listes, égaliseur, visualiseurs, paroles |

## Mise à jour

Zeta vérifie **seule** le canal `stable` de ce dépôt au démarrage (Paramètres →
**Mise à jour de Zeta**) ; le téléchargement automatique suit si vous le laissez
coché ; la pose se fait **en quittant Zeta**, jamais sous vos pieds. Le manifeste
`zeta-release.json` de la release [`stable`](https://github.com/alexisfrlopez-debug/zeta_browser/releases/tag/stable)
dit la version au canal, ses pièces par plateforme (adresse, taille, sha256) et
ses modules — le protocole est décrit dans [CANAL.md](docs/CANAL.md).

## Fonctions

- sessions isolées par onglet (persistantes, ou privées en mémoire), renommables, dupliquables ;
- mise en veille des onglets en arrière-plan, bloqueur de publicités à trois niveaux et règles perso, en-têtes DNT / GPC par session ;
- proxys : Tor embarqué, liste de proxys libres auto-actualisée avec test de latence, proxy personnalisé ;
- multi-fenêtrage complet (détacher un onglet ouvre un navigateur complet ; glisser un onglet sur une fenêtre Zeta l'y attache) ; fusion de fenêtres, multi-écrans ;
- favoris en dossiers, historique par session, import depuis Chrome / Edge / Brave / Vivaldi / Opera / Firefox (cookies et favoris) ;
- coffre de mots de passe par session (AES-256-GCM, mot de passe maître, auto-verrouillage), export / import CSV ;
- explorateur de fichiers (corbeille vraie, archives ZIP/TAR/TAR.GZ natifs, aperçu de tout fichier à rendu visuel) ;
- onglets d'application (Windows) : une application externe (cmd, PowerShell, Anaconda…) dans un onglet ;
- IA locale : llama.cpp (serveur local, catalogue de modèles texte/vision/code), l'agent de code OpenCode (édite, commande, itère dans un dossier de travail — en parlant au modèle local), stable-diffusion.cpp (images), le chat unifié ;
- synthèse vocale (Piper hors-ligne), dictée (Windows natif ou Whisper), lecteur multimédia à la Winamp, LaTeX (Tectonic), terminal, visionneuse PDF / images, extensions Chrome par session ;
- sonde matérielle, audit des pilotes, outils système, batterie de tests de performances (rapports comparables) ;
- export / import de la configuration en un fichier `.zeta` chiffré.

Le détail de chaque version vit dans les notes des releases.

## Données et vie privée

Tout vit dans `%APPDATA%\Zeta` (Windows) ou `~/.config/Zeta` (Linux) : sessions
(`Partitions/`), favoris, réglages, modules installés (`modules/`), moteurs et
modèles téléchargés (`TTS/`, `STT/`, `LLAMA/`, `SD/`). Aucun compte, aucun serveur
à nous : Zeta ne parle au réseau que pour les pages demandées, les proxys libres
(listes publiques), les canaux de téléchargement (GitHub, Hugging Face, les
sources des moteurs) et — si vous le demandez — l'envoi de journaux vers votre
propre Google Drive.

## Licence

MIT — voir [LICENSE](LICENSE). Les sources de chaque version sont dans le zip de
sa release ; les modules embarqués (Tor, yt-dlp, Tectonic, mpv, llama.cpp,
whisper.cpp, Piper, stable-diffusion.cpp) appartiennent à leurs projets respectifs
et gardent leurs licences.
