# plasma-globalmenu (custom-arch fork)

Fork minimal des composants du **menu global** de Plasma (plasma-workspace 6.8.4)
utilisés par `custom-arch`, avec deux correctifs pour Unity Editor (appmenu
GTK/GMenu exporté via `org.gtk.Menus` + `org.kde.plasma.gmenu_dbusmenu_proxy`).

## Contenu
- `gmenu-dbusmenu-proxy/` : `gmenudbusmenuproxy` (proxy GMenu → DBusMenu, service
  systemd `plasma-gmenudbusmenuproxy`).
- `applets/appmenu/` : l'applet `org.kde.plasma.appmenu` (QML + modèle C++).
- `libdbusmenuqt/` : le parseur DBusMenu utilisé par l'applet.
- `config-*.h`, `CMakeLists.txt` : projet CMake isolé pour builder les deux.

## Correctifs
1. **`applets/appmenu/appmenumodel.cpp`** — `onActiveWindowChanged()` ne vide
   plus le menu quand la fenêtre active n'est pas une tâche gérée
   (`activeTask()` invalide). Cela arrivait en **Play mode** dans Unity, qui
   donne le focus à une fenêtre interne sans `_KDE_NET_WM_APPMENU_*`.
2. **`gmenu-dbusmenu-proxy/window.cpp`** — un item dont l'action existe mais est
   exportée `enabled=false` (Unity garde ses GActions « insensibles » dès que
   sa fenêtre n'a pas le focus) reste **cliquable** (`enabled = actionOk`).

## Build
```
cmake -S . -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_APPLET=ON
cmake --build build -j
```
Artefacts :
- `build/out/plasma/applets/org.kde.plasma.appmenu.so`
- `build/gmenu-dbusmenu-proxy/gmenudbusmenuproxy`

## Install
- proxy : `cp build/gmenu-dbusmenu-proxy/gmenudbusmenuproxy ~/.local/bin/` +
  override systemd user `plasma-gmenudbusmenuproxy.service`.
- applet : `sudo cp build/out/plasma/applets/org.kde.plasma.appmenu.so
  /usr/lib/qt6/plugins/plasma/applets/`.

Basé sur plasma-workspace v6.8.4 (GPL-2.0+/LGPL, voir en-têtes de chaque fichier).
