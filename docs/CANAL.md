# Zeta — LE CANAL DE MISE À JOUR ET LES MODULES À LA CARTE (v2.35.0)

Ce document dit TOUT ce qu'un repreneur doit savoir : où vivent les pièces,
comment l'application les lit, ce qui est vérifié, comment publier, comment
éprouver. Le code fait foi : `zcanal.js`, `zmodules.js`, `zupdate.js`.

## 1. LE DÉPÔT PUBLIC ET SES RELEASES

Le dépôt public **`alexisfrlopez-debug/zeta_browser`** (MIT) ne reçoit que des
**releases ÉPROUVÉES** (le verdict du banc : `scripts/banc-linux.sh` — harnais,
smokes, sondes, et l'AppImage construite et bootée). Les sources de chaque version
voyagent dans le zip de sa release (`zeta-browser-vX.Y.Z.zip`).

| Étiquette | Rôle | Contenu |
|---|---|---|
| `vX.Y.Z` | LA VERSION de bureau (Windows + Linux, même commit) | `Zeta-Setup-X.Y.Z.exe`, `Zeta-X.Y.Z-portable.exe`, `Zeta-X.Y.Z.AppImage`, `zeta-browser-vX.Y.Z.zip` (les sources), les `zeta-module-<id>-<plateforme>-X.Y.Z.zip` |
| `android-vX.Y.Z` | LA MOUTURE ANDROID (branche `android`) | l'APK, le zip des sources |
| `stable` | LE CANAL — marquée **pré-version** pour ne jamais devenir « latest » | `zeta-release.json` — le seul fichier que Zeta lit au démarrage |

**Pourquoi l'étiquette fixe `stable`** : GitHub nomme « latest » la release non
pré-version la plus récente. Une release Android plus récente détournerait un
canal qui lirait `releases/latest/download/latest.yml`. Le manifeste vivant sous
une étiquette FIXE (`releases/download/stable/zeta-release.json`), rien ne le
détourne jamais — et la page « latest » reste la dernière version de bureau.

## 2. LE MANIFESTE `zeta-release.json`

```json
{
  "canal": "stable",
  "version": "2.35.0",
  "date": "2026-12-30",
  "notes": "https://github.com/alexisfrlopez-debug/zeta_browser/releases/tag/v2.35.0",
  "plateformes": {
    "win32": {
      "installateur": { "url": "…/v2.35.0/Zeta-Setup-2.35.0.exe",  "taille": 118000000, "sha256": "<64 hex>" },
      "portable":    { "url": "…/v2.35.0/Zeta-2.35.0-portable.exe", "taille": 110000000, "sha256": "<64 hex>" }
    },
    "linux": {
      "appimage":    { "url": "…/v2.35.0/Zeta-2.35.0.AppImage",   "taille": 178074198, "sha256": "<64 hex>" }
    }
  },
  "modules": [
    { "id": "tor", "version": "2.35.0",
      "plateformes": { "win32": { "url": "…/zeta-module-tor-win32-2.35.0.zip",  "taille": 8676714, "sha256": "<64 hex>" },
                       "linux": { "url": "…/zeta-module-tor-linux-2.35.0.zip", "taille": 9241804, "sha256": "<64 hex>" } } }
  ]
}
```

**UNE SEULE EMPREINTE, sha256 hexadécimal** (64 caractères) pour toute pièce :
`sha256sum` sous Linux, `Get-FileHash` sous Windows. Les clés sont en français
comme le reste de la maison.

### Les gardes (`zcanal.valideManifeste` — pures, testées par `test-modules.js`)
- le manifeste vient **toujours** de `https://github.com/alexisfrlopez-debug/zeta_browser/releases/download/<canal>/zeta-release.json` ;
- `ZETA_CANAL` ne change que l'**étiquette** (un nom sain : lettres, chiffres, `.`, `_`, `-` ; toute valeur mal formée est IGNORÉE) ;
- une pièce dont l'adresse ne vit pas sous `…/zeta_browser/releases/download/` est **refusée** (paramètre, chemin qui remonte, domaine étranger : refusés) ;
- une pièce **sans sha256 bien formé ou sans taille** est refusée — jamais posée ;
- les notes ne vivent qu'au dépôt.

**Le banc, et rien que lui** : `ZETA_CANAL_BASE` n'accepte QUE
`http://127.0.0.1:<port>/` ou `http://localhost:<port>/` — tout autre valeur est
ignorée, et le dépôt GitHub fait foi en production. La boucle locale est la
seule à parler `http` (jamais un http public). `ZETA_SANS_EMBARQUE=1` cache aux
sources les pièces de `tor/`, `bin/`, `tex/`, `media/` : la sonde éprouve depuis
les sources le chemin « rien d'embarqué, tout par le canal » d'une application
empaquetée. Quiconque peut poser des variables d'environnement au lancement de
Zeta peut déjà faire pire (`NODE_OPTIONS`) : le banc ne creuse aucune faille.

## 3. LES MODULES À LA CARTE (`zmodules.js`)

**LA BASE** : le navigateur — tout le code (2,6 Mo), l'application entière.
**LES MODULES DU CANAL** : ce qui PÈSE et que tout le monde ne veut pas.

| id | nom | taille (paquet) | dossier | fichiers exigés |
|---|---|---|---|---|
| `tor` | Navigation Tor | 8,7 / 9,2 Mo | `tor` | Windows : `tor.exe`, `geoip`, `geoip6` · Linux : `linux/tor`, `linux/libcrypto.so.3`, `linux/libevent-2.1.so.7`, `linux/libssl.so.3`, `geoip`, `geoip6` |
| `ytdlp` | Téléchargement vidéo/audio | 23,5 / 41,0 Mo | `bin` | `yt-dlp.exe` · `yt-dlp-linux` |
| `tectonic` | LaTeX | 22,2 / 22,7 Mo | `tex` | `windows/tectonic.exe` · `linux/tectonic` |
| `mpv` | Lecteur multimédia | 49,6 / 53,3 Mo | `media` | `windows/mpv.zip` · `linux/mpv.zip` |

Ils vivent dans **`<données>/modules/<dossier>/…`** — LA MÊME DISPOSITION que les
`extraResources` d'avant. Chaque consommateur (`tor.js`, `mediafetch.js`,
`texEngine`, `mediaZipPath`) lit `zmodules.bases()` : le module installé d'abord,
les ressources de l'application (une vielle mouture) ensuite, les sources enfin.

**LES MOTEURS À LA DEMANDE** — Piper (synthèse), Whisper (dictée), llama.cpp
(IA locale), stable-diffusion.cpp (images) — ont leur installateur d'origine
depuis v2.5–v2.13 (empreinte épinglée, téléchargée à la source) : ils entrent AU
MÊME PANNEAU ; leur désinstallation retire LE MOTEUR (`<données>/TTS/piper`,
`STT/whisper`, `moteur-*`), jamais les modèles ni les voix.

### L'installation (que fait « Appliquer »)
1. le manifeste du canal est lu (`zcanal.manifeste`, en mémoire 5 min ; un échec, 1 min) ;
2. la pièce de la plateforme se télécharge par `dlhttp` (fichier `.part`, renommage atomique) ;
3. **l'empreinte sha256 se recoupe APRÈS le renommage** — une différence supprime la pièce et refuse ;
4. le ZIP se lit par `zarchive` (CRC) : toute entrée chiffrée, tout chemin qui remonte (zip-slip), plus de 4 000 entrées ou plus de 1 Gio décompressé sont REFUSÉS ;
5. la pose se fait EN DEUX TEMPS (`<dossier>.part-<pid>` puis renommage) : un lancement interrompu ne laisse jamais un module à moitié posé ;
6. `<dossier>/module.json` note `{ id, version, sha256, date, plateforme }` — la version installée, pour dire « mise à jour disponible » ;
7. le ZIP téléchargé part ; `<données>/modules/depots/` ne garde rien.

**Ce qui tourne s'arrête avant qu'un module parte** (crochets `zmodules.avantRetrait`) :
Tor (`torctl.stopAll`), mpv (`mediaDestroy` de chaque fenêtre, le cache du moteur
oublié), yt-dlp (`mediafetch.cancelAll`). Sous Windows, un exécutable en cours
ne part pas : l'échec se dit (« arrêtez ce qui l'utilise puis réessayez »).

**Interface** : Paramètres → **Installations (modules à la carte)** — une rangée
par module (case, nom, taille, état, progression), le bouton **Appliquer (n
changements)** — coché = installé ou à installer, décoché = à retirer ; ce qui est
livré avec une vielle mouture (`embarque`) se dit et ne se retire pas.

## 4. LA MISE À JOUR DE L'APPLICATION (`zupdate.js`)

Sans aucune dépendance. `mode()` : `nsis` (Windows installé), `portable`
(`PORTABLE_EXECUTABLE_DIR`), `appimage` (`APPIMAGE`), `paquet`, `sources`.

| étape | quoi |
|---|---|
| vérifier | le manifeste, la pièce de SA plateforme, `cmpVer(version, app.getVersion())` |
| télécharger | `<données>/mise-a-jour/<pièce>` par `dlhttp`, sha256 recoupé ; déjà là et vérifiée : rien ne retélécharge |
| **poser au quit** | `app.on('before-quit')` → `zupdate.auQuit()` : la pièce PRÊTE se pose — jamais sous les pieds |
| poser d'un clic | « Installer et redémarrer » : la pose, puis `app.quit()` |

**NSIS** : l'installeur court avec `--updated /S` (+ `--force-run` si on
relance) — les commutateurs du modèle NSIS d'electron-builder : il attend ~1,3 s
que Zeta quitte, installe en silence, et relance si on le lui demande.
**Portable** : l'exécutable qui court se renomme `Zeta.exe.old`, la copie neuve
prend son nom (l'ancien part au lancement suivant).
**AppImage** : la pièce neuve se copie à côté, `chmod 755`, l'image qui court se
délie, la neuve prend son nom (l'image montée reste montée jusqu'à la sortie).
**Sources, paquet, image en lecture seule** : la pièce est TÉLÉCHARGÉE et PRÊTE,
jamais posée — « Ouvrir le dossier » la donne.

**Réglages** (Paramètres → Mise à jour de Zeta) : vérifier automatiquement au
démarrage (8 s après la fenêtre) ; télécharger automatiquement — la pose se fait
toujours en quittant. Au banc (`ZETA_SMOKE`), la vérification ne part JAMAIS
seule : la sonde pilote le canal.

## 5. PUBLIER UNE VERSION (le mainteneur)

```bash
# au dépôt, branche windows/linux, commit étiqueté
npm run bench            # le harnais (rapide)
bash scripts/banc-linux.sh image   # LE VERDICT DE LIVRAISON (sondes + AppImage + boot)
node scripts/build-modules.js        # dist/modules/*.zip + modules-X.Y.Z.json (11 s)
npx electron-builder --linux AppImage; npx electron-builder --win nsis portable   # (patch-electron-builder.js sous Linux sans wine)
git archive --format=zip -o dist/zeta-browser-vX.Y.Z.zip HEAD
python3 scripts/publish-release.py X.Y.Z notes.md \
   --linux-appimage dist/Zeta-X.Y.Z.AppImage --win-setup dist/Zeta-Setup-X.Y.Z.exe \
   --win-portable dist/Zeta-X.Y.Z-portable.exe --sources dist/zeta-browser-vX.Y.Z.zip \
   --android … --android-version A.B.C   # (facultatif, la branche android)
```

**LA VERSION DES PAQUETS DES MODULES** : un paquet ne change de version QUE quand
son contenu change (v2.35.1, la leçon du premier correctif). Une version de correctif qui
ne touche à aucun module GARDE leurs paquets : `publish-release.py … --modules-depuis vX.Y.Z`
(la release qui porte les paquets en vigueur) — RIEN ne remonte, le manifeste pointe vers
les pièces déjà publiées là-bas, et le script VÉRIFIE chacune (présente, de même taille,
même digest). Le fragment `modules-X.Y.Z.json` se lit au manifeste PUBLIÉ (ses adresses,
tailles, sha256). Autrement le panneau dirait « mise à jour disponible » sur chaque module
pour un contenu identique, et 126 Mo redescendraient pour rien. Quand un module CHANGE :
`build-modules.js` à la version de l'application, paquets montés à la release comme les
autres. Le banc, lui, bâtit toujours ses paquets à la version de l'application
(`sonde-canal.sh`), et la sonde lit cette version à `package.json` — jamais en dur.

Le script : crée la release `vX.Y.Z` (ou met à jour ses notes), monte les
pièces (une pièce de même nom et de même taille n'est pas remontée), puis POSE
LE MANIFESTE dans `stable`. Les notes reçoivent en bas le tableau des pièces
(taille, sha256, md5) et des modules. `--dry-run` écrit le manifeste et ne
touche à rien. Le jeton git se lit à `~/.config/zeta/token_git.txt` et ne
s'affiche jamais. Seules des versions ÉPROUVÉES (le banc : harnais, smokes,
sondes, AppImage construite et bootée) se publient.

## 6. ÉPROUVER

- `test-modules.js` : le bloc v2.35 (les gardes pures du canal, le catalogue,
  l'état des modules, les branchements du main, du preload et de l'interface) ;
- `bash scripts/banc-linux.sh` :
  - **7b** `ZETA_SMOKE=boot` : le diagnostic de démarrage sur un profil de 60
    sessions — la fenêtre doit naître vite et le registre dire « 60 sessions,
    0 au travail » (le démarrage ne suit plus la taille du registre) ;
  - **sonde `probe-modules-update.js`** (par `scripts/sonde-canal.sh`) : le canal
    factice (`fake-canal.js` : 127.0.0.1:9777, manifeste v9.9.9, les VRAIS
    paquets) — 32 étapes : les 4 modules s'installent, les fichiers sont là
    (bits d'exécution, marque sha256), Tor part du module, mpv est disponible,
    les consommateurs résolvent `<données>/modules/`, Tor se retire, la pièce
    9.9.9 se télécharge et se vérifie, rien ne se pose depuis les sources, le
    diagnostic de démarrage se copie ;
- **la VRAIE pose au quit sur l'AppImage** : `ZETA_SMOKE=pose` avec
  `fake-canal.js --piece-exec` (la « nouvelle version » est un script-marqueur) :
  l'image empaquetée vérifie, télécharge, et en quittant SE REMPLACE — le marqueur
  dit `POSE_OK`. `scripts/epreuve-pose-appimage.sh` fait le geste entier.
- **Ce que le banc ne peut pas éprouver** : les poses NSIS et portable (aucune
  machine Windows à l'atelier) — le modèle NSIS d'electron_builder est lu à sa
  source (`allowOnlyOneInstallerInstance.nsh`, `installSection.nsh`), le
  diagnostic de mise à jour se lit au `Paramètres → Mise à jour`.

## 7. LE DÉMARRAGE DEPUIS LA v2.35 (en passant)

La lenteur rapportée (« Depuis la refonte avec la dernière version d'Electron,
zeta est très long à se lancer ») a été mesurée au banc : **200 sessions
matérialisées valaient 0,5 à 1,3 s de blocage du processus principal sous Linux
(davantage sous Windows avec un antivirus)** — `extLivePaths` passait sur TOUTES
les sessions du registre à chaque premier regard sur les extensions, et le
démarrage servait chaque session (partition, proxy, extensions, Tor) même sans
onglet. Depuis : **le registre des partitions vivantes** (`sesDe`/`sesOf`,
`livePartitions`) et **les sessions paresseuses** (`sessionsAuTravail` : seules
celles qui ont une VUE se servent au démarrage ; une session se sert à sa
première vue — `extEnsureSession`, Tor à la demande). 200 sessions / 200 onglets
se restauraient en 646 ms avant, **182 ms après** — comme une seule session.

**Le diagnostic de démarrage** (`bootMark`, `diag:boot`, Paramètres → À propos →
« Copier le diagnostic de démarrage ») horodate chaque étape depuis la naissance
du processus : modules, registres, sessions au travail, fenêtre, interface,
onglets restaurés, apaisement — sur la machine Windows du maître, la ligne la
plus longue dit où le temps part.
