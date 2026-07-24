# EponaOS Desktop 2026 — Suite complète

## Architecture des fichiers

```
BOOT.FTH          ← Chargeur principal
DESKTOP.FTH       ← Bureau avec barre des tâches, horloge, fond
THEME.FTH         ← Thème visuel (couleurs, polices)
TASKBAR.FTH       ← Barre des tâches intelligente
LAUNCHER.FTH      ← Lanceur d'applications (grille d'icônes)
APP-TERM.FTH      ← Terminal Forth
APP-SYSMON.FTH    ← Moniteur système (CPU, RAM, disques)
APP-PAINT.FTH     ← Application de dessin
APP-FILES.FTH     ← Explorateur de fichiers
APP-CALC.FTH      ← Calculatrice
APP-CLOCK.FTH     ← Horloge analogique
APP-NOTES.FTH     ← Bloc-notes
APP-GAMES.FTH     ← Mini-jeux (Snake)
```

---

## BOOT.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  EPONA OS 2026 — Boot Loader                                ║
\ ║  Charge le bureau et toutes les applications                 ║
\ ╚══════════════════════════════════════════════════════════════╝

\ ── Initialisation matérielle ──
disk:init drop
." EponaOS 2026 " cr

\ ── Chargement des modules ──
sys:load THEME.FTH
sys:load TASKBAR.FTH
sys:load LAUNCHER.FTH
sys:load APP-TERM.FTH
sys:load APP-SYSMON.FTH
sys:load APP-PAINT.FTH
sys:load APP-FILES.FTH
sys:load APP-CALC.FTH
sys:load APP-CLOCK.FTH
sys:load APP-NOTES.FTH
sys:load APP-GAMES.FTH
sys:load DESKTOP.FTH

\ ── Lancement du bureau ──
principal
```

---

## THEME.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  THEME.FTH — Thème visuel EponaOS 2026                      ║
\ ║  Palette moderne sombre avec accents bleus                   ║
\ ╚══════════════════════════════════════════════════════════════╝

\ ── Couleurs du bureau ──
0x1A1A2E constant BG-DARK          \ fond principal
0x16213E constant BG-PANEL         \ panneaux
0x0F3460 constant BG-ACCENT        \ accent
0x533483 constant BG-HIGHLIGHT     \ surbrillance
0xE94560 constant CLR-RED          \ rouge action
0x00D2FF constant CLR-CYAN         \ cyan info
0x00E676 constant CLR-GREEN        \ vert succès
0xFFAB40 constant CLR-ORANGE       \ orange warning
0xFFFFFF constant CLR-WHITE        \ texte principal
0xB0BEC5 constant CLR-GRAY         \ texte secondaire
0x37474F constant CLR-DARK-GRAY    \ bordures
0x263238 constant CLR-DARKER       \ fond profond
0x1E88E5 constant CLR-BLUE         \ bleu principal
0x42A5F5 constant CLR-BLUE-LIGHT   \ bleu clair
0x0D47A1 constant CLR-BLUE-DARK    \ bleu foncé
0x000000 constant CLR-BLACK        \ noir
0x2D2D44 constant CLR-SURFACE      \ surface éléments
0x3D3D5C constant CLR-SURFACE-HI   \ surface hover
0x4DB6AC constant CLR-TEAL         \ teal

\ ── Dimensions ──
36 constant TASKBAR-H              \ hauteur barre des tâches
8  constant PADDING                \ padding standard
4  constant BORDER-R               \ rayon bordures
2  constant SHADOW-SZ              \ taille ombre

\ ── Polices ──
1 constant FONT-SM                 \ petite police (8px)
2 constant FONT-MD                 \ moyenne (16px)
3 constant FONT-LG                 \ grande (24px)

\ ── Dessin utilitaires ──

: draw-shadow ( x y w h -- )
  \ Ombre portée sous un rectangle
  { x y w h -- }
  x SHADOW-SZ + y SHADOW-SZ + w h 0x0A000000 rect
;

: draw-panel ( x y w h color -- )
  \ Panneau avec ombre
  { x y w h color -- }
  x y w h draw-shadow
  x y w h color rect
  x y w 1 CLR-SURFACE-HI rect          \ bordure haute
  x y 1 h CLR-SURFACE-HI rect          \ bordure gauche
  x y h + 1 - w 1 CLR-DARK-GRAY rect   \ bordure basse
  x w + 1 - y 1 h CLR-DARK-GRAY rect   \ bordure droite
;

: draw-button ( x y w h label-addr label-len hover -- )
  { x y w h la ll hov -- }
  x y w h
  hov if CLR-SURFACE-HI else CLR-SURFACE then
  draw-panel
  \ Centrer le texte
  la ll
  ll 8 * FONT-SM *       \ largeur texte
  w swap - 2 /            \ offset x
  x + y h 8 FONT-SM * - 2 / +
  swap rot
  CLR-WHITE FONT-SM fb-text
;

: draw-icon-button ( x y w h char color -- )
  \ Bouton avec un caractère comme icône
  { x y w h ch color -- }
  x y w h CLR-SURFACE draw-panel
  x w 2 / + 4 -
  y h 2 / + 4 -
  ch color FONT-SM fb-text
;

: draw-separator ( x y len vertical -- )
  vertical if
    x y 1 len CLR-DARK-GRAY rect
  else
    x y len 1 CLR-DARK-GRAY rect
  then
;

: draw-progress ( x y w h pct color -- )
  \ Barre de progression
  { x y w h pct color -- }
  x y w h CLR-DARKER rect
  pct w * 100 / { filled -- }
  filled 0> if
    x y filled h color rect
  then
  x y w h CLR-DARK-GRAY rect-outline
;
```

---

## TASKBAR.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  TASKBAR.FTH — Barre des tâches EponaOS 2026                ║
\ ║  En bas de l'écran : lanceur, apps ouvertes, systray         ║
\ ╚══════════════════════════════════════════════════════════════╝

variable TB-CLOCK-BUF 16 allot    \ buffer pour l'horloge
variable TB-HOVER                  \ index bouton survolé (-1=aucun)
variable TB-APPS-OPEN              \ bitmap des apps ouvertes
0 constant APP-NONE
1 constant APP-TERMINAL
2 constant APP-SYSMON
4 constant APP-PAINT
8 constant APP-FILES
16 constant APP-CALC
32 constant APP-CLOCK
64 constant APP-NOTES
128 constant APP-SNAKE

-1 TB-HOVER !

\ ── Noms des applications ──
create APP-NAMES
  \ 8 apps × 12 caractères
  char T , char e , char r , char m , char i , char n , char a , char l , 0 , 0 , 0 , 0 ,
  char S , char y , char s , char M , char o , char n , 0 , 0 , 0 , 0 , 0 , 0 ,
  char P , char a , char i , char n , char t , 0 , 0 , 0 , 0 , 0 , 0 , 0 ,
  char F , char i , char l , char e , char s , 0 , 0 , 0 , 0 , 0 , 0 , 0 ,
  char C , char a , char l , char c , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 ,
  char C , char l , char o , char c , char k , 0 , 0 , 0 , 0 , 0 , 0 , 0 ,
  char N , char o , char t , char e , char s , 0 , 0 , 0 , 0 , 0 , 0 , 0 ,
  char S , char n , char a , char k , char e , 0 , 0 , 0 , 0 , 0 , 0 , 0 ,

\ ── Icônes des applications (caractères) ──
create APP-ICONS
  char > ,    \ Terminal
  char # ,    \ SysMon
  char * ,    \ Paint
  char = ,    \ Files
  char + ,    \ Calc
  char @ ,    \ Clock
  char ? ,    \ Notes
  char ~ ,    \ Snake

\ ── Couleurs des icônes ──
create APP-COLORS
  CLR-GREEN ,
  CLR-CYAN ,
  CLR-RED ,
  CLR-ORANGE ,
  CLR-BLUE-LIGHT ,
  CLR-TEAL ,
  CLR-WHITE ,
  CLR-GREEN ,

: tb-app-name ( idx -- addr len )
  12 * APP-NAMES +
  dup 12 + over
  begin 2dup > while
    dup @ 0= if drop swap - exit then
    1+
  repeat
  drop swap -
;

: tb-draw-clock ( x y -- )
  { x y -- }
  get-time { sec min hour day month year -- }
  \ Formater HH:MM
  x y
  hour 10 / 48 + CLR-WHITE FONT-SM fb-text
  x 8 + y
  hour 10 mod 48 + CLR-WHITE FONT-SM fb-text
  x 16 + y
  58 CLR-GRAY FONT-SM fb-text     \ ':'
  x 24 + y
  min 10 / 48 + CLR-WHITE FONT-SM fb-text
  x 32 + y
  min 10 mod 48 + CLR-WHITE FONT-SM fb-text
;

: tb-draw-date ( x y -- )
  { x y -- }
  get-time { sec min hour day month year -- }
  x y
  day 10 / 48 + CLR-GRAY FONT-SM fb-text
  x 8 + y
  day 10 mod 48 + CLR-GRAY FONT-SM fb-text
  x 16 + y
  47 CLR-GRAY FONT-SM fb-text    \ '/'
  x 24 + y
  month 10 / 48 + CLR-GRAY FONT-SM fb-text
  x 32 + y
  month 10 mod 48 + CLR-GRAY FONT-SM fb-text
;

: tb-draw-systray ( x y w -- )
  \ Zone système : CPU, RAM, réseau
  { x y w -- }
  \ Indicateur CPU (faux pour l'instant)
  x 4 + y 6 + 40 8 35 CLR-GREEN draw-progress
  x 4 + y 4 + s" CPU" CLR-GRAY FONT-SM fb-text

  \ Indicateur RAM
  heap-used 1024 / { ram-kb -- }
  x 50 + y 6 + 40 8
  ram-kb 256 * 1024 /   \ pourcentage approximatif
  CLR-CYAN draw-progress
  x 50 + y 4 + s" RAM" CLR-GRAY FONT-SM fb-text
;

: tb-draw ( scr-w scr-h -- )
  { sw sh -- }
  \ Fond de la barre
  0 sh TASKBAR-H - sw TASKBAR-H BG-PANEL rect
  \ Ligne séparatrice en haut
  0 sh TASKBAR-H - sw 1 CLR-BLUE-DARK rect

  \ ── Bouton Lanceur (logo) ──
  2 sh TASKBAR-H - 2 +
  TASKBAR-H 4 - TASKBAR-H 4 -
  CLR-BLUE draw-panel
  10 sh TASKBAR-H - 8 +
  s" E" CLR-WHITE FONT-MD fb-text

  \ ── Boutons des applications ──
  TASKBAR-H 4 + { btn-x -- }
  8 0 do
    i btn-x
    sh TASKBAR-H - 2 +
    TASKBAR-H 4 - TASKBAR-H 4 -

    \ Vérifier si cette app est ouverte
    1 i lshift TB-APPS-OPEN @ and { is-open -- }

    \ Couleur de fond
    is-open if
      CLR-BLUE-DARK
    else
      TB-HOVER @ i = if CLR-SURFACE-HI else CLR-SURFACE then
    then
    rect

    \ Icône
    i APP-ICONS + @
    btn-x 10 + sh TASKBAR-H - 8 +
    swap
    i APP-COLORS + @
    FONT-SM fb-text

    \ Indicateur app ouverte (point en bas)
    is-open if
      btn-x TASKBAR-H 4 - 2 / + 2 -
      sh 3 -
      4 2 CLR-BLUE-LIGHT rect
    then

    btn-x TASKBAR-H 4 - + 4 + to btn-x
  loop

  \ ── Zone système (droite) ──
  sw 200 - sh TASKBAR-H - 2 + 180 tb-draw-systray

  \ ── Horloge (extrême droite) ──
  sw 60 - sh TASKBAR-H - 6 + tb-draw-clock
  sw 60 - sh TASKBAR-H - 18 + tb-draw-date
;

: tb-click ( mx my sw sh -- app-id )
  \ Retourne l'ID de l'app cliquée (0=aucune, -1=lanceur)
  { mx my sw sh -- }
  my sh TASKBAR-H - < if 0 exit then   \ clic au-dessus de la barre

  \ Bouton lanceur
  mx TASKBAR-H < if -1 exit then

  \ Boutons apps
  mx TASKBAR-H 4 + -
  TASKBAR-H dup 4 - + /
  { app-idx -- }
  app-idx 0>= app-idx 8 < and if
    1 app-idx lshift
  else
    0
  then
;
```

---

## LAUNCHER.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  LAUNCHER.FTH — Lanceur d'applications (grille)             ║
\ ║  Affiche une grille d'icônes avec animation                  ║
\ ╚══════════════════════════════════════════════════════════════╝

variable LAUNCHER-VISIBLE
variable LAUNCHER-HOVER     \ index icône survolée
variable LAUNCHER-ANIM      \ compteur animation ouverture
0 LAUNCHER-VISIBLE !
-1 LAUNCHER-HOVER !
0 LAUNCHER-ANIM !

80 constant ICON-SIZE
16 constant ICON-GAP
4  constant GRID-COLS
2  constant GRID-ROWS

: launcher-width  GRID-COLS ICON-SIZE * GRID-COLS 1 - ICON-GAP * + PADDING 2 * + ;
: launcher-height GRID-ROWS ICON-SIZE * GRID-ROWS 1 - ICON-GAP * + PADDING 2 * + 40 + ;

: launcher-toggle
  LAUNCHER-VISIBLE @ if
    0 LAUNCHER-VISIBLE !
  else
    1 LAUNCHER-VISIBLE !
    0 LAUNCHER-ANIM !
  then
;

: launcher-draw-icon ( idx x y hover -- )
  { idx x y hov -- }
  \ Fond de l'icône
  x y ICON-SIZE ICON-SIZE
  hov if CLR-SURFACE-HI else CLR-SURFACE then
  draw-panel

  \ Icône (caractère agrandi)
  idx APP-ICONS + @
  x ICON-SIZE 2 / + 8 -
  y 12 +
  swap
  idx APP-COLORS + @
  FONT-LG fb-text

  \ Nom en dessous
  idx tb-app-name { na nl -- }
  na nl
  nl 8 * FONT-SM *
  ICON-SIZE swap - 2 / x +
  y ICON-SIZE 12 - +
  swap rot
  CLR-GRAY FONT-SM fb-text
;

: launcher-draw ( sw sh -- )
  LAUNCHER-VISIBLE @ 0= if exit then
  { sw sh -- }

  \ Animation d'ouverture
  LAUNCHER-ANIM @ 10 < if
    LAUNCHER-ANIM @ 1+ LAUNCHER-ANIM !
  then

  launcher-width { lw -- }
  launcher-height { lh -- }

  \ Position : au-dessus du bouton lanceur
  4 { lx -- }
  sh TASKBAR-H - lh - 4 { ly -- }

  \ Animation : hauteur progressive
  LAUNCHER-ANIM @ 10 < if
    lh LAUNCHER-ANIM @ * 10 / to lh
    sh TASKBAR-H - lh - 4 to ly
  then

  \ Fond du lanceur
  lx ly lw lh BG-PANEL draw-panel

  \ Titre
  lx PADDING + ly PADDING +
  s" Applications" CLR-WHITE FONT-MD fb-text

  \ Séparateur
  lx PADDING + ly 28 + lw PADDING 2 * - 0 draw-separator

  \ Grille d'icônes
  ly 36 + { grid-y -- }
  lx PADDING + { grid-x -- }

  8 0 do
    i GRID-COLS mod ICON-SIZE ICON-GAP + * grid-x +
    i GRID-COLS / ICON-SIZE ICON-GAP + * grid-y +
    { ix iy -- }
    i ix iy
    LAUNCHER-HOVER @ i = 
    launcher-draw-icon
  loop
;

: launcher-click ( mx my sw sh -- app-id )
  LAUNCHER-VISIBLE @ 0= if 0 exit then
  { mx my sw sh -- }

  launcher-width { lw -- }
  launcher-height { lh -- }
  4 { lx -- }
  sh TASKBAR-H - lh - 4 { ly -- }

  \ Vérifier si le clic est dans le lanceur
  mx lx < mx lx lw + >= or
  my ly < my ly lh + >= or
  or if
    0 LAUNCHER-VISIBLE !
    0 exit
  then

  \ Trouver l'icône cliquée
  ly 36 + { grid-y -- }
  lx PADDING + { grid-x -- }

  mx grid-x - ICON-SIZE ICON-GAP + /
  my grid-y - ICON-SIZE ICON-GAP + /
  GRID-COLS * +
  { idx -- }

  idx 0>= idx 8 < and if
    0 LAUNCHER-VISIBLE !
    1 idx lshift
  else
    0
  then
;

: launcher-mouse ( mx my sw sh -- )
  LAUNCHER-VISIBLE @ 0= if exit then
  { mx my sw sh -- }

  launcher-width { lw -- }
  launcher-height { lh -- }
  4 { lx -- }
  sh TASKBAR-H - lh - 4 { ly -- }
  ly 36 + { grid-y -- }
  lx PADDING + { grid-x -- }

  mx grid-x - ICON-SIZE ICON-GAP + /
  my grid-y - ICON-SIZE ICON-GAP + /
  GRID-COLS * +
  { idx -- }

  idx 0>= idx 8 < and if
    idx LAUNCHER-HOVER !
  else
    -1 LAUNCHER-HOVER !
  then
;
```

---

## APP-TERM.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-TERM.FTH — Terminal Forth interactif                    ║
\ ║  Émulateur de terminal avec historique et auto-complétion    ║
\ ╚══════════════════════════════════════════════════════════════╝

variable TERM-OPEN
variable TERM-X
variable TERM-Y
variable TERM-W
variable TERM-H
variable TERM-INPUT 256 allot    \ buffer d'entrée
variable TERM-INPUT-LEN
variable TERM-CURSOR
variable TERM-SCROLL
variable TERM-LINES 200 allot   \ historique (200 lignes × adresses)
variable TERM-LINE-COUNT
variable TERM-DRAGGING
variable TERM-DRAG-X
variable TERM-DRAG-Y

0 TERM-OPEN !
100 TERM-X !
60 TERM-Y !
500 TERM-W !
350 TERM-H !
0 TERM-INPUT-LEN !
0 TERM-CURSOR !
0 TERM-SCROLL !
0 TERM-LINE-COUNT !
0 TERM-DRAGGING !

: term-add-line ( addr len -- )
  \ Ajoute une ligne à l'historique dans memory
  { la ll -- }
  TERM-LINE-COUNT @ 200 >= if exit then
  here { dest -- }
  ll 0 do
    la i + @ dest i + !
  loop
  ll allot
  TERM-LINE-COUNT @ TERM-LINES + dest !
  TERM-LINE-COUNT @ 1+ TERM-LINE-COUNT !
;

: term-add-output ( addr len -- )
  \ Découpe un texte en lignes et les ajoute
  { ta tl -- }
  0 { start -- }
  tl 0 do
    ta i + @ 10 = if   \ newline
      ta start + i start - term-add-line
      i 1+ to start
    then
  loop
  start tl < if
    ta start + tl start - term-add-line
  then
;

: term-execute ( -- )
  \ Exécute la ligne d'entrée
  TERM-INPUT-LEN @ 0= if exit then

  \ Ajouter le prompt + commande à l'historique
  s" > " here swap 0 do
    over i + @ here i + !
  loop
  2 { plen -- }
  TERM-INPUT-LEN @ 0 do
    TERM-INPUT i + @ here plen i + + !
  loop
  here plen TERM-INPUT-LEN @ + term-add-line

  \ Compiler/exécuter
  TERM-INPUT TERM-INPUT-LEN @ evaluate

  \ Récupérer la sortie du print_buffer sera faite par le bureau

  \ Reset l'entrée
  0 TERM-INPUT-LEN !
  0 TERM-CURSOR !
;

: term-key ( ch -- )
  { ch -- }
  ch 13 = ch 10 = or if   \ Entrée
    term-execute exit
  then
  ch 8 = ch 127 = or if   \ Backspace
    TERM-INPUT-LEN @ 0> if
      TERM-INPUT-LEN @ 1- TERM-INPUT-LEN !
      TERM-CURSOR @ 0> if TERM-CURSOR @ 1- TERM-CURSOR ! then
    then
    exit
  then
  ch 27 = if exit then     \ Escape — ignorer
  ch 32 >= ch 127 < and if \ Caractère imprimable
    TERM-INPUT-LEN @ 255 < if
      ch TERM-INPUT TERM-INPUT-LEN @ + !
      TERM-INPUT-LEN @ 1+ TERM-INPUT-LEN !
      TERM-CURSOR @ 1+ TERM-CURSOR !
    then
  then
;

: term-draw-titlebar ( -- )
  TERM-X @ TERM-Y @
  TERM-W @ 24
  CLR-BLUE-DARK draw-panel

  TERM-X @ 8 + TERM-Y @ 4 +
  s" Terminal Forth" CLR-WHITE FONT-SM fb-text

  \ Bouton fermer
  TERM-X @ TERM-W @ + 22 -
  TERM-Y @ 2 +
  20 20
  s" X" 1 0 draw-button
;

: term-draw ( -- )
  TERM-OPEN @ 0= if exit then

  \ Ombre + fond
  TERM-X @ TERM-Y @ TERM-W @ TERM-H @ draw-shadow
  TERM-X @ TERM-Y @ TERM-W @ TERM-H @ CLR-DARKER rect

  \ Barre de titre
  term-draw-titlebar

  \ Zone de contenu
  TERM-X @ 4 + { cx -- }
  TERM-Y @ 28 + { cy -- }
  TERM-W @ 8 - { cw -- }
  TERM-H @ 56 - { ch -- }

  \ Fond de la zone texte
  cx cy cw ch CLR-BLACK rect

  \ Afficher les lignes d'historique
  ch 10 / { max-lines -- }
  TERM-LINE-COUNT @ { total -- }
  total max-lines - 0 max { start -- }

  total start do
    i start - 10 * cy + { ly -- }
    ly cy ch + >= if leave then
    i TERM-LINES + @ { line-addr -- }
    \ Afficher les caractères de la ligne
    line-addr 0 { la lp -- }
    begin
      la lp + @ dup 0<> over 10 <> and
    while
      cx lp 8 * + ly
      swap CLR-GREEN FONT-SM fb-text
      lp 1+ to lp
    repeat
    drop
  loop

  \ Zone d'entrée
  TERM-X @ 4 + TERM-H @ TERM-Y @ + 28 -
  TERM-W @ 8 - 24
  CLR-DARK-GRAY rect

  \ Prompt
  cx 4 + TERM-H @ TERM-Y @ + 24 -
  s" > " CLR-GREEN FONT-SM fb-text

  \ Texte d'entrée
  TERM-INPUT-LEN @ 0 do
    TERM-INPUT i + @
    cx 20 + i 8 * + TERM-H @ TERM-Y @ + 24 -
    swap CLR-WHITE FONT-SM fb-text
  loop

  \ Curseur clignotant
  ticks 500 mod 250 < if
    cx 20 + TERM-CURSOR @ 8 * +
    TERM-H @ TERM-Y @ + 24 -
    1 10 CLR-GREEN rect
  then
;

: term-mouse ( mx my btn -- )
  TERM-OPEN @ 0= if exit then
  { mx my btn -- }

  \ Clic sur le bouton fermer
  btn if
    mx TERM-X @ TERM-W @ + 22 - >=
    mx TERM-X @ TERM-W @ + 2 - < and
    my TERM-Y @ 2 + >=
    my TERM-Y @ 22 + < and
    and if
      0 TERM-OPEN !
      TB-APPS-OPEN @ APP-TERMINAL invert and TB-APPS-OPEN !
      exit
    then
  then

  \ Drag de la fenêtre (barre de titre)
  btn if
    my TERM-Y @ >= my TERM-Y @ 24 + < and
    mx TERM-X @ >= mx TERM-X @ TERM-W @ + < and
    and if
      TERM-DRAGGING @ 0= if
        1 TERM-DRAGGING !
        mx TERM-X @ - TERM-DRAG-X !
        my TERM-Y @ - TERM-DRAG-Y !
      then
    then
  else
    0 TERM-DRAGGING !
  then

  TERM-DRAGGING @ if
    mx TERM-DRAG-X @ - TERM-X !
    my TERM-DRAG-Y @ - TERM-Y !
  then
;
```

---

## APP-SYSMON.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-SYSMON.FTH — Moniteur système                          ║
\ ║  CPU, RAM, Disques, USB, Réseau                              ║
\ ╚══════════════════════════════════════════════════════════════╝

variable SYSM-OPEN
variable SYSM-X
variable SYSM-Y
variable SYSM-W
variable SYSM-H
variable SYSM-TAB         \ 0=CPU, 1=MEM, 2=DISK, 3=USB, 4=NET
variable SYSM-DRAGGING
variable SYSM-DRAG-X
variable SYSM-DRAG-Y
variable SYSM-CPU-HIST 60 allot   \ 60 derniers % CPU
variable SYSM-CPU-IDX

0 SYSM-OPEN !
150 SYSM-X !
80 SYSM-Y !
460 SYSM-W !
340 SYSM-H !
0 SYSM-TAB !
0 SYSM-DRAGGING !
0 SYSM-CPU-IDX !

: sysm-fake-cpu ( -- pct )
  \ Simule une charge CPU basée sur ticks
  ticks 7 mod ticks 13 mod + ticks 3 mod +
  100 mod 10 + 100 min
;

: sysm-draw-tab-button ( x y label-a label-l idx -- )
  { x y la ll idx -- }
  x y 80 24
  SYSM-TAB @ idx = if CLR-BLUE else CLR-SURFACE then
  rect
  la ll
  x 8 + y 4 +
  swap rot
  SYSM-TAB @ idx = if CLR-WHITE else CLR-GRAY then
  FONT-SM fb-text
;

: sysm-draw-cpu ( cx cy cw ch -- )
  { cx cy cw ch -- }
  \ Titre
  cx cy s" Processeur" CLR-WHITE FONT-MD fb-text

  \ Info CPU via CPUID
  cx cy 24 + s" Architecture: x86_64" CLR-GRAY FONT-SM fb-text

  \ Graphique CPU
  cx cy 44 + cw ch 60 - CLR-DARKER rect
  cx cy 44 + cw ch 60 - CLR-DARK-GRAY rect-outline

  \ Dessiner l'historique
  sysm-fake-cpu { cpu-pct -- }
  cpu-pct SYSM-CPU-HIST SYSM-CPU-IDX @ + !
  SYSM-CPU-IDX @ 1+ 60 mod SYSM-CPU-IDX !

  ch 60 - { graph-h -- }
  60 0 do
    SYSM-CPU-HIST i SYSM-CPU-IDX @ + 60 mod + @
    { pct -- }
    pct graph-h * 100 /
    { bar-h -- }
    cx i cw 60 / * +
    cy 44 + graph-h + bar-h -
    cw 60 / 1 max
    bar-h
    CLR-GREEN rect
  loop

  \ Texte du pourcentage
  cx cw + 80 -
  cy ch + 12 -
  cpu-pct 10 / 48 + CLR-WHITE FONT-MD fb-text
  cx cw + 64 -
  cy ch + 12 -
  cpu-pct 10 mod 48 + CLR-WHITE FONT-MD fb-text
  cx cw + 48 -
  cy ch + 12 -
  s" %" CLR-WHITE FONT-MD fb-text
;

: sysm-draw-mem ( cx cy cw ch -- )
  { cx cy cw ch -- }
  cx cy s" Memoire" CLR-WHITE FONT-MD fb-text

  heap-used { used -- }
  used 1024 / { kb -- }
  used 1048576 / { mb -- }

  cx cy 24 + s" Heap utilisee:" CLR-GRAY FONT-SM fb-text
  cx 120 + cy 24 +
  kb 10000 / 48 + CLR-CYAN FONT-SM fb-text
  cx 128 + cy 24 +
  kb 1000 / 10 mod 48 + CLR-CYAN FONT-SM fb-text
  cx 136 + cy 24 +
  kb 100 / 10 mod 48 + CLR-CYAN FONT-SM fb-text

  cx 144 + cy 24 +
  s" Ko" CLR-GRAY FONT-SM fb-text

  \ Barre de mémoire
  cx cy 48 + cw 20 - 20
  kb 100 * 4096 /    \ pct approximatif
  CLR-CYAN draw-progress

  \ Mémoire Forth
  cx cy 80 + s" Memory[] cellules:" CLR-GRAY FONT-SM fb-text
  cx cy 96 + s" Byte_mem: 256 Ko" CLR-GRAY FONT-SM fb-text
  cx cy 112 + s" String pool: actif" CLR-GRAY FONT-SM fb-text
;

: sysm-draw-disk ( cx cy cw ch -- )
  { cx cy cw ch -- }
  cx cy s" Stockage" CLR-WHITE FONT-MD fb-text

  cx cy 24 + s" NVMe:" CLR-GRAY FONT-SM fb-text
  cx 48 + cy 24 + s" non detecte" CLR-ORANGE FONT-SM fb-text

  cx cy 40 + s" AHCI:" CLR-GRAY FONT-SM fb-text
  cx 48 + cy 40 + s" non detecte" CLR-ORANGE FONT-SM fb-text

  cx cy 56 + s" USB MSD:" CLR-GRAY FONT-SM fb-text
  cx 72 + cy 56 + s" cle de boot" CLR-GREEN FONT-SM fb-text

  cx cy 80 + s" FAT32:" CLR-GRAY FONT-SM fb-text
  cx 56 + cy 80 + s" actif" CLR-GREEN FONT-SM fb-text
;

: sysm-draw-usb ( cx cy cw ch -- )
  { cx cy cw ch -- }
  cx cy s" Peripheriques USB" CLR-WHITE FONT-MD fb-text

  kb-found if
    cx cy 24 + s" Clavier HID: detecte" CLR-GREEN FONT-SM fb-text
  else
    cx cy 24 + s" Clavier HID: absent" CLR-ORANGE FONT-SM fb-text
  then

  xhci-souris? if
    cx cy 40 + s" Souris HID: detecte" CLR-GREEN FONT-SM fb-text
  else
    souris? if
      cx cy 40 + s" Pointeur: UEFI" CLR-CYAN FONT-SM fb-text
    else
      cx cy 40 + s" Souris: absente" CLR-ORANGE FONT-SM fb-text
    then
  then

  cx cy 64 + s" Controleur xHCI:" CLR-GRAY FONT-SM fb-text
;

: sysm-draw-net ( cx cy cw ch -- )
  { cx cy cw ch -- }
  cx cy s" Reseau" CLR-WHITE FONT-MD fb-text
  cx cy 24 + s" Interface: non initialise" CLR-ORANGE FONT-SM fb-text
  cx cy 40 + s" Utiliser: net:init" CLR-GRAY FONT-SM fb-text
  cx cy 56 + s" Puis: net:dhcp" CLR-GRAY FONT-SM fb-text
;

: sysm-draw ( -- )
  SYSM-OPEN @ 0= if exit then

  \ Ombre + fond
  SYSM-X @ SYSM-Y @ SYSM-W @ SYSM-H @ draw-shadow
  SYSM-X @ SYSM-Y @ SYSM-W @ SYSM-H @ CLR-DARKER rect

  \ Barre de titre
  SYSM-X @ SYSM-Y @ SYSM-W @ 24 CLR-BLUE-DARK draw-panel
  SYSM-X @ 8 + SYSM-Y @ 4 +
  s" Moniteur Systeme" CLR-WHITE FONT-SM fb-text

  \ Bouton fermer
  SYSM-X @ SYSM-W @ + 22 - SYSM-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Onglets
  SYSM-X @ 2 + SYSM-Y @ 26 + s" CPU" 3 0 sysm-draw-tab-button
  SYSM-X @ 84 + SYSM-Y @ 26 + s" MEM" 3 1 sysm-draw-tab-button
  SYSM-X @ 166 + SYSM-Y @ 26 + s" DISK" 4 2 sysm-draw-tab-button
  SYSM-X @ 248 + SYSM-Y @ 26 + s" USB" 3 3 sysm-draw-tab-button
  SYSM-X @ 330 + SYSM-Y @ 26 + s" NET" 3 4 sysm-draw-tab-button

  \ Contenu selon l'onglet
  SYSM-X @ 8 + { cx -- }
  SYSM-Y @ 56 + { cy -- }
  SYSM-W @ 16 - { cw -- }
  SYSM-H @ 64 - { ch -- }

  cx cy cw ch CLR-BLACK rect

  SYSM-TAB @ case
    0 of cx 4 + cy 4 + cw 8 - ch 8 - sysm-draw-cpu endof
    1 of cx 4 + cy 4 + cw 8 - ch 8 - sysm-draw-mem endof
    2 of cx 4 + cy 4 + cw 8 - ch 8 - sysm-draw-disk endof
    3 of cx 4 + cy 4 + cw 8 - ch 8 - sysm-draw-usb endof
    4 of cx 4 + cy 4 + cw 8 - ch 8 - sysm-draw-net endof
  endcase
;

: sysm-mouse ( mx my btn -- )
  SYSM-OPEN @ 0= if exit then
  { mx my btn -- }

  btn if
    \ Fermer
    mx SYSM-X @ SYSM-W @ + 22 - >=
    mx SYSM-X @ SYSM-W @ + 2 - < and
    my SYSM-Y @ 2 + >=
    my SYSM-Y @ 22 + < and
    and if
      0 SYSM-OPEN !
      TB-APPS-OPEN @ APP-SYSMON invert and TB-APPS-OPEN !
      exit
    then

    \ Onglets
    my SYSM-Y @ 26 + >= my SYSM-Y @ 50 + < and if
      mx SYSM-X @ - 82 /
      dup 0>= over 5 < and if
        SYSM-TAB !
      else drop then
      exit
    then

    \ Drag
    my SYSM-Y @ >= my SYSM-Y @ 24 + < and
    mx SYSM-X @ >= mx SYSM-X @ SYSM-W @ + < and
    and if
      SYSM-DRAGGING @ 0= if
        1 SYSM-DRAGGING !
        mx SYSM-X @ - SYSM-DRAG-X !
        my SYSM-Y @ - SYSM-DRAG-Y !
      then
    then
  else
    0 SYSM-DRAGGING !
  then

  SYSM-DRAGGING @ if
    mx SYSM-DRAG-X @ - SYSM-X !
    my SYSM-DRAG-Y @ - SYSM-Y !
  then
;
```

---

## APP-PAINT.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-PAINT.FTH — Application de dessin                      ║
\ ║  Palette de couleurs, pinceaux, gomme                        ║
\ ╚══════════════════════════════════════════════════════════════╝

variable PAINT-OPEN
variable PAINT-X
variable PAINT-Y
variable PAINT-W
variable PAINT-H
variable PAINT-COLOR      \ couleur active
variable PAINT-BRUSH      \ taille pinceau (1-8)
variable PAINT-TOOL       \ 0=pinceau, 1=ligne, 2=rect, 3=gomme
variable PAINT-DRAWING    \ en train de dessiner ?
variable PAINT-LAST-MX
variable PAINT-LAST-MY
variable PAINT-DRAGGING
variable PAINT-DRAG-X
variable PAINT-DRAG-Y

\ Canvas de dessin (dans le canvas principal de la VM)
variable PAINT-CX          \ coin haut-gauche de la zone de dessin
variable PAINT-CY
variable PAINT-CW
variable PAINT-CH

0 PAINT-OPEN !
200 PAINT-X !
50 PAINT-Y !
420 PAINT-W !
360 PAINT-H !
0xFFFFFF PAINT-COLOR !
2 PAINT-BRUSH !
0 PAINT-TOOL !
0 PAINT-DRAWING !
0 PAINT-DRAGGING !

\ Palette de couleurs
create PALETTE
  0x000000 , 0xFFFFFF , 0xFF0000 , 0x00FF00 ,
  0x0000FF , 0xFFFF00 , 0xFF00FF , 0x00FFFF ,
  0xFF8800 , 0x8800FF , 0x00FF88 , 0xFF0088 ,
  0x888888 , 0x444444 , 0xBBBBBB , 0x4488FF ,

: paint-palette-draw ( px py -- )
  { px py -- }
  16 0 do
    i 4 mod 20 * px +
    i 4 / 20 * py +
    18 18
    PALETTE i + @
    rect
    \ Bordure si couleur active
    PALETTE i + @ PAINT-COLOR @ = if
      i 4 mod 20 * px +
      i 4 / 20 * py +
      18 18
      CLR-WHITE rect-outline
    then
  loop
;

: paint-toolbar-draw ( tx ty -- )
  { tx ty -- }
  \ Boutons outils
  tx ty 24 24 s" P" 1
  PAINT-TOOL @ 0 = draw-button
  tx 26 + ty 24 24 s" L" 1
  PAINT-TOOL @ 1 = draw-button
  tx 52 + ty 24 24 s" R" 1
  PAINT-TOOL @ 2 = draw-button
  tx 78 + ty 24 24 s" E" 1
  PAINT-TOOL @ 3 = draw-button

  \ Taille pinceau
  tx ty 28 + s" Taille:" CLR-GRAY FONT-SM fb-text
  tx 56 + ty 28 +
  PAINT-BRUSH @ 48 + CLR-WHITE FONT-SM fb-text

  \ Boutons taille
  tx 72 + ty 26 + 16 16 s" -" 1 0 draw-button
  tx 90 + ty 26 + 16 16 s" +" 1 0 draw-button
;

: paint-draw-pixel-brush ( x y -- )
  \ Dessine un point avec le pinceau actuel
  { x y -- }
  PAINT-BRUSH @ { sz -- }
  x sz 2 / - y sz 2 / -
  sz sz
  PAINT-TOOL @ 3 = if CLR-BLACK else PAINT-COLOR @ then
  rect
;

: paint-draw ( -- )
  PAINT-OPEN @ 0= if exit then

  \ Fond
  PAINT-X @ PAINT-Y @ PAINT-W @ PAINT-H @ draw-shadow
  PAINT-X @ PAINT-Y @ PAINT-W @ PAINT-H @ CLR-DARKER rect

  \ Titre
  PAINT-X @ PAINT-Y @ PAINT-W @ 24 CLR-BLUE-DARK draw-panel
  PAINT-X @ 8 + PAINT-Y @ 4 +
  s" Dessin" CLR-WHITE FONT-SM fb-text

  \ Fermer
  PAINT-X @ PAINT-W @ + 22 - PAINT-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Barre d'outils (gauche)
  PAINT-X @ 4 + PAINT-Y @ 28 + paint-toolbar-draw

  \ Palette (gauche, sous les outils)
  PAINT-X @ 4 + PAINT-Y @ 80 + paint-palette-draw

  \ Zone de dessin
  PAINT-X @ 110 + { cx -- }
  PAINT-Y @ 28 + { cy -- }
  PAINT-W @ 114 - { cw -- }
  PAINT-H @ 32 - { ch -- }

  cx PAINT-CX !
  cy PAINT-CY !
  cw PAINT-CW !
  ch PAINT-CH !

  \ Fond zone dessin
  cx cy cw ch CLR-BLACK rect
  cx cy cw ch CLR-DARK-GRAY rect-outline
;

: paint-mouse ( mx my btn -- )
  PAINT-OPEN @ 0= if exit then
  { mx my btn -- }

  \ Fermer
  btn if
    mx PAINT-X @ PAINT-W @ + 22 - >=
    mx PAINT-X @ PAINT-W @ + 2 - < and
    my PAINT-Y @ 2 + >= my PAINT-Y @ 22 + < and
    and if
      0 PAINT-OPEN !
      TB-APPS-OPEN @ APP-PAINT invert and TB-APPS-OPEN !
      exit
    then
  then

  \ Palette
  btn if
    mx PAINT-X @ 4 + >= mx PAINT-X @ 84 + < and
    my PAINT-Y @ 80 + >= my PAINT-Y @ 160 + < and
    and if
      mx PAINT-X @ 4 + - 20 /
      my PAINT-Y @ 80 + - 20 /
      4 * +
      dup 0>= over 16 < and if
        PALETTE + @ PAINT-COLOR !
      else drop then
      exit
    then
  then

  \ Outils
  btn if
    my PAINT-Y @ 28 + >= my PAINT-Y @ 52 + < and
    mx PAINT-X @ 4 + >= mx PAINT-X @ 108 + < and
    and if
      mx PAINT-X @ 4 + - 26 /
      dup 0>= over 4 < and if
        PAINT-TOOL !
      else drop then
      exit
    then
  then

  \ Taille pinceau
  btn if
    my PAINT-Y @ 54 + >= my PAINT-Y @ 70 + < and if
      mx PAINT-X @ 76 + >= mx PAINT-X @ 92 + < and if
        PAINT-BRUSH @ 1 - 1 max PAINT-BRUSH !
        exit
      then
      mx PAINT-X @ 94 + >= mx PAINT-X @ 110 + < and if
        PAINT-BRUSH @ 1+ 8 min PAINT-BRUSH !
        exit
      then
    then
  then

  \ Dessin dans la zone
  btn if
    mx PAINT-CX @ >= mx PAINT-CX @ PAINT-CW @ + < and
    my PAINT-CY @ >= my PAINT-CY @ PAINT-CH @ + < and
    and if
      mx my paint-draw-pixel-brush
      PAINT-DRAWING @ if
        \ Interpolation entre le dernier point et celui-ci
        PAINT-LAST-MX @ PAINT-LAST-MY @
        mx my
        PAINT-TOOL @ 3 = if CLR-BLACK else PAINT-COLOR @ then
        ligne
      then
      1 PAINT-DRAWING !
      mx PAINT-LAST-MX !
      my PAINT-LAST-MY !
      exit
    then
  else
    0 PAINT-DRAWING !
  then

  \ Drag barre de titre
  btn if
    my PAINT-Y @ >= my PAINT-Y @ 24 + < and
    mx PAINT-X @ >= mx PAINT-X @ PAINT-W @ + < and
    and if
      PAINT-DRAGGING @ 0= if
        1 PAINT-DRAGGING !
        mx PAINT-X @ - PAINT-DRAG-X !
        my PAINT-Y @ - PAINT-DRAG-Y !
      then
    then
  else
    0 PAINT-DRAGGING !
  then

  PAINT-DRAGGING @ if
    mx PAINT-DRAG-X @ - PAINT-X !
    my PAINT-DRAG-Y @ - PAINT-Y !
  then
;
```

---

## APP-CALC.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-CALC.FTH — Calculatrice scientifique                   ║
\ ║  Mode pile Forth (RPN) + affichage classique                 ║
\ ╚══════════════════════════════════════════════════════════════╝

variable CALC-OPEN
variable CALC-X
variable CALC-Y
variable CALC-DISPLAY 32 allot    \ buffer d'affichage
variable CALC-DISP-LEN
variable CALC-RESULT
variable CALC-DRAGGING
variable CALC-DRAG-X
variable CALC-DRAG-Y

0 CALC-OPEN !
300 CALC-X !
120 CALC-Y !
0 CALC-DISP-LEN !
0 CALC-RESULT !
0 CALC-DRAGGING !

240 constant CALC-W
320 constant CALC-H

create CALC-BTNS
  \ 5 lignes × 4 colonnes (caractères)
  char C , char ( , char ) , char / ,
  char 7 , char 8 , char 9 , char * ,
  char 4 , char 5 , char 6 , char - ,
  char 1 , char 2 , char 3 , char + ,
  char 0 , char . , char < , char = ,

: calc-clear
  0 CALC-DISP-LEN !
  0 CALC-RESULT !
;

: calc-btn-color ( ch -- color )
  { ch -- }
  ch 48 >= ch 57 <= and if CLR-SURFACE exit then    \ chiffres
  ch 43 = ch 45 = or ch 42 = or ch 47 = or if
    CLR-BLUE-DARK exit                                \ opérateurs
  then
  ch 61 = if CLR-GREEN exit then                     \ =
  ch 67 = if CLR-RED exit then                       \ C
  CLR-SURFACE
;

: calc-process ( ch -- )
  { ch -- }
  ch 67 = if calc-clear exit then               \ C = clear

  ch 60 = if                                    \ < = backspace
    CALC-DISP-LEN @ 0> if
      CALC-DISP-LEN @ 1- CALC-DISP-LEN !
    then
    exit
  then

  ch 61 = if                                    \ = évaluer
    \ Construire la chaîne et évaluer avec le Forth
    CALC-DISPLAY CALC-DISP-LEN @ evaluate
    depth 0> if
      CALC-RESULT !
      \ Convertir le résultat en texte
      0 CALC-DISP-LEN !
      CALC-RESULT @
      dup 0< if negate then   \ valeur absolue pour affichage
      begin
        dup 10 mod 48 +
        CALC-DISPLAY CALC-DISP-LEN @ + !
        CALC-DISP-LEN @ 1+ CALC-DISP-LEN !
        10 /
        dup 0=
      until
      drop
      CALC-RESULT @ 0< if
        45 CALC-DISPLAY CALC-DISP-LEN @ + !  \ signe -
        CALC-DISP-LEN @ 1+ CALC-DISP-LEN !
      then
      \ Inverser les caractères
      CALC-DISP-LEN @ 2 / 0 do
        CALC-DISPLAY i + @
        CALC-DISPLAY CALC-DISP-LEN @ 1- i - + @
        CALC-DISPLAY i + !
        CALC-DISPLAY CALC-DISP-LEN @ 1- i - + !
      loop
    then
    exit
  then

  \ Ajouter le caractère
  CALC-DISP-LEN @ 30 < if
    ch CALC-DISPLAY CALC-DISP-LEN @ + !
    CALC-DISP-LEN @ 1+ CALC-DISP-LEN !
  then
;

: calc-draw ( -- )
  CALC-OPEN @ 0= if exit then

  CALC-X @ CALC-Y @ CALC-W CALC-H draw-shadow
  CALC-X @ CALC-Y @ CALC-W CALC-H CLR-DARKER rect

  \ Titre
  CALC-X @ CALC-Y @ CALC-W 24 CLR-BLUE-DARK draw-panel
  CALC-X @ 8 + CALC-Y @ 4 + s" Calculatrice" CLR-WHITE FONT-SM fb-text

  \ Fermer
  CALC-X @ CALC-W + 22 - CALC-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Écran d'affichage
  CALC-X @ 8 + CALC-Y @ 28 +
  CALC-W 16 - 40
  CLR-BLACK rect

  CALC-X @ 8 + CALC-Y @ 28 +
  CALC-W 16 - 40
  CLR-DARK-GRAY rect-outline

  \ Texte de l'affichage (aligné à droite)
  CALC-DISP-LEN @ 0> if
    CALC-DISPLAY CALC-DISP-LEN @
    CALC-W 24 - CALC-DISP-LEN @ 16 * -
    CALC-X @ + CALC-Y @ 38 +
    swap rot
    CLR-WHITE FONT-MD fb-text
  else
    CALC-X @ CALC-W + 32 - CALC-Y @ 38 +
    s" 0" CLR-GRAY FONT-MD fb-text
  then

  \ Boutons
  52 constant BTN-W
  48 constant BTN-H
  CALC-X @ 8 + { bx0 -- }
  CALC-Y @ 76 + { by0 -- }

  20 0 do
    i 4 mod BTN-W 4 + * bx0 + { bx -- }
    i 4 / BTN-H 4 + * by0 + { by -- }
    CALC-BTNS i + @ { ch -- }

    bx by BTN-W BTN-H
    ch calc-btn-color rect

    bx by BTN-W BTN-H CLR-DARK-GRAY rect-outline

    \ Caractère centré
    bx BTN-W 2 / + 8 -
    by BTN-H 2 / + 8 -
    ch
    CLR-WHITE FONT-MD fb-text
  loop
;

: calc-mouse ( mx my btn -- )
  CALC-OPEN @ 0= if exit then
  { mx my btn -- }

  btn 0= if 0 CALC-DRAGGING ! exit then

  \ Fermer
  mx CALC-X @ CALC-W + 22 - >=
  mx CALC-X @ CALC-W + 2 - < and
  my CALC-Y @ 2 + >= my CALC-Y @ 22 + < and
  and if
    0 CALC-OPEN !
    TB-APPS-OPEN @ APP-CALC invert and TB-APPS-OPEN !
    exit
  then

  \ Boutons
  CALC-X @ 8 + { bx0 -- }
  CALC-Y @ 76 + { by0 -- }
  52 constant BTN-W2
  48 constant BTN-H2

  mx bx0 >= mx bx0 BTN-W2 4 + 4 * + < and
  my by0 >= my by0 BTN-H2 4 + 5 * + < and
  and if
    mx bx0 - BTN-W2 4 + /
    my by0 - BTN-H2 4 + /
    4 * +
    { idx -- }
    idx 0>= idx 20 < and if
      CALC-BTNS idx + @ calc-process
    then
    exit
  then

  \ Drag
  my CALC-Y @ >= my CALC-Y @ 24 + < and
  mx CALC-X @ >= mx CALC-X @ CALC-W + < and
  and if
    CALC-DRAGGING @ 0= if
      1 CALC-DRAGGING !
      mx CALC-X @ - CALC-DRAG-X !
      my CALC-Y @ - CALC-DRAG-Y !
    then
  then

  CALC-DRAGGING @ if
    mx CALC-DRAG-X @ - CALC-X !
    my CALC-DRAG-Y @ - CALC-Y !
  then
;
```

---

## APP-CLOCK.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-CLOCK.FTH — Horloge analogique                         ║
\ ║  Cadran rond avec aiguilles                                  ║
\ ╚══════════════════════════════════════════════════════════════╝

variable CLK-OPEN
variable CLK-X
variable CLK-Y
variable CLK-DRAGGING
variable CLK-DRAG-X
variable CLK-DRAG-Y

0 CLK-OPEN !
500 CLK-X !
100 CLK-Y !
0 CLK-DRAGGING !

220 constant CLK-SIZE

\ Tables sin/cos approchées (×256, 12 entrées pour les heures)
\ sin(0°)..sin(330°) × 256
create SIN-TABLE
  0 , 128 , 221 , 256 , 221 , 128 , 0 , -128 , -221 , -256 , -221 , -128 ,
create COS-TABLE
  256 , 221 , 128 , 0 , -128 , -221 , -256 , -221 , -128 , 0 , 128 , 221 ,

\ Sin/cos pour 60 positions (minutes/secondes) × 256
\ Approximation : on réutilise les 12 positions × 5
: sin60 ( idx -- sin*256 )
  60 mod
  dup 5 / SIN-TABLE + @     \ interpolation grossière
  swap 5 mod                 \ fraction
  drop                       \ simplifié : pas d'interpolation
;

: cos60 ( idx -- cos*256 )
  60 mod
  dup 5 / COS-TABLE + @
  swap 5 mod
  drop
;

: clk-hand ( cx cy length idx maxidx color -- )
  \ Dessine une aiguille
  { cx cy len idx maxv color -- }
  \ Angle : idx * 360 / maxv, converti en position sin/cos
  idx 60 * maxv / { pos60 -- }
  cx pos60 sin60 len * 256 / +
  cy pos60 cos60 len * 256 / -
  { ex ey -- }
  cx cy ex ey color ligne
;

: clk-draw ( -- )
  CLK-OPEN @ 0= if exit then

  CLK-X @ CLK-Y @ CLK-SIZE CLK-SIZE draw-shadow
  CLK-X @ CLK-Y @ CLK-SIZE CLK-SIZE CLR-DARKER rect

  \ Titre
  CLK-X @ CLK-Y @ CLK-SIZE 24 CLR-BLUE-DARK draw-panel
  CLK-X @ 8 + CLK-Y @ 4 + s" Horloge" CLR-WHITE FONT-SM fb-text

  CLK-X @ CLK-SIZE + 22 - CLK-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Centre du cadran
  CLK-X @ CLK-SIZE 2 / + { cx -- }
  CLK-Y @ 24 + CLK-SIZE 24 - 2 / + { cy -- }
  CLK-SIZE 24 - 2 / 8 - { radius -- }

  \ Cadran fond
  cx radius - cy radius - radius 2 * radius 2 * CLR-BLACK rect

  \ Marques des heures
  12 0 do
    i SIN-TABLE + @ radius * 256 / cx +
    i COS-TABLE + @ radius * 256 / cy swap -
    { mx my -- }
    mx 2 - my 2 - 4 4 CLR-WHITE rect
  loop

  \ Lire l'heure
  get-time { sec min hour day month year -- }

  \ Aiguille des heures
  cx cy radius 2 / hour 12 mod 12 CLR-WHITE clk-hand

  \ Aiguille des minutes
  cx cy radius 3 / min 60 CLR-CYAN clk-hand

  \ Aiguille des secondes
  cx cy radius 8 - sec 60 CLR-RED clk-hand

  \ Point central
  cx 2 - cy 2 - 4 4 CLR-WHITE rect

  \ Heure digitale en dessous
  CLK-X @ CLK-SIZE 2 / + 24 -
  CLK-Y @ CLK-SIZE - 8 +
  hour 10 / 48 + CLR-WHITE FONT-MD fb-text
  CLK-X @ CLK-SIZE 2 / + 8 -
  CLK-Y @ CLK-SIZE - 8 +
  hour 10 mod 48 + CLR-WHITE FONT-MD fb-text
  CLK-X @ CLK-SIZE 2 / + 8 +
  CLK-Y @ CLK-SIZE - 8 +
  58 CLR-GRAY FONT-MD fb-text    \ ':'
  CLK-X @ CLK-SIZE 2 / + 24 +
  CLK-Y @ CLK-SIZE - 8 +
  min 10 / 48 + CLR-WHITE FONT-MD fb-text
  CLK-X @ CLK-SIZE 2 / + 40 +
  CLK-Y @ CLK-SIZE - 8 +
  min 10 mod 48 + CLR-WHITE FONT-MD fb-text
;

: clk-mouse ( mx my btn -- )
  CLK-OPEN @ 0= if exit then
  { mx my btn -- }
  btn 0= if 0 CLK-DRAGGING ! exit then

  mx CLK-X @ CLK-SIZE + 22 - >=
  mx CLK-X @ CLK-SIZE + 2 - < and
  my CLK-Y @ 2 + >= my CLK-Y @ 22 + < and
  and if
    0 CLK-OPEN !
    TB-APPS-OPEN @ APP-CLOCK invert and TB-APPS-OPEN !
    exit
  then

  my CLK-Y @ >= my CLK-Y @ 24 + < and
  mx CLK-X @ >= mx CLK-X @ CLK-SIZE + < and
  and if
    CLK-DRAGGING @ 0= if
      1 CLK-DRAGGING !
      mx CLK-X @ - CLK-DRAG-X !
      my CLK-Y @ - CLK-DRAG-Y !
    then
  then

  CLK-DRAGGING @ if
    mx CLK-DRAG-X @ - CLK-X !
    my CLK-DRAG-Y @ - CLK-Y !
  then
;
```

---

## APP-NOTES.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-NOTES.FTH — Bloc-notes simple                          ║
\ ║  Éditeur de texte basique avec sauvegarde                    ║
\ ╚══════════════════════════════════════════════════════════════╝

variable NOTE-OPEN
variable NOTE-X
variable NOTE-Y
variable NOTE-W
variable NOTE-H
variable NOTE-BUF 1024 allot
variable NOTE-LEN
variable NOTE-CURSOR
variable NOTE-DRAGGING
variable NOTE-DRAG-X
variable NOTE-DRAG-Y

0 NOTE-OPEN !
250 NOTE-X !
90 NOTE-Y !
380 NOTE-W !
280 NOTE-H !
0 NOTE-LEN !
0 NOTE-CURSOR !
0 NOTE-DRAGGING !

: note-key ( ch -- )
  { ch -- }
  ch 8 = ch 127 = or if
    NOTE-LEN @ 0> if
      NOTE-LEN @ 1- NOTE-LEN !
      NOTE-CURSOR @ 0> if NOTE-CURSOR @ 1- NOTE-CURSOR ! then
    then
    exit
  then
  ch 13 = ch 10 = or if
    NOTE-LEN @ 1023 < if
      10 NOTE-BUF NOTE-LEN @ + !
      NOTE-LEN @ 1+ NOTE-LEN !
      NOTE-CURSOR @ 1+ NOTE-CURSOR !
    then
    exit
  then
  ch 32 >= ch 127 < and if
    NOTE-LEN @ 1023 < if
      ch NOTE-BUF NOTE-LEN @ + !
      NOTE-LEN @ 1+ NOTE-LEN !
      NOTE-CURSOR @ 1+ NOTE-CURSOR !
    then
  then
;

: note-draw ( -- )
  NOTE-OPEN @ 0= if exit then

  NOTE-X @ NOTE-Y @ NOTE-W @ NOTE-H @ draw-shadow
  NOTE-X @ NOTE-Y @ NOTE-W @ NOTE-H @ CLR-DARKER rect

  \ Titre
  NOTE-X @ NOTE-Y @ NOTE-W @ 24 CLR-BLUE-DARK draw-panel
  NOTE-X @ 8 + NOTE-Y @ 4 + s" Notes" CLR-WHITE FONT-SM fb-text

  \ Fermer
  NOTE-X @ NOTE-W @ + 22 - NOTE-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Bouton sauvegarder
  NOTE-X @ NOTE-W @ + 46 - NOTE-Y @ 2 + 22 20
  s" S" 1 0 draw-button

  \ Zone texte
  NOTE-X @ 4 + NOTE-Y @ 28 +
  NOTE-W @ 8 - NOTE-H @ 32 -
  CLR-BLACK rect

  \ Afficher le texte
  NOTE-X @ 8 + { tx -- }
  NOTE-Y @ 32 + { ty -- }
  0 { col -- }
  NOTE-LEN @ 0 do
    NOTE-BUF i + @ { ch -- }
    ch 10 = if
      0 to col
      ty 10 + to ty
    else
      tx col 8 * +
      ty
      ch CLR-WHITE FONT-SM fb-text
      col 1+ to col
      col NOTE-W @ 16 - 8 / >= if
        0 to col
        ty 10 + to ty
      then
    then
  loop

  \ Curseur
  ticks 500 mod 250 < if
    tx col 8 * + ty
    1 10 CLR-CYAN rect
  then
;

: note-save ( -- )
  \ Sauvegarde dans un fichier
  NOTE-BUF NOTE-LEN @
  sys:write NOTES.TXT
;

: note-mouse ( mx my btn -- )
  NOTE-OPEN @ 0= if exit then
  { mx my btn -- }
  btn 0= if 0 NOTE-DRAGGING ! exit then

  \ Fermer
  mx NOTE-X @ NOTE-W @ + 22 - >=
  mx NOTE-X @ NOTE-W @ + 2 - < and
  my NOTE-Y @ 2 + >= my NOTE-Y @ 22 + < and
  and if
    0 NOTE-OPEN !
    TB-APPS-OPEN @ APP-NOTES invert and TB-APPS-OPEN !
    exit
  then

  \ Sauvegarder
  mx NOTE-X @ NOTE-W @ + 46 - >=
  mx NOTE-X @ NOTE-W @ + 24 - < and
  my NOTE-Y @ 2 + >= my NOTE-Y @ 22 + < and
  and if
    note-save
    exit
  then

  \ Drag
  my NOTE-Y @ >= my NOTE-Y @ 24 + < and
  mx NOTE-X @ >= mx NOTE-X @ NOTE-W @ + < and
  and if
    NOTE-DRAGGING @ 0= if
      1 NOTE-DRAGGING !
      mx NOTE-X @ - NOTE-DRAG-X !
      my NOTE-Y @ - NOTE-DRAG-Y !
    then
  then

  NOTE-DRAGGING @ if
    mx NOTE-DRAG-X @ - NOTE-X !
    my NOTE-DRAG-Y @ - NOTE-Y !
  then
;
```

---

## APP-FILES.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-FILES.FTH — Explorateur de fichiers                    ║
\ ╚══════════════════════════════════════════════════════════════╝

variable FILES-OPEN
variable FILES-X
variable FILES-Y
variable FILES-W
variable FILES-H
variable FILES-DRAGGING
variable FILES-DRAG-X
variable FILES-DRAG-Y
variable FILES-SCROLL

0 FILES-OPEN !
180 FILES-X !
70 FILES-Y !
400 FILES-W !
300 FILES-H !
0 FILES-DRAGGING !
0 FILES-SCROLL !

: files-draw ( -- )
  FILES-OPEN @ 0= if exit then

  FILES-X @ FILES-Y @ FILES-W @ FILES-H @ draw-shadow
  FILES-X @ FILES-Y @ FILES-W @ FILES-H @ CLR-DARKER rect

  \ Titre
  FILES-X @ FILES-Y @ FILES-W @ 24 CLR-BLUE-DARK draw-panel
  FILES-X @ 8 + FILES-Y @ 4 + s" Explorateur" CLR-WHITE FONT-SM fb-text

  FILES-X @ FILES-W @ + 22 - FILES-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Barre d'adresse
  FILES-X @ 4 + FILES-Y @ 28 +
  FILES-W @ 8 - 20 CLR-DARK-GRAY rect
  FILES-X @ 8 + FILES-Y @ 32 +
  s" / (racine USB)" CLR-WHITE FONT-SM fb-text

  \ En-tête de colonnes
  FILES-X @ 4 + FILES-Y @ 52 +
  FILES-W @ 8 - 14 CLR-SURFACE rect
  FILES-X @ 8 + FILES-Y @ 54 +
  s" Nom" CLR-WHITE FONT-SM fb-text
  FILES-X @ FILES-W @ + 100 - FILES-Y @ 54 +
  s" Taille" CLR-WHITE FONT-SM fb-text

  \ Séparateur
  FILES-X @ 4 + FILES-Y @ 66 + FILES-W @ 8 - 0 draw-separator

  \ Instructions
  FILES-X @ 8 + FILES-Y @ 76 +
  s" Utiliser: disk:init puis disk:ls /" CLR-GRAY FONT-SM fb-text
  FILES-X @ 8 + FILES-Y @ 92 +
  s" Les fichiers .FTH sont chargeables" CLR-GRAY FONT-SM fb-text
  FILES-X @ 8 + FILES-Y @ 108 +
  s" avec sys:load FICHIER.FTH" CLR-GRAY FONT-SM fb-text
;

: files-mouse ( mx my btn -- )
  FILES-OPEN @ 0= if exit then
  { mx my btn -- }
  btn 0= if 0 FILES-DRAGGING ! exit then

  mx FILES-X @ FILES-W @ + 22 - >=
  mx FILES-X @ FILES-W @ + 2 - < and
  my FILES-Y @ 2 + >= my FILES-Y @ 22 + < and
  and if
    0 FILES-OPEN !
    TB-APPS-OPEN @ APP-FILES invert and TB-APPS-OPEN !
    exit
  then

  my FILES-Y @ >= my FILES-Y @ 24 + < and
  mx FILES-X @ >= mx FILES-X @ FILES-W @ + < and
  and if
    FILES-DRAGGING @ 0= if
      1 FILES-DRAGGING !
      mx FILES-X @ - FILES-DRAG-X !
      my FILES-Y @ - FILES-DRAG-Y !
    then
  then

  FILES-DRAGGING @ if
    mx FILES-DRAG-X @ - FILES-X !
    my FILES-DRAG-Y @ - FILES-Y !
  then
;
```

---

## APP-GAMES.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  APP-GAMES.FTH — Snake                                      ║
\ ║  Jeu classique dans une fenêtre                              ║
\ ╚══════════════════════════════════════════════════════════════╝

variable SNAKE-OPEN
variable SNAKE-X
variable SNAKE-Y
variable SNAKE-DRAGGING
variable SNAKE-DRAG-X
variable SNAKE-DRAG-Y

\ État du jeu
variable SNAKE-DIR       \ 0=droite, 1=bas, 2=gauche, 3=haut
variable SNAKE-LEN       \ longueur actuelle
variable SNAKE-SCORE
variable SNAKE-ALIVE
variable SNAKE-TICK      \ compteur pour la vitesse
variable SNAKE-FOOD-X
variable SNAKE-FOOD-Y
variable SNAKE-BODY 400 allot  \ max 200 segments × 2 (x, y)

0 SNAKE-OPEN !
350 SNAKE-X !
80 SNAKE-Y !
0 SNAKE-DRAGGING !

300 constant SNAKE-W
280 constant SNAKE-H
20  constant GRID-SZ     \ taille d'une cellule
\ Grille: (SNAKE-W - 8) / GRID-SZ × (SNAKE-H - 56) / GRID-SZ

: snake-grid-w SNAKE-W 8 - GRID-SZ / ;
: snake-grid-h SNAKE-H 56 - GRID-SZ / ;

: snake-init
  0 SNAKE-DIR !
  3 SNAKE-LEN !
  0 SNAKE-SCORE !
  1 SNAKE-ALIVE !
  0 SNAKE-TICK !

  \ Position initiale (centre de la grille)
  snake-grid-w 2 / { sx -- }
  snake-grid-h 2 / { sy -- }

  3 0 do
    sx i - SNAKE-BODY i 2 * + !
    sy SNAKE-BODY i 2 * 1+ + !
  loop

  \ Nourriture aléatoire
  snake-grid-w hasard SNAKE-FOOD-X !
  snake-grid-h hasard SNAKE-FOOD-Y !
;

: snake-move ( -- )
  SNAKE-ALIVE @ 0= if exit then

  \ Tête actuelle
  SNAKE-BODY @ { hx -- }
  SNAKE-BODY 1+ @ { hy -- }

  \ Nouvelle tête selon la direction
  SNAKE-DIR @ case
    0 of hx 1+ hy endof
    1 of hx hy 1+ endof
    2 of hx 1- hy endof
    3 of hx hy 1- endof
  endcase
  { nx ny -- }

  \ Vérifier les murs
  nx 0< nx snake-grid-w >= or
  ny 0< ny snake-grid-h >= or
  or if
    0 SNAKE-ALIVE !
    exit
  then

  \ Vérifier collision avec le corps
  SNAKE-LEN @ 0 do
    SNAKE-BODY i 2 * + @ nx =
    SNAKE-BODY i 2 * 1+ + @ ny =
    and if
      0 SNAKE-ALIVE !
      exit
    then
  loop

  \ Décaler le corps
  SNAKE-LEN @ 1 do
    SNAKE-LEN @ i - { j -- }
    SNAKE-BODY j 1- 2 * + @ SNAKE-BODY j 2 * + !
    SNAKE-BODY j 1- 2 * 1+ + @ SNAKE-BODY j 2 * 1+ + !
  loop

  \ Nouvelle tête
  nx SNAKE-BODY !
  ny SNAKE-BODY 1+ !

  \ Manger la nourriture ?
  nx SNAKE-FOOD-X @ =
  ny SNAKE-FOOD-Y @ =
  and if
    SNAKE-SCORE @ 10 + SNAKE-SCORE !
    SNAKE-LEN @ 1+ dup 200 min SNAKE-LEN !
    \ Copier la queue pour l'extension
    SNAKE-LEN @ 2 * 2 - { tail -- }
    SNAKE-BODY tail + @ SNAKE-BODY tail 2 + + !
    SNAKE-BODY tail 1+ + @ SNAKE-BODY tail 3 + + !
    \ Nouvelle nourriture
    snake-grid-w hasard SNAKE-FOOD-X !
    snake-grid-h hasard SNAKE-FOOD-Y !
  then
;

: snake-draw ( -- )
  SNAKE-OPEN @ 0= if exit then

  SNAKE-X @ SNAKE-Y @ SNAKE-W SNAKE-H draw-shadow
  SNAKE-X @ SNAKE-Y @ SNAKE-W SNAKE-H CLR-DARKER rect

  \ Titre
  SNAKE-X @ SNAKE-Y @ SNAKE-W 24 CLR-BLUE-DARK draw-panel
  SNAKE-X @ 8 + SNAKE-Y @ 4 + s" Snake" CLR-WHITE FONT-SM fb-text

  \ Score
  SNAKE-X @ 80 + SNAKE-Y @ 4 +
  s" Score:" CLR-GRAY FONT-SM fb-text
  SNAKE-X @ 128 + SNAKE-Y @ 4 +
  SNAKE-SCORE @ 100 / 48 + CLR-CYAN FONT-SM fb-text
  SNAKE-X @ 136 + SNAKE-Y @ 4 +
  SNAKE-SCORE @ 10 / 10 mod 48 + CLR-CYAN FONT-SM fb-text
  SNAKE-X @ 144 + SNAKE-Y @ 4 +
  SNAKE-SCORE @ 10 mod 48 + CLR-CYAN FONT-SM fb-text

  \ Fermer
  SNAKE-X @ SNAKE-W + 22 - SNAKE-Y @ 2 + 20 20
  s" X" 1 0 draw-button

  \ Zone de jeu
  SNAKE-X @ 4 + { gx -- }
  SNAKE-Y @ 28 + { gy -- }
  SNAKE-W 8 - { gw -- }
  SNAKE-H 56 - { gh -- }

  gx gy gw gh CLR-BLACK rect
  gx gy gw gh CLR-DARK-GRAY rect-outline

  SNAKE-ALIVE @ 0= if
    gx gw 2 / + 40 -
    gy gh 2 / + 4 -
    s" GAME OVER" CLR-RED FONT-MD fb-text
    gx gw 2 / + 56 -
    gy gh 2 / + 20 +
    s" Cliquer pour rejouer" CLR-GRAY FONT-SM fb-text
    exit
  then

  \ Dessiner la nourriture
  SNAKE-FOOD-X @ GRID-SZ * gx +
  SNAKE-FOOD-Y @ GRID-SZ * gy +
  GRID-SZ 2 - GRID-SZ 2 -
  CLR-RED rect

  \ Dessiner le serpent
  SNAKE-LEN @ 0 do
    SNAKE-BODY i 2 * + @ GRID-SZ * gx + 1+
    SNAKE-BODY i 2 * 1+ + @ GRID-SZ * gy + 1+
    GRID-SZ 2 - GRID-SZ 2 -
    i 0= if CLR-GREEN else CLR-TEAL then
    rect
  loop

  \ Boutons directionnels
  SNAKE-X @ 4 + SNAKE-Y @ SNAKE-H + 28 -
  \ ← ↑ ↓ →
  gx gw 2 / + 30 - SNAKE-Y @ SNAKE-H + 28 -
  20 20 s" <" 1 0 draw-button
  gx gw 2 / + 30 - 24 + SNAKE-Y @ SNAKE-H + 28 -
  20 20 s" >" 1 0 draw-button
  gx gw 2 / + 30 - 12 + SNAKE-Y @ SNAKE-H + 28 - 20 -
  20 20 s" ^" 1 0 draw-button
  gx gw 2 / + 30 - 12 + SNAKE-Y @ SNAKE-H + 28 -
  20 20 s" v" 1 0 draw-button

  \ Avancer le serpent (basé sur le temps)
  SNAKE-TICK @ 1+ SNAKE-TICK !
  SNAKE-TICK @ 8 mod 0= if
    snake-move
  then
;

: snake-mouse ( mx my btn -- )
  SNAKE-OPEN @ 0= if exit then
  { mx my btn -- }
  btn 0= if 0 SNAKE-DRAGGING ! exit then

  \ Fermer
  mx SNAKE-X @ SNAKE-W + 22 - >=
  mx SNAKE-X @ SNAKE-W + 2 - < and
  my SNAKE-Y @ 2 + >= my SNAKE-Y @ 22 + < and
  and if
    0 SNAKE-OPEN !
    TB-APPS-OPEN @ APP-SNAKE invert and TB-APPS-OPEN !
    exit
  then

  \ Game over → relancer
  SNAKE-ALIVE @ 0= if
    snake-init
    exit
  then

  \ Boutons directionnels
  SNAKE-X @ 4 + SNAKE-W 2 / + { cx -- }
  SNAKE-Y @ SNAKE-H + 28 - { cy -- }

  \ ←
  mx cx 30 - >= mx cx 10 - < and
  my cy >= my cy 20 + < and
  and if 2 SNAKE-DIR ! exit then

  \ →
  mx cx 30 - 24 + >= mx cx 30 - 44 + < and
  my cy >= my cy 20 + < and
  and if 0 SNAKE-DIR ! exit then

  \ ↑
  mx cx 30 - 12 + >= mx cx 30 - 32 + < and
  my cy 20 - >= my cy < and
  and if 3 SNAKE-DIR ! exit then

  \ ↓
  mx cx 30 - 12 + >= mx cx 30 - 32 + < and
  my cy >= my cy 20 + < and
  and if 1 SNAKE-DIR ! exit then

  \ Drag
  my SNAKE-Y @ >= my SNAKE-Y @ 24 + < and
  mx SNAKE-X @ >= mx SNAKE-X @ SNAKE-W + < and
  and if
    SNAKE-DRAGGING @ 0= if
      1 SNAKE-DRAGGING !
      mx SNAKE-X @ - SNAKE-DRAG-X !
      my SNAKE-Y @ - SNAKE-DRAG-Y !
    then
  then

  SNAKE-DRAGGING @ if
    mx SNAKE-DRAG-X @ - SNAKE-X !
    my SNAKE-DRAG-Y @ - SNAKE-Y !
  then
;

: snake-key ( ch -- )
  SNAKE-OPEN @ 0= if exit then
  SNAKE-ALIVE @ 0= if exit then
  { ch -- }
  ch 113 = ch 81 = or if 2 SNAKE-DIR ! then  \ q/Q = gauche
  ch 100 = ch 68 = or if 0 SNAKE-DIR ! then  \ d/D = droite
  ch 122 = ch 90 = or if 3 SNAKE-DIR ! then  \ z/Z = haut
  ch 115 = ch 83 = or if 1 SNAKE-DIR ! then  \ s/S = bas
;
```

---

## DESKTOP.FTH
```forth
\ ╔══════════════════════════════════════════════════════════════╗
\ ║  DESKTOP.FTH — Bureau principal EponaOS 2026                ║
\ ║  Gère le rendu, les événements et le lancement des apps      ║
\ ╚══════════════════════════════════════════════════════════════╝

variable DESK-FRAME        \ compteur de frame
variable DESK-FPS          \ FPS calculé
variable DESK-LAST-TICK    \ dernier tick pour calcul FPS
variable DESK-FPS-COUNT    \ compteur frames pour FPS

0 DESK-FRAME !
0 DESK-FPS !
0 DESK-LAST-TICK !
0 DESK-FPS-COUNT !

\ ── Initialisation du snake ──
snake-init

: desk-open-app ( app-bit -- )
  { ab -- }
  ab TB-APPS-OPEN @ or TB-APPS-OPEN !
  ab case
    APP-TERMINAL of 1 TERM-OPEN ! endof
    APP-SYSMON  of 1 SYSM-OPEN ! endof
    APP-PAINT   of 1 PAINT-OPEN ! endof
    APP-FILES   of 1 FILES-OPEN ! endof
    APP-CALC    of 1 CALC-OPEN ! endof
    APP-CLOCK   of 1 CLK-OPEN ! endof
    APP-NOTES   of 1 NOTE-OPEN ! endof
    APP-SNAKE   of 1 SNAKE-OPEN ! snake-init endof
  endcase
;

: desk-draw-wallpaper ( sw sh -- )
  { sw sh -- }
  \ Fond dégradé vertical (du sombre au plus sombre)
  sh TASKBAR-H - 8 / { band-h -- }
  8 0 do
    0 i band-h * sw band-h
    BG-DARK i 2 * -     \ nuance légère
    rect
  loop

  \ Logo / titre centré
  sw 2 / 100 - 40
  s" EponaOS 2026" CLR-BLUE-LIGHT FONT-LG fb-text

  sw 2 / 80 - 72
  s" Forth Operating System" CLR-GRAY FONT-SM fb-text
;

: desk-draw-fps ( sw sh -- )
  { sw sh -- }
  \ Calcul FPS
  DESK-FPS-COUNT @ 1+ DESK-FPS-COUNT !
  ticks { now -- }
  now DESK-LAST-TICK @ - 1000 >= if
    DESK-FPS-COUNT @ DESK-FPS !
    0 DESK-FPS-COUNT !
    now DESK-LAST-TICK !
  then

  \ Afficher FPS en haut à droite
  sw 48 - 2
  DESK-FPS @ 10 / 48 + CLR-GRAY FONT-SM fb-text
  sw 40 - 2
  DESK-FPS @ 10 mod 48 + CLR-GRAY FONT-SM fb-text
  sw 32 - 2
  s" fps" CLR-GRAY FONT-SM fb-text
;

: desk-dispatch-key ( ch -- )
  \ Distribue les touches aux applications
  TERM-OPEN @ if ch term-key exit then
  NOTE-OPEN @ if ch note-key exit then
  SNAKE-OPEN @ if ch snake-key exit then
;

: desk-dispatch-mouse ( mx my btn -- )
  { mx my btn -- }
  \ Priorité aux apps au premier plan (ordre inverse)
  SNAKE-OPEN @ if mx my btn snake-mouse exit then
  NOTE-OPEN @  if mx my btn note-mouse exit then
  CALC-OPEN @  if mx my btn calc-mouse exit then
  CLK-OPEN @   if mx my btn clk-mouse exit then
  PAINT-OPEN @ if mx my btn paint-mouse exit then
  FILES-OPEN @ if mx my btn files-mouse exit then
  SYSM-OPEN @  if mx my btn sysm-mouse exit then
  TERM-OPEN @  if mx my btn term-mouse exit then
;

: desk-render ( -- )
  fb-size { sw sh -- }

  \ 1. Fond d'écran
  sw sh desk-draw-wallpaper

  \ 2. Applications (du fond au premier plan)
  term-draw
  sysm-draw
  files-draw
  paint-draw
  calc-draw
  clk-draw
  note-draw
  snake-draw

  \ 3. Lanceur (par-dessus les apps)
  sw sh launcher-draw

  \ 4. Barre des tâches (toujours au-dessus)
  sw sh tb-draw

  \ 5. FPS
  sw sh desk-draw-fps

  \ 6. Transfert vers l'écran
  fb-swap
;

: desk-handle-input ( -- )
  \ Clavier
  touche? dup if
    dup 27 = if   \ ESC
      drop
      LAUNCHER-VISIBLE @ if
        0 LAUNCHER-VISIBLE !
      then
    else
      desk-dispatch-key
    then
  else
    drop
  then

  \ Souris
  souris { mx my btn -- }

  btn if
    fb-size { sw sh -- }

    \ Vérifier le lanceur en premier
    LAUNCHER-VISIBLE @ if
      mx my sw sh launcher-click
      dup 0<> if
        desk-open-app
      else drop then
      exit
    then

    \ Barre des tâches
    mx my sw sh tb-click
    dup -1 = if
      drop launcher-toggle exit
    then
    dup 0<> if
      \ Toggle l'app
      dup TB-APPS-OPEN @ and if
        \ Déjà ouverte → la fermer
        dup TB-APPS-OPEN @ swap invert and TB-APPS-OPEN !
        \ Mettre à jour les flags de visibilité
        dup APP-TERMINAL = if 0 TERM-OPEN ! then
        dup APP-SYSMON = if 0 SYSM-OPEN ! then
        dup APP-PAINT = if 0 PAINT-OPEN ! then
        dup APP-FILES = if 0 FILES-OPEN ! then
        dup APP-CALC = if 0 CALC-OPEN ! then
        dup APP-CLOCK = if 0 CLK-OPEN ! then
        dup APP-NOTES = if 0 NOTE-OPEN ! then
        dup APP-SNAKE = if 0 SNAKE-OPEN ! then
        drop
      else
        desk-open-app
      then
      exit
    else drop then

    \ Apps
    mx my btn desk-dispatch-mouse
  else
    \ Mouvement souris (sans clic)
    mx my 0 desk-dispatch-mouse
    fb-size launcher-mouse
  then
;

: principal ( -- )
  \ Initialisation
  fb-size canvas-resize   \ canvas plein écran
  0 effacer

  \ Boucle principale du bureau
  begin
    desk-render
    desk-handle-input
    16 ms                 \ ~60 FPS
    DESK-FRAME @ 1+ DESK-FRAME !
  again
;

." Desktop 2026 charge. Tapez 'principal' pour lancer." cr
```

---

## Résumé des fonctionnalités

| Application | Fonctionnalités |
|---|---|
| **Bureau** | Fond dégradé, logo, FPS counter, dispatch événements |
| **Barre des tâches** | 8 boutons apps, indicateurs CPU/RAM, horloge/date, lanceur |
| **Lanceur** | Grille 4×2 avec icônes, animation d'ouverture, hover |
| **Terminal** | Entrée texte, historique, curseur clignotant, évaluation Forth |
| **Moniteur système** | 5 onglets (CPU/MEM/DISK/USB/NET), graphe CPU, barres de progression |
| **Paint** | 16 couleurs, 4 outils (pinceau/ligne/rect/gomme), taille variable |
| **Calculatrice** | 20 boutons, mode RPN Forth, affichage dynamique |
| **Horloge** | Cadran analogique, 3 aiguilles, heure digitale |
| **Notes** | Éditeur texte, retour à la ligne, sauvegarde fichier |
| **Fichiers** | Interface basique, instructions pour disk:init |
| **Snake** | Jeu complet, contrôles ZQSD + boutons, score, game over |

Toutes les fenêtres sont **déplaçables** (drag sur la barre de titre) et **fermables** (bouton X). Le thème utilise une palette sombre avec accents bleus/cyan pour un look moderne 2026.