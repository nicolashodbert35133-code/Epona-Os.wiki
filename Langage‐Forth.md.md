Voici **Langage-Forth.md**, la page du wiki dédiée au Forth système d’Epona OS.  


# 🐎 Langage Forth — Epona OS

Le langage Forth d’Epona OS est un **langage système bare‑metal**, minimaliste, orthogonal, compilé JIT, conçu pour **toucher le métal** sans simulateur.  
Il sert d’interface directe entre l’utilisateur, les agents, et le matériel : CPU, mémoire, interruptions, PCIe, NVMe, GPU, IO industriels.

Ce document présente la syntaxe, les primitives, les agents, les bonnes pratiques et les exemples d’utilisation.

---

# 🧩 1. Philosophie du Forth Epona

Le Forth d’Epona repose sur trois principes :

1. **Simplicité** : chaque primitive fait une seule chose, parfaitement.  
2. **Orthogonalité** : primitives cohérentes, prévisibles, combinables.  
3. **Bare‑metal** : accès direct au CPU, à la mémoire, aux bus matériels.

> *Le Forth d’Epona n’est pas un langage de haut niveau : c’est un outil pour piloter le matériel.*

---

# 🔧 2. Syntaxe générale

Epona utilise un Forth moderne, clair, avec :

- pile de données  
- pile de retour  
- mots définis par l’utilisateur  
- compilation immédiate ou différée  
- JIT interne (propriétaire)

### Exemple simple
```
: hello ." Bonjour Epona" ;
hello
```

### Exemple avec calcul
```
10 20 + .
```

---

# 🧠 3. Primitives système

Les primitives Forth d’Epona sont organisées par domaine matériel.

## CPU
- `reg:read rax`  
- `reg:write rax 0x1234`  
- `cpu:step`  
- `cpu:trace`

## Mémoire
- `page:alloc`  
- `page:map`  
- `page:dump`  
- `mem:read`  
- `mem:write`

## Interruptions
- `idt:set`  
- `apic:timer`  
- `irq:count`

## PCIe
- `pci:list`  
- `pci:read`  
- `pci:write`

## NVMe
- `nvme:read`  
- `nvme:info`

## Réseau
- `tcp:info`  
- `udp:recv`

## IO embarqué
- `uart:read`  
- `spi:transfer`  
- `gpio:get`  
- `adc:read`  
- `pwm:set`

## GPU vectoriel
- `draw:rect`  
- `draw:text`  
- `draw:graph`  
- `draw:shadow`  
- `draw:clip`

---

# 🧱 4. Agents Forth

Epona OS est un système **agentique** : chaque module est un agent isolé.

### Propriétés des agents
- sandbox mémoire  
- sandbox IO  
- sandbox CPU  
- communication via primitives  
- redémarrage individuel  
- sécurité garantie par le noyau Rust

### Exemple d’agent
```
agent cpu-explorer
  reg:read rax .
  reg:read rip .
end
```

---

# 🎨 5. Forth & pipeline graphique

Le Forth d’Epona permet de dessiner des dashboards vectoriels GPU.

### Exemple : rectangle
```
100 100 300 200 draw:rect
```

### Exemple : texte
```
"CPU Explorer" 120 120 draw:text
```

### Exemple : graphe
```
cpu:freq draw:graph
```

---

# 🧬 6. Forth & éducation x86

Le Forth d’Epona est utilisé pour :

- lire les registres CPU  
- visualiser le pipeline d’exécution  
- manipuler la mémoire physique  
- installer des handlers IRQ  
- explorer le PCIe  
- lire des blocs NVMe  
- dessiner des dashboards pédagogiques

C’est un outil idéal pour apprendre l’architecture x86 **sur le vrai matériel**.

---

# 🏭 7. Forth & industrie

Le Forth d’Epona permet de piloter :

- capteurs  
- actionneurs  
- moteurs  
- automates  
- microcontrôleurs  
- machines CNC  
- robots  
- systèmes embarqués

Grâce aux primitives industrielles :

- CAN  
- Modbus  
- UART  
- SPI  
- GPIO  
- ADC  
- PWM

---

# 🛡️ 8. Sécurité du Forth

Le Forth est **MIT**, mais exécuté dans un environnement sécurisé :

- sandbox mémoire  
- sandbox IO  
- sandbox CPU  
- vérification des primitives  
- noyau Rust propriétaire  
- boot EFI signé

Impossible pour un script Forth de casser le système.

---

# 🧭 9. Bonnes pratiques

- Toujours isoler les agents  
- Ne jamais manipuler CR3 hors sandbox  
- Utiliser `page:dump` avant `page:map`  
- Utiliser `cpu:trace` pour comprendre un mot complexe  
- Dessiner des dashboards pour visualiser les données  
- Documenter chaque primitive utilisée

---

# 📚 10. Exemples complets

## Lire les registres CPU
```
reg:read rax .
reg:read rip .
reg:read cr3 .
```

## Mapper une page
```
page:alloc dup 0x400000 page:map
```

## Installer un handler IRQ
```
: irq-handler ." IRQ !" ;
irq-handler 32 idt:set
```

## Lire un bloc NVMe
```
0 nvme:read dump
```

## Dessiner un dashboard CPU
```
"CPU" 20 20 draw:text
reg:read rax 40 60 draw:text
cpu:freq draw:graph
```

---
# Forth — Guide Pratique pour EponaOS

C'est exactement comme ça qu'on apprend ! En testant, en cassant des trucs, en recommençant. Voici un guide progressif adapté à **ton** EponaOS.

---

## La logique de base — La pile

```forth
\ Forth pense à l'envers du langage humain
\ Tu empiles les arguments AVANT l'opération

\ En math normal :  3 + 4
\ En Forth :        3 4 +

3 4 + .        \ → 7
10 2 - .       \ → 8
5 3 * .        \ → 15
10 2 / .       \ → 5

\ La pile c'est comme une pile d'assiettes
\ Le dernier posé est le premier pris

1 2 3          \ pile : [1 2 3]  ← 3 est au sommet
.              \ affiche 3, pile : [1 2]
.              \ affiche 2, pile : [1]
.              \ affiche 1, pile : []
```

---

## Visualiser la pile — Ton meilleur ami

```forth
\ .s affiche la pile SANS la détruire
\ Utilise-le tout le temps quand tu débogues

1 2 3 .s       \ → <3> 1 2 3
+    .s        \ → <2> 1 5
*    .s        \ → <1> 5

\ pile affiche aussi la pile
1 2 3 pile     \ → Pile: [1, 2, 3]

\ depth dit combien d'éléments
1 2 3 depth .  \ → 3
```

---

## Les manipulations de pile

```forth
\ dup — copie le sommet
5 dup .s       \ → <2> 5 5
5 dup * .      \ → 25  (5 carré !)

\ drop — jette le sommet
1 2 3 drop .s  \ → <2> 1 2

\ swap — échange les 2 du sommet
1 2 swap .s    \ → <2> 2 1

\ over — copie le 2ème
1 2 over .s    \ → <3> 1 2 1

\ rot — fait tourner les 3 du sommet
1 2 3 rot .s   \ → <3> 2 3 1

\ nip — supprime le 2ème
1 2 3 nip .s   \ → <2> 1 3

\ tuck — met le sommet sous le 2ème
1 2 tuck .s    \ → <3> 2 1 2
```

---

## Définir ses premiers mots

```forth
\ Un mot = une fonction
\ Syntaxe : : nom  code... ;

: bonjour   ." Bonjour EponaOS !" cr ;
bonjour     \ → Bonjour EponaOS !

: double   2 * ;
5 double . \ → 10

: carré    dup * ;
7 carré .  \ → 49

: cube     dup carré * ;
3 cube .   \ → 27

\ Plusieurs arguments
: somme3   + + ;
1 2 3 somme3 .   \ → 6

\ Utiliser d'autres mots
: hyp2     carré swap carré + ;
3 4 hyp2 . \ → 25  (3²+4² = 25)
```

---

## Les variables

```forth
\ Créer une variable
variable score
variable vie
variable niveau

\ Écrire dedans
100 score !
3   vie !
1   niveau !

\ Lire
score @ .      \ → 100
vie @ .        \ → 3

\ Modifier
score @ 10 + score !   \ score += 10
score @ .              \ → 110

\ Raccourci avec +!
10 score +!            \ score += 10
score @ .              \ → 120
```

---

## Les conditions

```forth
\ if ... then  (si vrai)
5 3 > if ." cinq est grand" cr then

\ if ... else ... then
variable x
10 x !

x @ 0 > if
  ." positif" cr
else
  ." négatif ou nul" cr
then

\ Comparaisons disponibles
\ =   <>   <   >   <=   >=
\ 0=  0<>  0<  0>

: abs-val   dup 0< if negate then ;
-7 abs-val .   \ → 7
```

---

## Les boucles

```forth
\ Boucle DO LOOP (for classique)
10 0 do
  i .
loop
\ → 0 1 2 3 4 5 6 7 8 9

\ Avec pas
20 0 do
  i .
2 +loop
\ → 0 2 4 6 8 10 12 14 16 18

\ Boucle BEGIN UNTIL (while)
variable compteur
0 compteur !

begin
  compteur @ .
  1 compteur +!
  compteur @ 5 =
until
\ → 0 1 2 3 4

\ Boucle BEGIN AGAIN (infinie)
\ (toujours dans un mot, avec une sortie)
: attendre-touche
  begin
    touche? dup
  until
  emit   \ affiche la touche
;

\ Boucle BEGIN WHILE REPEAT
variable n
10 n !
begin
  n @ 0 >
while
  n @ .
  -1 n +!
repeat
\ → 10 9 8 7 6 5 4 3 2 1
```

---

## Les locals — Plus lisible

```forth
\ Sans locals (style pile pur)
: distance   \ ( x1 y1 x2 y2 -- dist² )
  rot -      \ dy
  -rot -     \ dx
  swap
  dup * swap dup * +
;

\ Avec locals (beaucoup plus clair !)
: distance   \ ( x1 y1 x2 y2 -- dist² )
  { x1 y1 x2 y2 -- }
  x2 x1 - dup *
  y2 y1 - dup *
  +
;

3 4 0 0 distance .   \ → 25

\ Les locals rendent le code lisible
: bmi   { poids taille -- }
  poids taille dup * /   \ poids / taille²
;

70 170 bmi .   \ → 0  (entier, pas flottant encore)
```

---

## Exemple concret — Mini jeu dans EponaOS

```forth
\ ════════════════════════════════════
\ DEVINE LE NOMBRE — Jeu complet
\ ════════════════════════════════════

variable secret
variable tentatives
variable MAX-TENT
10 MAX-TENT !

: nouveau-jeu
  100 hasard 1 +    \ nombre entre 1 et 100
  secret !
  0 tentatives !
  ." Devine un nombre entre 1 et 100" cr
  ." Tu as " MAX-TENT @ . ." tentatives" cr
;

: lire-nombre   \ ( -- n )
  \ Lit un nombre depuis le clavier
  0 { n -- }
  begin
    touche?
    dup 48 >= over 57 <= and   \ entre '0' et '9'
  while
    48 -             \ convertit en chiffre
    n 10 * + to n
  repeat
  drop
  n
;

: verifier   \ ( essai -- )
  { essai -- }
  1 tentatives +!

  essai secret @ = if
    ." BRAVO ! Tu as trouve en "
    tentatives @ .
    ." tentatives !" cr
    exit
  then

  tentatives @ MAX-TENT @ >= if
    ." Perdu ! C'etait " secret @ . cr
    exit
  then

  essai secret @ < if
    ." Trop petit !"
  else
    ." Trop grand !"
  then
  cr

  ." Tentative " tentatives @ .
  ." /" MAX-TENT @ . cr
;

: jouer
  nouveau-jeu
  begin
    ." > "
    lire-nombre
    verifier
    \ Continue jusqu'à trouvé ou max tentatives
    tentatives @ MAX-TENT @ >=
    secret @   \ sera 0 si trouvé (trick)
    0= or
  until
;

jouer
```

---

## Dessin — Ce qui est fun sur EponaOS

```forth
\ ════════════════════════════════════
\ DESSINER C'EST FACILE
\ ════════════════════════════════════

\ Effacer l'écran en bleu marine
0x0A0A2E effacer

\ Dessiner des rectangles
100 100 200 150 0xFF0000 rect    \ rouge
50  50  100  80 0x00FF00 rect    \ vert
200 200 150 100 0x0000FF rect    \ bleu

\ Afficher du texte
100 50 s" Bonjour !" 0xFFFFFF 2 fb-text

\ Envoyer à l'écran
fb-swap

\ ────────────────────────────────────
\ Animation simple
\ ────────────────────────────────────

variable bx    \ position balle x
variable by    \ position balle y
variable bdx   \ vitesse x
variable bdy   \ vitesse y

100 bx !
100 by !
3   bdx !
2   bdy !

fb-size { sw sh -- }

: bouge-balle
  \ Effacer l'ancienne position
  bx @ 2 - by @ 2 - 14 14 0x0A0A2E rect

  \ Déplacer
  bdx @ bx +!
  bdy @ by +!

  \ Rebonds
  bx @ sw 10 - >= if bdx @ negate bdx ! then
  bx @ 10 <= if bdx @ negate bdx ! then
  by @ sh TASKBAR-H - 10 - >= if bdy @ negate bdy ! then
  by @ 10 <= if bdy @ negate bdy ! then

  \ Dessiner la nouvelle balle
  bx @ 5 - by @ 5 - 10 10 0xFF6600 rect
;

: animation
  begin
    bouge-balle
    fb-swap
    16 ms
    touche?
  until
  emit
;

animation
```

---

## Pattern utile — Le CASE

```forth
\ Équivalent du switch/case

variable direction
0 direction !   \ 0=nord 1=est 2=sud 3=ouest

: affiche-dir
  direction @ case
    0 of ." Nord" endof
    1 of ." Est"  endof
    2 of ." Sud"  endof
    3 of ." Ouest" endof
    ." Inconnu"   \ default
  endcase
  cr
;

affiche-dir    \ → Nord
1 direction !
affiche-dir    \ → Est
```

---

## Pattern utile — DEFER pour les callbacks

```forth
\ Permet de changer le comportement d'un mot au runtime

defer action-joueur

: aller-nord   ." Tu vas au nord" cr ;
: aller-sud    ." Tu vas au sud"  cr ;
: attaquer     ." Tu attaques !"  cr ;

' aller-nord is action-joueur
action-joueur    \ → Tu vas au nord

' attaquer is action-joueur
action-joueur    \ → Tu attaques !

\ Très utile pour les jeux :
defer on-click
defer on-key
defer on-frame

: jeu-principal
  begin
    on-frame
    touche? if on-key then
    souris drop drop \ clic
    if on-click then
    16 ms
  again
;
```

---

## Les erreurs fréquentes et comment les éviter

```forth
\ ❌ ERREUR 1 : Pile vide
. .    \ Error: pile vide (drop)

\ ✅ Vérifier avec depth
depth 0 > if . then

\ ────────────────────────────────────

\ ❌ ERREUR 2 : Oublier les arguments
: double * ;    \ manque un argument !
\ double utilise 2 valeurs mais n'en met qu'une...

\ ✅ Commenter la signature de pile
: double   \ ( n -- n*2 )
  2 * ;

\ ────────────────────────────────────

\ ❌ ERREUR 3 : Mauvais ordre des arguments
: soustrait   - ;
10 3 soustrait .    \ → 7 ✓
3 10 soustrait .    \ → -7  (attention à l'ordre !)

\ ✅ Toujours mettre dans le bon ordre
\ ( a b -- a-b )  : a est mis AVANT b

\ ────────────────────────────────────

\ ❌ ERREUR 4 : Boucle infinie accidentelle
begin again    \ sans condition = bloquant !

\ ✅ Toujours une sortie
begin
  touche?       \ condition de sortie
until

\ ────────────────────────────────────

\ ❌ ERREUR 5 : Oublier drop après if sans else
5 3 >    \ laisse 1 sur la pile !
if
  ." oui" cr
then
\ pile : [] ← OK, le if consomme le flag

\ Mais :
5 3 > .s    \ <1> 1 sur la pile si pas utilisé

\ ✅ Nettoyer la pile
5 3 > if ." oui" cr then   \ if consomme le flag
```

---

## Techniques avancées — Aller plus loin

```forth
\ ════════════════════════════════════
\ TABLEAUX SIMPLES
\ ════════════════════════════════════

\ Créer un tableau de 10 entiers
create mon-tableau   10 cells allot

\ Écrire
42 mon-tableau 0 cells + !     \ mon-tableau[0] = 42
17 mon-tableau 3 cells + !     \ mon-tableau[3] = 17

\ Lire
mon-tableau 0 cells + @ .      \ → 42
mon-tableau 3 cells + @ .      \ → 17

\ Plus pratique avec un mot
: arr@   \ ( array index -- value )
  cells + @ ;

: arr!   \ ( value array index -- )
  cells + ! ;

42 mon-tableau 0 arr!
mon-tableau 0 arr@ .     \ → 42

\ ════════════════════════════════════
\ RÉCURSIVITÉ
\ ════════════════════════════════════

: factorielle   \ ( n -- n! )
  dup 1 <= if drop 1 exit then
  dup 1 - recurse *
;

5 factorielle .    \ → 120
10 factorielle .   \ → 3628800

\ ════════════════════════════════════
\ CHAÎNES DE CARACTÈRES
\ ════════════════════════════════════

\ s" texte" donne ( addr len )
s" Bonjour" { ba bl -- }

\ Afficher caractère par caractère
ba bl 0 do
  ba i + @ emit
loop
cr

\ Chercher un caractère
: trouve?   \ ( addr len char -- flag )
  { ta tl ch -- }
  tl 0 do
    ta i + @ ch = if true exit then
  loop
  false
;

s" EponaOS" 65 trouve? .   \ cherche 'A' → 0
s" EponaOS" 79 trouve? .   \ cherche 'O' → 1
```

---

## Ton prochain projet — Un vrai jeu

```forth
\ ════════════════════════════════════
\ PONG BARE-METAL EN FORTH
\ Exercice complet pour pratiquer
\ ════════════════════════════════════

\ Variables du jeu
variable BALL-X
variable BALL-Y
variable BALL-DX
variable BALL-DY
variable PAD1-Y     \ raquette gauche
variable PAD2-Y     \ raquette droite
variable SCORE1
variable SCORE2

\ Constantes
fb-size { SCREEN-W SCREEN-H -- }
SCREEN-W 2/ constant CENTER-X
SCREEN-H 2/ constant CENTER-Y
80 constant PAD-H
8  constant PAD-W
8  constant BALL-SZ
20 constant PAD-SPEED

: pong-init
  CENTER-X BALL-X !
  CENTER-Y BALL-Y !
  4 BALL-DX !
  3 BALL-DY !
  CENTER-Y PAD-H 2/ - PAD1-Y !
  CENTER-Y PAD-H 2/ - PAD2-Y !
  0 SCORE1 !
  0 SCORE2 !
;

: pong-draw
  \ Fond
  0x000000 effacer

  \ Ligne centrale
  CENTER-X 0 do
    CENTER-X SCREEN-H i - 1 1 0x444444 rect
  4 +loop

  \ Raquettes
  10 PAD1-Y @ PAD-W PAD-H 0x00FF00 rect
  SCREEN-W PAD-W - 10 - PAD2-Y @ PAD-W PAD-H 0x0000FF rect

  \ Balle
  BALL-X @ BALL-Y @ BALL-SZ BALL-SZ 0xFFFFFF rect

  \ Scores
  10 10 SCORE1 @ 48 + 0xFFFFFF FONT-MD fb-text
  SCREEN-W 20 - 10 SCORE2 @ 48 + 0xFFFFFF FONT-MD fb-text

  fb-swap
;

: pong-move
  \ Déplacer la balle
  BALL-DX @ BALL-X +!
  BALL-DY @ BALL-Y +!

  \ Rebonds haut/bas
  BALL-Y @ SCREEN-H TASKBAR-H - BALL-SZ - >= if
    BALL-DY @ negate BALL-DY !
  then
  BALL-Y @ 0 <= if
    BALL-DY @ negate BALL-DY !
  then

  \ Collision raquette gauche
  BALL-X @ 10 PAD-W + <= if
    BALL-Y @ PAD1-Y @ >= BALL-Y @ PAD1-Y @ PAD-H + <= and if
      BALL-DX @ negate BALL-DX !
      440 50 hda-beep
    then
  then

  \ Collision raquette droite
  BALL-X @ SCREEN-W PAD-W - 20 - >= if
    BALL-Y @ PAD2-Y @ >= BALL-Y @ PAD2-Y @ PAD-H + <= and if
      BALL-DX @ negate BALL-DX !
      440 50 hda-beep
    then
  then

  \ Point marqué
  BALL-X @ 0 < if
    1 SCORE2 +!
    pong-init
  then
  BALL-X @ SCREEN-W > if
    1 SCORE1 +!
    pong-init
  then
;

: pong-input
  \ Raquette gauche : Z/S
  107 kb-readchar over = if   \ Z
    PAD1-Y @ PAD-SPEED - 0 max PAD1-Y !
  then
  115 kb-readchar over = if   \ S
    PAD1-Y @ PAD-SPEED + SCREEN-H PAD-H - min PAD1-Y !
  then
  drop

  \ Raquette droite : Up/Down (via touche?)
  touche? case
    38 of PAD2-Y @ PAD-SPEED - 0 max PAD2-Y ! endof  \ ↑
    40 of PAD2-Y @ PAD-SPEED + SCREEN-H PAD-H - min PAD2-Y ! endof  \ ↓
    27 of true exit endof   \ ESC = quitter
  endcase
  false
;

: pong
  pong-init
  begin
    pong-draw
    pong-move
    pong-input
    16 ms
  until
;

pong
```

---

## La progression naturelle

```
SEMAINE 1 — Tu comprends la pile
  3 4 + .  ✓
  dup drop swap over rot ✓
  if then else ✓

SEMAINE 2 — Tu écris des mots
  : double  2 * ; ✓
  variable x ✓
  do loop begin until ✓

SEMAINE 3 — Tu fais des trucs graphiques
  effacer rect fb-text fb-swap ✓
  Animation simple ✓
  Lecture clavier/souris ✓

SEMAINE 4 — Tu fais de vrais jeux
  Pong ✓
  Snake (déjà dans le bureau !) ✓
  Platformer basique ✓

MOIS 2 — Tu écris des drivers
  pci-scan pci-dev ✓
  mmio@ mmio! ✓
  Ton premier driver réseau ✓

MOIS 3 — Tu contribues à EponaOS
  Tu soumets tes apps au store ✓
  Tu aides d'autres à apprendre ✓
  Tu deviens reviewer ✓
```

Le secret c'est que **Forth est petit mais profond**. Une fois que tu as compris la pile et les mots, tu peux tout faire. Et le fait que tu testes directement sur **ton propre OS bare-metal** — c'est la meilleure façon d'apprendre qui existe. 🚀


# 🔗 Pages liées

- [Architecture du système](System-Architecture.md)  
- [Cours interactif x86](Cours-x86.md)  
- [Dashboards éducatifs](Dashboards.md)  
- [Industrie & embarqué](Industrie.md)

---

Fin de la page **Langage-Forth.md**.
```

---