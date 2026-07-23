# `GUIDE.md`

# EPONA OS 2.0 — EponaForth

EponaForth est un interpréteur et compilateur Forth intégré à **Epona OS 2.0**. Il fournit une interface Forth proche de l’ANS Forth, enrichie par des fonctionnalités spécifiques au système d’exploitation :

- accès matériel bas niveau ;
- framebuffer, canvas et GPU ;
- clavier, souris et tactile ;
- USB et USB HID ;
- stockage NVMe, AHCI, USB Mass Storage et FAT32 ;
- réseau TCP/IP, UDP, DNS, DHCP et HTTP ;
- multitâche préemptif ;
- exceptions ;
- variables, valeurs, mots différés et mots définissants ;
- vocabulaires ;
- variables locales ;
- débogueur ;
- compilateur JIT x86_64 ;
- signatures cryptographiques du code JIT ;
- mode sandbox.

---

## Table des matières

1. [Présentation](#présentation)
2. [Modèle d’exécution](#modèle-dexécution)
3. [Lancer du code Forth](#lancer-du-code-forth)
4. [Syntaxe générale](#syntaxe-générale)
5. [Pile de données](#pile-de-données)
6. [Types et valeurs](#types-et-valeurs)
7. [Définir des mots](#définir-des-mots)
8. [Contrôle d’exécution](#contrôle-dexécution)
9. [Arithmétique](#arithmétique)
10. [Mémoire](#mémoire)
11. [Chaînes de caractères](#chaînes-de-caractères)
12. [Entrées/sorties](#entréessorties)
13. [Canvas et framebuffer](#canvas-et-framebuffer)
14. [Widgets](#widgets)
15. [Fichiers et stockage](#fichiers-et-stockage)
16. [USB](#usb)
17. [Réseau](#réseau)
18. [GPU](#gpu)
19. [Audio](#audio)
20. [Clavier, souris et tactile](#clavier-souris-et-tactile)
21. [Variables, VALUES et DEFER](#variables-values-et-defer)
22. [Exceptions](#exceptions)
23. [Vocabulaires](#vocabulaires)
24. [Variables locales](#variables-locales)
25. [Multitâche](#multitâche)
26. [Débogueur](#débogueur)
27. [Sécurité et sandbox](#sécurité-et-sandbox)
28. [Compilateur JIT](#compilateur-jit)
29. [Sérialisation et signature JIT](#sérialisation-et-signature-jit)
30. [Référence des primitives](#référence-des-primitives)

---

# Présentation

EponaForth utilise un modèle d’exécution à pile.

Exemple :

```forth
2 3 +
.
```

Résultat :

```text
5
```

Les nombres `2` et `3` sont déposés sur la pile. Le mot `+` les retire, effectue l’addition, puis remet le résultat sur la pile. Le mot `.` affiche ensuite le sommet de pile.

Une définition Forth commence par `:` et se termine par `;` :

```forth
: carré ( n -- n² )
    dup *
;
```

Utilisation :

```forth
5 carré .
```

Résultat :

```text
25
```

---

# Modèle d’exécution

EponaForth possède principalement :

- une pile de données ;
- une pile de retour ;
- une pile dédiée aux boucles ;
- un dictionnaire de mots ;
- une mémoire Forth ;
- une mémoire octet séparée ;
- un pool de chaînes ;
- un compilateur d’opérations intermédiaires ;
- un moteur JIT optionnel.

## Dictionnaire

Chaque mot du dictionnaire contient notamment :

- son nom ;
- son index ;
- son type ;
- ses opérations compilées ;
- son index de primitive éventuel ;
- son vocabulaire ;
- ses données associées ;
- ses opérations `does>` éventuelles.

Un mot peut être :

1. une primitive Rust ;
2. un mot Forth compilé ;
3. une constante ;
4. une variable ;
5. une valeur ;
6. un mot différé ;
7. un mot définissant.

## Primitives et mots Forth

Une primitive est implémentée directement en Rust et identifiée par un index numérique.

Exemple :

```forth
3 4 +
```

Le mot `+` est une primitive. Lorsqu’il est exécuté, EponaForth appelle la primitive correspondant à l’index `0`.

Un mot utilisateur est généralement compilé sous forme d’une séquence d’opérations `Op`.

---

# Lancer du code Forth

Le mot d’entrée principal utilisé par le système est :

```forth
principal
```

Exemple :

```forth
: principal
    ." Bonjour depuis EponaForth" cr
;
```

Le moteur cherche le mot `principal`, puis l’exécute.

Si `principal` n’existe pas, l’exécution échoue avec une erreur.

---

# Syntaxe générale

## Commentaires sur une ligne

Le caractère `\` commence un commentaire jusqu’à la fin de la ligne :

```forth
10 20 + . \ Affiche 30
```

## Commentaires entre parenthèses

```forth
( Ceci est un commentaire )
```

Les commentaires peuvent contenir plusieurs tokens :

```forth
( Cette définition additionne deux nombres )
: somme ( a b -- résultat )
    +
;
```

Les commentaires imbriqués sont pris en charge :

```forth
( commentaire externe ( commentaire interne ) fin )
```

## Noms insensibles à la casse

Les noms de mots sont comparés sans tenir compte de la casse :

```forth
DUP
dup
DuP
```

Ces trois formes désignent le même mot.

Les noms sont toutefois généralement stockés en minuscules lors de la compilation des nouveaux mots.

---

# Pile de données

La pile de données contient les valeurs manipulées par les mots Forth.

## Notation des piles

Les signatures sont écrites sous la forme :

```text
( avant -- après )
```

Exemple :

```text
+ ( a b -- a+b )
```

Le sommet de pile se trouve à droite.

Avant :

```text
a b
```

Après `+` :

```text
a+b
```

## Afficher la pile

```forth
.s
```

Exemple :

```forth
10 20 30 .s
```

Affichage conceptuel :

```text
<3> 10 20 30
```

Le mot `.s` ne détruit pas la pile.

## Profondeur de pile

```forth
depth ( -- n )
```

Exemple :

```forth
1 2 3 depth .
```

Résultat :

```text
3
```

## Débordement

La pile de données possède une capacité maximale configurée par le moteur :

```rust
const MAX_STACK: usize = 4096;
```

Un dépassement de cette limite provoque une erreur d’exécution.

---

# Constantes numériques

Les nombres sont représentés en `i64`.

## Base décimale

```forth
42
-12
+7
```

## Hexadécimal

```forth
0xFF
0x1000
```

## Binaire

```forth
0b1010
```

## Base courante

La base par défaut est la base 10.

```forth
hex
FF .
decimal
255 .
```

Primitives :

```text
hex     ( -- ) fixe la base à 16
decimal ( -- ) fixe la base à 10
```

---

# Définir des mots

## Définition simple

```forth
: double ( n -- 2n )
    2 *
;
```

Utilisation :

```forth
21 double .
```

Résultat :

```text
42
```

## Redéfinition

Si un mot existe déjà, sa définition est remplacée par la nouvelle définition.

```forth
: saluer
    ." Bonjour"
;

: saluer
    ." Bonjour depuis la nouvelle définition"
;
```

## Mot vide

```forth
: rien
;
```

## Mot immédiat

Le mot `immediate` marque le dernier mot défini comme immédiat :

```forth
: afficher-compile ." compilé" ; immediate
```

Un mot immédiat est exécuté pendant la compilation au lieu d’être simplement compilé.

## Exécution d’une définition

```forth
: afficher
    ." Texte"
    cr
;

afficher
```

---

# Littéraux et caractères

## Booléens

EponaForth utilise la convention Forth suivante :

```forth
true  \ pousse -1
false \ pousse 0
```

Exemple :

```forth
true .
false .
```

## Espace et tabulation

```forth
bl   ( -- 32 )
tab  ( -- 9 )
```

## Caractère

```forth
char A
emit
```

Le mot `char` pousse le code du premier caractère du token suivant.

```forth
char A emit
```

Le mot `[char]` est utilisé lors de la compilation :

```forth
: lettre-a [char] A ;
```

---

# Contrôle d’exécution

## Condition `IF ELSE THEN`

```forth
: signe ( n -- )
    dup 0< if
        ." négatif"
    else
        ." positif ou nul"
    then
    drop
;
```

Les mots de contrôle disponibles sont :

```text
if
else
then
```

## Condition interprétée

En mode interprété, `if`, `else` et `then` permettent de sauter des tokens directement :

```forth
true if
    ." exécuté"
then
```

## Boucle `BEGIN UNTIL`

```forth
: attendre-zero ( -- )
    begin
        touche?
    until
;
```

La boucle recommence tant que la valeur de contrôle est fausse (`0`).

Signature conceptuelle :

```text
BEGIN ... flag UNTIL
```

## Boucle `BEGIN AGAIN`

```forth
: boucle-infinie
    begin
        touche?
        drop
    again
;
```

Cette forme ne possède pas de condition de sortie. Il est généralement nécessaire d’utiliser `exit`, `stop` ou une interruption externe.

## Boucle `BEGIN WHILE REPEAT`

```forth
: compter ( n -- )
    begin
        dup 0>
    while
        dup .
        1-
    repeat
    drop
;
```

## Boucle `DO LOOP`

```forth
: compter-10 ( -- )
    10 0 do
        i .
    loop
;
```

La convention utilisée est :

```text
limite début DO ... LOOP
```

Dans l’exemple :

```forth
10 0 do
```

- limite = `10` ;
- index initial = `0`.

Le mot `i` lit l’index courant :

```forth
i ( -- index )
```

## Boucle `?DO`

`?do` ne rentre pas dans la boucle si l’index initial est égal à la limite :

```forth
: afficher-si-non-vide ( début limite -- )
    ?do
        i .
    loop
;
```

## Boucle `+LOOP`

```forth
: compter-deux ( -- )
    10 0 do
        i .
        2
    +loop
;
```

Le pas est récupéré sur la pile au moment de `+loop`.

## `LEAVE`

```forth
: recherche ( -- )
    100 0 do
        i touche? =
        if
            leave
        then
    loop
;
```

`leave` quitte la boucle courante.

## Récursion

```forth
: factorielle ( n -- n! )
    dup 1 <= if
        drop 1
    else
        dup 1- factorielle *
    then
;
```

EponaForth fournit également le mot de compilation :

```forth
recurse
```

Exemple :

```forth
: factorielle ( n -- n! )
    dup 1 <= if
        drop 1
    else
        dup 1- recurse *
    then
;
```

---

# Opérations arithmétiques

## Opérations de base

| Mot | Signature | Description |
|---|---|---|
| `+` | `( a b -- a+b )` | Addition |
| `-` | `( a b -- a-b )` | Soustraction |
| `*` | `( a b -- a*b )` | Multiplication |
| `/` | `( a b -- a/b )` | Division |
| `mod` | `( a b -- a mod b )` | Reste |
| `/mod` | `( a b -- reste quotient )` | Division et reste |
| `*/` | `( n1 n2 n3 -- n1*n2/n3 )` | Multiplication puis division |

Une division par zéro produit `0` pour les primitives de base `/`, `mod` et `*/`.

## Incréments

| Mot | Description |
|---|---|
| `1+` | Ajoute 1 |
| `1-` | Soustrait 1 |
| `2+` | Ajoute 2 |
| `2-` | Soustrait 2 |
| `2*` | Multiplie par 2 |
| `2/` | Divise par 2 |

## Signe et bornes

| Mot | Description |
|---|---|
| `abs` | Valeur absolue |
| `negate` | Négation |
| `min` | Minimum |
| `max` | Maximum |

## Comparaisons

Les comparaisons renvoient `-1` pour vrai et `0` pour faux dans le fonctionnement Forth attendu.

| Mot | Description |
|---|---|
| `=` | Égal |
| `<>` | Différent |
| `<` | Inférieur |
| `>` | Supérieur |
| `<=` | Inférieur ou égal |
| `>=` | Supérieur ou égal |
| `0=` | Égal à zéro |
| `0<>` | Différent de zéro |
| `0<` | Inférieur à zéro |
| `0>` | Supérieur à zéro |

## Opérations binaires

| Mot | Description |
|---|---|
| `and` | ET binaire |
| `or` | OU binaire |
| `xor` | OU exclusif |
| `invert` | Inversion bit à bit |
| `lshift` | Décalage à gauche |
| `rshift` | Décalage à droite |

---

# Manipulation de pile

| Mot | Signature | Description |
|---|---|---|
| `dup` | `( a -- a a )` | Duplique le sommet |
| `drop` | `( a -- )` | Supprime le sommet |
| `swap` | `( a b -- b a )` | Échange deux valeurs |
| `over` | `( a b -- a b a )` | Copie l’avant-dernier élément |
| `rot` | `( a b c -- b c a )` | Rotation de trois valeurs |
| `-rot` | Rotation inverse | Rotation inverse |
| `nip` | `( a b -- b )` | Supprime l’avant-dernier |
| `tuck` | `( a b -- b a b )` | Copie le sommet sous l’avant-dernier |
| `?dup` | `( 0 -- 0 )` | Ne duplique pas zéro |
| `pick` | `( ... n -- ... valeur )` | Copie le n-ième élément |

## Paires

| Mot | Description |
|---|---|
| `2dup` | Duplique deux valeurs |
| `2drop` | Supprime deux valeurs |
| `2swap` | Échange deux paires |
| `2over` | Copie la deuxième paire |

---

# Return stack

La pile de retour est distincte de la pile de données et de la pile de boucles.

| Mot | Signature | Description |
|---|---|---|
| `>r` | `( n -- ) ( R: -- n )` | Déplace vers la pile de retour |
| `r>` | `( -- n ) ( R: n -- )` | Récupère depuis la pile de retour |
| `r@` | `( -- n )` | Lit le sommet de la pile de retour |
| `2>r` | `( n1 n2 -- )` | Déplace deux valeurs vers la pile de retour |
| `2r>` | `( -- n1 n2 )` | Récupère deux valeurs |

Les mots `i` et `j` utilisent une pile de boucles séparée. Les opérations `>r` et `r>` ne corrompent donc pas les indices des boucles `do`.

---

# Mémoire Forth

La mémoire principale est un tableau de cellules `i64`.

```rust
pub const MAX_MEM: usize = 4096;
```

Chaque cellule occupe 8 octets dans le modèle Forth.

## Lecture et écriture

| Mot | Signature | Description |
|---|---|---|
| `@` | `( addr -- value )` | Lit une cellule |
| `!` | `( value addr -- )` | Écrit une cellule |
| `+!` | `( n addr -- )` | Ajoute à une cellule |
| `c@` | `( addr -- byte )` | Lecture MMIO 8 bits |
| `c!` | `( byte addr -- )` | Écriture MMIO 8 bits |
| `w@` | `( addr -- word )` | Lecture MMIO 16 bits |
| `w!` | `( word addr -- )` | Écriture MMIO 16 bits |
| `l@` | `( addr -- long )` | Lecture MMIO 32 bits |
| `l!` | `( long addr -- )` | Écriture MMIO 32 bits |

> `@` et `!` utilisent la mémoire Forth contrôlée par la sandbox. Les mots `c@`, `c!`, `w@`, `w!`, `l@` et `l!` correspondent à des accès matériels MMIO.

## Adresse HERE

```forth
here ( -- addr )
```

`here` renvoie l’adresse courante de compilation ou d’allocation.

```forth
here .
```

## Réserver de la mémoire

```forth
10 allot
```

Le mot `allot` avance le pointeur `here`.

## Compiler une cellule

```forth
123 ,
```

Le mot `,` écrit une cellule à l’adresse `here`, puis avance `here`.

## Compiler un octet

```forth
65 c,
```

Le mot `c,` écrit un octet à l’adresse `here`.

## Alignement

| Mot | Description |
|---|---|
| `cell` | Renvoie `8` |
| `cell+` | Ajoute 8 à une adresse |
| `cells` | Multiplie par 8 |
| `aligned` | Aligne une adresse sur 8 octets |
| `char+` | Ajoute 1 |
| `chars` | Identité, car un caractère vaut 1 octet |
| `blank` | Remplit une zone avec des espaces |

## Mémoire physique et ports

| Mot | Description |
|---|---|
| `alloc-phys` | Alloue des pages physiques |
| `free-phys` | Libère des pages physiques |
| `phys@` | Lit une adresse physique |
| `phys!` | Écrit une adresse physique |
| `inb` | Lit un port 8 bits |
| `outb` | Écrit un port 8 bits |
| `inw` | Lit un port 16 bits |
| `outw` | Écrit un port 16 bits |
| `inl` | Lit un port 32 bits |
| `outl` | Écrit un port 32 bits |

Ces mots doivent être utilisés avec prudence, car ils peuvent accéder directement au matériel.

---

# Mémoire octet

EponaForth possède une mémoire séparée de 256 Ko destinée aux opérations utilisant des octets, DMA ou buffers réseau.

## Primitives

| Mot | Signature | Description |
|---|---|---|
| `b@` | `( addr -- byte )` | Lit un octet |
| `b!` | `( byte addr -- )` | Écrit un octet |
| `bbase` | `( -- addr )` | Adresse de base logique |
| `bsize` | `( -- size )` | Taille de la mémoire octet |
| `balloc` | `( size -- addr )` | Alloue un buffer |
| `breset` | `( -- )` | Réinitialise l’allocateur |
| `bfill` | `( addr n val -- )` | Remplit une zone |
| `bmove` | `( src dst len -- )` | Copie une zone |
| `b>c` | `( baddr caddr len -- )` | Copie mémoire octet vers mémoire Forth |

Exemple :

```forth
256 balloc constant buffer
buffer 256 0 bfill
```

---

# Chaînes de caractères

## Chaîne affichée immédiatement

```forth
." Bonjour EponaForth"
```

Le texte est envoyé au buffer d’affichage.

## Chaîne déposée sur la pile

```forth
s" Bonjour" type
```

`s"` dépose une adresse et une longueur :

```text
( -- addr len )
```

Exemple :

```forth
s" Bonjour" type
```

## Chaîne comptée

```forth
," Bonjour"
```

Cette forme écrit une chaîne comptée à `here`. Le premier emplacement contient la longueur, suivi des caractères.

## Afficher un caractère

```forth
65 emit
```

## Afficher une chaîne

```forth
s" EponaForth" type
```

Signature :

```text
type ( addr len -- )
```

## Counted strings

```forth
count ( addr -- addr+1 len )
```

## Comparaison

```forth
compare ( addr1 len1 addr2 len2 -- n )
```

Résultat :

- `-1` si la première chaîne est inférieure ;
- `0` si les chaînes sont égales ;
- `1` si la première chaîne est supérieure.

## Recherche

```forth
search ( addr1 len1 addr2 len2 -- addr3 len3 flag )
```

Si la sous-chaîne est trouvée, le mot renvoie la position trouvée, la longueur restante et `-1`.

---

# Entrées/sorties

## Affichage numérique

| Mot | Description |
|---|---|
| `.` | Affiche un entier signé |
| `u.` | Affiche un entier non signé |
| `.s` | Affiche la pile sans la détruire |
| `cr` | Retour à la ligne |
| `space` | Affiche un espace |
| `spaces` | Affiche plusieurs espaces |
| `emit` | Affiche un caractère |
| `type` | Affiche une chaîne |

Exemple :

```forth
." Valeur = " 42 . cr
```

## Clavier système

| Mot | Signature | Description |
|---|---|---|
| `touche` | `( -- char )` | Attend un caractère |
| `touche?` | `( -- char\|0 )` | Lecture non bloquante |
| `kb-readchar` | `( -- char\|0 )` | Lecture clavier USB avec conversion AZERTY |
| `kb-found` | `( -- flag )` | Indique si un clavier USB existe |
| `kb-poll` | `( -- flag )` | Interroge le clavier USB |
| `kb-mods` | `( -- mods )` | Lit les modificateurs |
| `kb-keys` | `( -- k1 ... k6 )` | Lit les six codes HID |
| `kb-read` | `( -- n k1 ... k6 )` | Lit un rapport clavier |
| `hid>azerty` | `( hid mods -- char )` | Convertit un code HID en caractère AZERTY |

## Souris

```forth
souris ( -- x y boutons )
```

La primitive renvoie :

1. position X ;
2. position Y ;
3. état des boutons.

Autres mots :

```forth
souris?    ( -- flag )
xhci-souris ( -- dx dy boutons )
xhci-souris? ( -- flag )
set-cursor ( x y -- )
set-buttons ( boutons -- )
mouse-auto ( flag -- )
```

## Temporisation

```forth
100 attendre
```

Alias :

```forth
100 ms
```

---

# Canvas et framebuffer

EponaForth possède un canvas hors écran initialisé à `400 × 300`.

## Couleur

```forth
couleur ( r g b -- color )
```

Exemple :

```forth
255 0 0 couleur
```

Produit une couleur rouge.

## Canvas Forth

| Mot | Signature | Description |
|---|---|---|
| `pixel` | `( x y color -- )` | Dessine un pixel |
| `rect` | `( x y w h color -- )` | Rectangle plein |
| `ligne` | `( x1 y1 x2 y2 color -- )` | Ligne |
| `effacer` | `( color -- )` | Efface le canvas |
| `fb-text` | `( x y addr len color scale -- )` | Dessine du texte |
| `rect-outline` | `( x y w h color -- )` | Rectangle vide |
| `canvas-resize` | `( w h -- )` | Redimensionne le canvas |
| `fb-size` | `( -- w h )` | Taille du framebuffer |
| `fb-swap` | `( -- )` | Copie le canvas vers l’écran |
| `fb:blit` | `( sx sy w h dx dy -- )` | Copie une zone framebuffer |

Exemple :

```forth
: dessin
    0 effacer
    10 10 100 50 0xFF0000 rect
    0 0 399 299 0xFFFFFF ligne
    fb-swap
;
```

## Mode plein écran Forth

```forth
s" mon-bureau" fullscreen-mode
```

Le mot indiqué est exécuté à chaque frame.

Le mot reçoit généralement :

```text
( 0 0 largeur hauteur -- )
```

Désactivation :

```forth
fullscreen-off
```

Exemple :

```forth
: mon-bureau ( x y w h -- )
    drop drop drop drop
    0 effacer
    20 20 200 100 0x202060 rect
    fb-swap
;

s" mon-bureau" fullscreen-mode
```

---

# Widgets

Les widgets sont stockés dans le VM et dessinés par `widgets-draw`.

## Bouton

Forme compilée :

```forth
100 40 20 20 button-push "OK" callback
```

Un bouton possède :

- une position ;
- une largeur et une hauteur ;
- un label ;
- un mot callback optionnel.

## Textfield

```forth
10 10 200 24 textfield:
```

Signature :

```text
textfield: ( x y w h -- )
```

## Liste

```forth
10 50 300 150 list:
```

Ajouter un élément :

```forth
s" Premier élément" list-add
```

## Gestion des widgets

```forth
widgets-draw   ( wx wy ww wh -- )
widgets-clear  ( -- )
```

La souris peut être transmise à :

```rust
widgets_handle_mouse(...)
```

Les callbacks des boutons sont recherchés dans le dictionnaire Forth.

---

# Date et temps matériel

```forth
get-time
```

Renvoie :

```text
( -- sec min hour day month year )
```

Régler l’heure :

```forth
year month day hour minute second set-time
```

Autres primitives :

```forth
ticks ( -- ms )
rdtsc ( -- tsc )
stall
stall-us
```

---

# Contrôle système

| Mot | Description |
|---|---|
| `reboot` | Redémarre le système |
| `poweroff` | Éteint le système |
| `cpuid` | Exécute CPUID |
| `mem-map` | Renvoie mémoire totale et mémoire libre |
| `heap-used` | Renvoie les octets alloués sur le heap |
| `beep` | Produit un bip via le haut-parleur PC |

---

# Référence rapide des primitives

Les primitives sont identifiées par un index interne. Les indices actuellement utilisés vont de `0` à `379`, avec quelques espaces entre les groupes.

## Groupe pile et arithmétique

```text
0   +
1   -
2   *
3   /
4   mod
5   dup
6   drop
7   swap
8   over
9   rot
10  @
11  !
12  pixel
13  rect
14  ligne
15  effacer
16  couleur
17  touche
18  touche?
19  souris
20  attendre
21  hasard
22  .
35  cr
36  pile
37  =
38  -rot
39  nip
40  tuck
41  2dup
42  2drop
43  2swap
44  2over
45  ?dup
46  pick
47  1+
48  1-
49  2+
50  2-
51  2*
52  2/
53  abs
54  negate
55  min
56  max
57  /mod
58  <>
59  <
60  >
61  <=
62  >=
63  0=
64  0<>
65  0<
66  0>
67  and
68  or
69  xor
70  invert
71  lshift
72  rshift
```

## Group compilateur

```text
100 state
101 ]
102 execute
103 find
104 literal
```

## Groupe matériel

```text
105 alloc-phys
106 free-phys
107 stall
108 stall-us
109 irq-handler
110 phys@
111 phys!
112 init-idt
113 +!
114 i
115 j
116 >r
117 r>
118 r@
119 type
```

## Groupe système et périphériques

```text
120 mem-map
121 fb-size
122 fb-swap
123 rdtsc
124 get-time
125 set-time
126 pci-scan
127 pci-dev
128 pci-name
129 msr@
130 msr!
131 i2c-read
132 usb-scan
133 smbios-entry
134 smbios-info
135 acpi-rsdp
136 acpi-find
137 acpi-hdr
138 acpi-tables
139 pci-bar
140 cfg-tables
141 apic-base
142 ioapic-read
143 ioapic-write
144 get-var
145 set-var
146 newedit
147 sys:unregister
148 heap-used
149 depth
150 .s
151 forget
152 cell+
153 cells
154 aligned
155 char+
156 chars
157 beep
158 move
159 erase
160 task
161 stop
162 tasks
163 step
164 trace
165 .ops
166 widgets-draw
167 textfield:
168 list:
169 list-add
170 widgets-clear
```

## Stockage et multimédia

```text
171 nvme:init
172 nvme:read
173 nvme:write
174 nvme:lba-size
175 nvme:total-lbas
176 nvme:capacity
177 nvme:info
178 ahci:init
179 ahci:drives
180 xhci-init
181 xhci-souris
182 xhci-souris?
183 usb:init
184 usb:devices
185 usb:control
186 usb:read
187 usb:write
188 fb:blit
189 hda-init
190 hda-play
191 hda-stop
192 hda-volume
193 hda-info
194 hda-beep
195 hda-status
196 ahci:read
197 ahci:write
198 ahci:info
199 throw
```

## Réseau

```text
200 net:init
201 net:send
202 net:recv
203 net:mac
204 net:status
205 net:info
206 net:cards
207 net:firmware
208 usb:bulk-read
209 usb:bulk-write
210 net:ip!
211 net:ip@
212 net:mask!
213 net:gw!
214 net:ping
215 net:udp-send
216 net:udp-recv
217 net:arp
218 net:dhcp
219 net:poll
220 net:tcp-connect
221 net:tcp-send
222 net:tcp-recv
223 net:tcp-close
224 net:dns
225 net:dns!
226 net:stack-info
```

## GPU, FAT et sécurité

```text
230 gpu:init
231 gpu:info
232 gpu:modeset
233 gpu:fill
234 gpu:blit
235 gpu:flip
236 gpu:vsync
237 gpu:fb-addr
238 gpu:fb-stride
239 gpu:cursor
240 gpu:accel?
241 gpu:resolution
242 gpu:outputs
243 gpu:select-output
244 gpu:output-enable
245 gpu:output-flip
246 gpu:output-fb
247 gpu:output-info
248 gpu:output-edid
249 gpu:output-disable
250 usb:msd-probe
251 usb:msd-info
252 usb:msd-read
253 usb:msd-write
254 fat:info
255 fat:root-clus
256 fat:cluster-lba
257 fat:read-entry
258 fat:write-entry
259 fat:read-cluster
260 fat:write-cluster
261 fat:alloc-cluster
262 fat:alloc-chain
263 fat:free-chain
264 fat:dir-entries
265 fat:eoc?
266 mem-bounds
267 file-allow
268 file-revoke-all
269 net-allow
270 net-revoke
```

## I2C, GPU avancé et ANS

```text
271 usb:config-ep
272 usb:stop-ep
273 usb:reset-ep
274 i2c:status
275 i2c:read
276 i2c:gesture
277 i2c:cal-set
278 i2c:cal-get
279 i2c:contacts
280 gpu:line
281 gpu:blend
282 gpu:text
283 gpu:cursor-set
284 net:http-get
290 count
291 compare
292 search
300 restore-marker
310 critical-begin
311 critical-end
312 */
313 cell
314 blank
315 c,
316 ,
317 >body
318 evaluate
319 fm/mod
320 sm/rem
321 um*
322 um/mod
```

## Source, vocabulaires, JIT et mémoire octet

```text
323 fullscreen-mode
324 fullscreen-off
325 canvas-resize
326 fb-text
327 rect-outline
328 source
329 parse-name
330 parse
331 refill
332 >in
333 vocabulary
334 also
335 only
336 forth
337 definitions
338 set-search-order
339 jit-prof
340 jit-prof-reset
341 jit-prof-on
342 jit-prof-off
343 jit-off
344 jit-on
345 bt
346 bt-on
347 bt-off
348 b@
349 b!
350 bbase
351 bsize
352 balloc
353 breset
354 bfill
355 bmove
356 b>c
357 max-instr
358 set-max-instr
359 jit-reset
360 device-id
361 jit-verify
362 jit-sign
363 jit-mode
364 security-info
365 kb-found
366 kb-poll
367 kb-mods
368 kb-keys
369 kb-read
370 hid>azerty
371 kb-readchar
372 set-cursor
373 mouse-auto
374 set-buttons
375 usb:list
376 usb:save
377 ²
378 2>r
379 2r>
```

---

# État du guide

Cette première version documente :

- l’architecture générale ;
- la syntaxe de base ;
- les piles ;
- l’arithmétique ;
- les structures de contrôle ;
- la mémoire ;
- les chaînes ;
- le canvas ;
- les widgets ;
- les entrées/sorties ;
- la référence indexée des primitives.

Les sections suivantes à détailler dans `GUIDE.md` sont notamment :

- exemples complets de programmes ;
- API complète de chaque primitive avec exemples ;
- accès PCI, ACPI et SMBIOS ;
- USB HID détaillé ;
- FAT32 et VFS ;
- réseau TCP/IP ;
- système de sécurité ;
- fonctionnement interne du JIT ;
- format binaire signé `EPJT` ;
- guide de création de drivers Forth ;
- guide de création d’applications graphiques.