# myrepo-pkgs

Sources des paquets du dépôt **[packarch]** (binaires dans
[myrepo](https://github.com/packarch/myrepo), servis par
`https://packarch.github.io/myrepo/$arch`).

## Paquets

Chaque paquet de thèmes contient **tout** ce qu'il faut : rien d'autre à
installer.

| Paquet | Contenu |
|---|---|
| `packarch-backgrounds` | les fonds d'écran des 10 thèmes de `packarch-skin` (Openbox et XFCE) et de l'écran de connexion (`wallpaper-alt.png`, aussi celui du thème `default`), dans `/usr/share/backgrounds` ; `packarch-backgrounds-openbox` fusionné en 2.0-6, les autres fonds supprimés |
| `packarch-icons` | les thèmes d'icônes des thèmes de `packarch-skin` et de l'écran de connexion : **Packarch** (dossiers bleus ; la couleur des dossiers de chaque thème est appliquée par `packarch-folder-color`), Hack, Luv-Folders(-Dark), `Qogir-Pink-Dark` (dossiers roses), et ceux dont ils héritent : Packarch-Base, Packarch-Base-Dark, Papirus-Apps. BeautyLine vient de `aur/beautyline`, Qogir de `qogir-icon-theme`, Papirus de `papirus-icon-theme` (dépendances). `packarch-icons-openbox` fusionné en 2.0-9, Vimix-Black(-Dark) supprimés |
| `packarch-themes` | les thèmes GTK (avec xfwm4) et Openbox des thèmes de `packarch-skin`, un de chaque par thème (`Packarch-<Thème>` et `OB-Packarch-<Thème>`) ; `packarch-themes-openbox` fusionné en 2.0-7, les anciens thèmes GTK du bureau XFCE supprimés |
| `packarch-cursors` | les curseurs : Bibata, Fluentt, Future, Lyra, Pear, Qogirr, Sweet, Vimix |
| `packarch-fonts` | toutes les polices (`/usr/share/fonts/packarch`), dont la police d'icônes `packarch` |
| `packarch-geany-config` | les schémas de couleurs Geany des thèmes (`/usr/share/geany/colorschemes` : manhattan, dracula, hack, spark…), pour les trois bureaux, dont il est une dépendance ; ceux que Geany fournit déjà ne sont pas repris |
| `packarch-openbox-settings` | (anciennement `packarch-openbox`, renommé en 7.0-72 comme `packarch-xfce-settings`) bureau Openbox : polybar, menus rofi, dunst, picom, terminal Ghostty, 10 thèmes (`~/.config/openbox/themes/*/theme.toml`), menus et scripts (`/usr/share/packarch/openbox`), icônes de dunst, `packarch-tcma` (actions de Thunar) et `packarch-reload-theme`, en français. La configuration va dans `/etc/skel` |
| `packarch-sddm-theme` | thème de l'écran de connexion SDDM (Qt 6) : labyrinthe du thème Packarch, salle avec « Packarch Linux » et la connexion, fantômes dans les couloirs ; sources dans `Packarch/branding/` (SDDM seulement s'il est le gestionnaire de connexion) |
| `packarch-desktop-settings` | bureau Packarch (anciennement `packarch-rwdesktop-settings`) : compositeur `packarch` (`apps/packarch-desktop`, Wayland, fenêtres flottantes à la manière d'Openbox : thèmes de fenêtres `OB-Packarch-*`, `rc.xml` et `menu.xml` au format d'Openbox, fenêtres et menus arrondis et ombrés) avec les outils Wayland de l'ancien bureau labwc (d'après la configuration GPL3 d'Archcraft, `archcraft-sway-free`) : waybar, menus rofi, mako, hyprlock, swaybg, swayidle, grim/slurp, hyprpicker, nwg-look, wdisplays, Ghostty, en français ; les 10 thèmes de `packarch-openbox-settings` copiés à la construction dans `/etc/skel/.config/packarch/themes` et appliqués par `packarch-skin` ; session `packarch-run` (hook), session par défaut de LightDM. Remplace `packarch-labwc-settings` et `labwc-packarch` (labwc retiré de Packarch le 2026-11-18) |
| `packarch-system-settings` | réglages système communs aux bureaux XFCE et Openbox : greeter LightDM sombre (`lightdm-gtk-greeter.conf.d`), pavé numérique sur l'écran de connexion, pas d'extinction de l'écran par X, hooks pacman (Geany en nouvelle instance, entrées inutiles cachées des menus : `packarch-hide-desktop-entries`), `packarch-update` installé (remplace `cachy-update` depuis 1.0-27), son applet démarrée à chaque session et sa vérification des mises à jour (`packarch-update.timer`, toutes les 10 minutes par défaut) activée pour tous les utilisateurs, Packarch dans `/etc/os-release` et `/etc/lsb-release`, identifiants compris (`ID=packarch`, `ID_LIKE="cachyos arch"`, hook `zz-packarch-branding`, après ceux de `cachyos-hooks`, qui renomme aussi l'entrée `/+CachyOS` de `limine.conf`), icône `packarch` du thème GRUB `cachyos`, cache d'écriture des partages réseau et FUSE (NFS, CIFS, sshfs…) limité à 64 Mio (règle udev `60-packarch-network-cache` : Thunar ne gèle plus pendant une copie vers NFS) |
| `packarch-xfce-settings` | réglages XFCE de l'ISO (`cachyos-xfce-settings` 1.0.9 avec nos modifications : thème `default` de `packarch-skin` au départ, Firefox, Geany, LilouCalc, Thunar, pas de veille ni de verrouillage, pavé numérique) et thèmes de `packarch-skin` sur XFCE (1.0.9-7 : les 10 thèmes d'Openbox, `theme.toml` copiés de `packarch-openbox-settings` à la construction dans `/etc/skel/.config/xfce4/themes`, un lanceur par thème dans le tableau de bord avec une miniature de son fond d'écran, et « Couleur des dossiers » ; entrées de menu « Thèmes Packarch » (`packarch-skin chooser`) et « Restaurer le bouton des thèmes » (`packarch-skin panel`) ; `theme-switcher.sh` ne fait plus que traduire les anciennes couleurs) ; remplace `cachyos-xfce-settings`, en conflit avec `packarch-openbox-settings` (fichiers communs de `/etc/skel`) |
| `packarch-zsh-config` | configuration zsh de CachyOS (`cachyos-zsh-config`) sans la dépendance inutile à vim, avec notre configuration powerlevel10k par défaut (utilisée sans `~/.p10k.zsh`) et l’alias `cleanup` corrigé ; fournit `cachyos-zsh-config` |
| `packarch-mirrorlist` | `/etc/pacman.d/packarch-mirrorlist` |
| `apps/*` | nos applications, compilées depuis le dernier tag de leur dépôt GitHub : `bombicat`, `deadpool`, `liloucalc`, `nounours-player`, `packarch-folder-color` (couleur des dossiers des thèmes d'icônes, utilisé par `packarch-skin`), `packarch-hello` (écran d'accueil), `packarch-pi` (Packarch Installer), `packarch-depannage` (dépannage à distance par Tailscale SSH, temporaire, autorisé par l'utilisateur ; depuis 0.4.0 en C++/Qt 6, et le même PKGBUILD construit aussi `packarch-admin`, le programme de la personne qui dépanne : ordinateurs à dépanner, terminaux intégrés, tchat, icône de la zone de notification ; il n'est pas installé par l'ISO), `packarch-skin` (ci-dessous), `packarch-rmatrix` (`apps/rmatrix`, effet « Matrix » en console), `cheatmagic` (éditeur de mémoire pour les jeux et générateur de trainers autonomes, C++/Qt 6, inspiré de Cheat Engine, en français et en anglais ; construit avec `mingw-w64-gcc` pour fournir aussi le stub des trainers Windows ; il n'est pas installé par l'ISO), `jellypass` (gestionnaire de mots de passe chiffré, Qt 6 / Botan, qui crée et gère les comptes d’N serveur Jellyfin et Jellyseerr), `packarch-update` (notificateur et applicateur de mises à jour avec applet de la zone de notification, fork de Cachy-Update / Arch-Update qui remplace `cachy-update` ; fréquence des vérifications réglable, 10 minutes par défaut ; yay avant paru ; pas d'actualités d'Arch Linux avant la mise à jour, option `ShowNews` ; orphelins, paquets Flatpak inutilisés et cache supprimés sans confirmation, option `AskCleanup`), `packarch-spider` (jeux de patience : Spider, FreeCell, Klondike, Golf…, portage en Rust de jeux de KPatience de KDE), `packarch-paf-le-bengal` (deux jeux d'arcade en Rust : Paf le Bengal : Baseball et Paf le Bengal : Altitude), `packarch-acaboulette` (jeu d'arcade en Rust : un gros matou roux écrabouille les pigeons de Bordeaux), `dollydbg` (débogueur et éditeur de mémoire x86/x64 pour Linux et les jeux Windows sous Wine, C++/Qt 6, assistant et scripts Lua, générateur de trainers ; construit avec `mingw-w64-gcc` pour le stub des trainers Windows ; il n'est pas installé par l'ISO), `insv360` (dépôt `insta360` : assemble les vidéos `.insv` de l'Insta360 X5 en vidéo 360° avec le son d'origine, C++/Qt 6, OpenGL 4.5 ; il n'est pas installé par l'ISO), `imagine` (éditeur d'images à calques organisé comme Photoshop, C++ 20 / Qt 6, PDFium en bibliothèque toute faite ; il n'est pas installé par l'ISO) |
| [`apps/calypso`](https://github.com/Antidote1911/calypso) | Gestionnaire de fichiers à deux volets pour Linux. Aperçu des fichiers, renommage en série, recherche de doublons et synchronisation de dossiers. |
| [`apps/dreamlight-remap`](https://github.com/Antidote1911/dreamlight_remap) | Personnalisation des touches et des boutons de souris dans Disney Dreamlight Valley sur Steam. L’interface s’ouvre en anglais par défaut et peut passer en français avec F3. |
| [`apps/freebot`](https://github.com/Antidote1911/freebot) | Renommage de films et de séries à partir de TheMovieDB, TheTVDB ou TVmaze. Le paquet fournit `freebot` et `freebot-cli` et peut cohabiter avec FileBot. |
| [`apps/gopaldenice`](https://github.com/Antidote1911/gopaldenice) | Gopal de Nice – Panique à Marseille, jeu d’action et de plateformes au clavier ou à la manette. |
| [`apps/hashcalc`](https://github.com/Antidote1911/hashcalc) | Calcul et vérification des empreintes de fichiers. La commande `hashcalc` ouvre l’interface graphique sans argument. Le paquet fournit les pages de manuel et les complétions Bash, Zsh et Fish. |
| [`apps/hexaforge`](https://github.com/Antidote1911/hexaforge) | Éditeur hexadécimal avec vue texte, inspection de données et comparaison de fichiers. Le paquet inclut le manuel et les exemples dans `/usr/share/doc/hexaforge`. |
| [`apps/rustine`](https://github.com/Antidote1911/rustine) | Studio de création de patchs autonomes pour Linux et Windows. Le paquet `rustine` inclut les deux modèles, le lanceur et la notice en français et en anglais. |
| [`apps/venom`](https://github.com/Antidote1911/venom) | Création et montage de volumes chiffrés avec Qt 6 et FUSE 3. La commande `venom` ouvre l’interface graphique. |
| `apps/packarch-skin` | sélecteur de thèmes des bureaux Openbox, XFCE et Packarch (Rust, dépôt [packarch-skin](https://github.com/packarch/packarch-skin) depuis 1.1.0, paquet dans `apps/packarch-skin`, construit en premier) : `packarch-skin apply THÈME`, `bar`, `list`, `check`, `openbox-menu`… ; `render` écrit le thème `default` dans le `/etc/skel` de `packarch-openbox-settings`, `packarch-xfce-settings` et `packarch-desktop-settings` à leur construction (`makedepends`). Thèmes de l'utilisateur dans `~/.config/openbox/themes`, `~/.config/xfce4/themes` ou `~/.config/packarch/themes`, où les thèmes du `/etc/skel` des paquets qui manquent sont copiés (1.5.0) ; sur XFCE : `apply` règle fond d'écran, thèmes GTK/xfwm4/icônes (avec `folder_color`)/curseur, couleurs de xfce4-terminal et de Geany, bouton des thèmes du tableau de bord (polices, barre et menus : Openbox seulement) |
| `apps/packarch-desktop` | compositeur Wayland `packarch` du bureau Packarch (Rust, Smithay, dépôt [packarch-desktop](https://github.com/packarch/packarch-desktop), anciennement `packarch-rwdesktop`) |
| `aur/*` | copies de PKGBUILD AUR : `gtkmm`, `nitrogen`, `xfce-polkit`, `lead-git`, `skippy-xd-git`, `ksuperkey`, `betterlockscreen`, `networkmanager-dmenu-git`, `light`, `beautyline` (thème d’icônes BeautyLine, dépendance de `packarch-icons`), `filebot` (renommage de films et séries, logiciel commercial : licence à acheter sur filebot.net), `cryptyrust` (notre application de chiffrement de fichiers, publiée sur l’AUR le 2026-11-25 : son PKGBUILD vient de là, et plus de `apps/`) |

Les paquets de thèmes remplacent les anciens paquets séparés
(`packarch-icons-arc`, `packarch-icons-luna`…, `packarch-gtk-theme-*`, et
depuis la fusion `packarch-*-openbox` : `replaces`). Ce qu'aucun thème
n'utilisait (`packarch-icons-extra`, devenu `packarch-extra`) a été supprimé
le 2026-11-01 ; il reste dans l'historique git.

**Crédits** : la plupart des thèmes, icônes, curseurs, polices, fonds d'écran
et scripts ont été rassemblés ou créés par Aditya Shakya (adi1090x), sous
licence GPL3 ; les mentions d'auteur des fichiers sont conservées.

Les `PKGBUILD` de nos applications sont uniquement ici (`apps/`) : leurs
dépôts n'ont pas à en contenir pour Arch Linux (sauf `cryptyrust`, publiée
sur l'AUR : `aur/cryptyrust`). Pour en ajouter une : créer
`apps/<nom>/PKGBUILD` avec `url=` pointant vers son dépôt GitHub et la source
`…/archive/refs/tags/v${pkgver}.tar.gz` pour les tags `vX.Y.Z` ou
`…/archive/refs/tags/${pkgver}.tar.gz` pour les tags `X.Y.Z`.

Gopal de Nice et Venom n’ont pas encore de tag. Leurs recettes fixent le
commit dans `_commit`. `./update.sh --apps` les conserve tels quels. Pour
changer de commit, mettre à jour `_commit`, `pkgver` ou `pkgrel` et vérifier
l’empreinte de la nouvelle archive. Pour HashCalc, le tag `v0.4.1` ne
contient pas de `Cargo.lock`, donc la recette en fournit un.

## Utilisation

```sh
./build.sh                     # construit ce qui a changé, copie dans ../myrepo/x86_64
./build.sh -f packarch-icons   # reconstruit un paquet
../myrepo/update.sh            # base de données, commit et push du dépôt binaire

./update.sh                    # reprend les PKGBUILD de l'AUR dans aur/
./update.sh --apps             # met pkgver de apps/* au dernier tag GitHub
```

Mise à jour complète : `./update.sh --apps`, `./update.sh`, `./build.sh`,
puis `../myrepo/update.sh`.

Après une modification, incrémenter `pkgrel` (ou `pkgver`) des paquets
modifiés : `build.sh` ne reconstruit que les versions absentes du dépôt
binaire (`update.sh --apps` le fait pour les nouvelles versions des
applications). `makepkg.conf` : code x86-64 générique (le `makepkg.conf` de
CachyOS peut être en `-march=native`), sans LTO (le code C embarqué par les
crates Rust, zstd ou sqlite, ne se lierait pas) et compression forte (limite
de 100 Mo par fichier de GitHub).
