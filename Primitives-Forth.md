# 📖 EponaOS Forth — Référence Complète des Primitives

> **Convention de pile** : `( avant -- après )` · `R:( avant -- après )` pour la pile de retour
> **Flags** : `1` = vrai, `0` = faux (sauf `invert` qui est bitwise)
> **Base** : les nombres s'affichent selon la base courante (`decimal` = 10, `hex` = 16)

---

## Table des matières

1. [Arithmétique (0-4, 47-57, 312, 377)](#1-arithmétique)
2. [Manipulation de pile (5-9, 38-46, 149-150, 378-380)](#2-manipulation-de-pile)
3. [Mémoire cellules (10-11, 95, 113, 152-156, 158-159, 266, 313-316)](#3-mémoire-cellules)
4. [Mémoire octets / MMIO (73-80)](#4-mémoire-octets--mmio)
5. [Mémoire u8 séparée (348-356)](#5-mémoire-u8-séparée-byte-memory)
6. [Gestion pages physiques (105-106, 381-387)](#6-gestion-pages-physiques)
7. [Affichage texte (22, 35, 81-86, 119)](#7-affichage-texte)
8. [Canvas / Graphiques (12-16, 28-31, 122, 325-327)](#8-canvas--graphiques)
9. [Plein écran (121, 323-324)](#9-plein-écran)
10. [Entrées clavier / souris (17-20, 32)](#10-entrées-clavier--souris)
11. [Clavier USB HID (365-374)](#11-clavier-usb-hid)
12. [Comparaisons (37, 58-66)](#12-comparaisons)
13. [Logique binaire (67-72)](#13-logique-binaire)
14. [Pile de retour (116-118, 378-380)](#14-pile-de-retour)
15. [Boucles DO/LOOP (114-115)](#15-boucles-doloop)
16. [Compilateur / Dictionnaire (100-104, 148, 151, 290-292, 317-318)](#16-compilateur--dictionnaire)
17. [Valeurs, Defer, Synonymes](#17-valeurs-defer-synonymes)
18. [Variables locales { }](#18-variables-locales)
19. [Exceptions try/catch/throw (199)](#19-exceptions)
20. [Vocabulaires (333-338)](#20-vocabulaires)
21. [Source / Parsing ANS (328-332)](#21-source--parsing-ans)
22. [I/O ports (87-92)](#22-io-ports)
23. [PCI (93-94, 126-128, 139)](#23-pci)
24. [MMIO / I2C (23-25, 33-34, 131, 274-279)](#24-mmio--i2c)
25. [MSR / APIC / IOAPIC (129-130, 141-143)](#25-msr--apic--ioapic)
26. [ACPI / SMBIOS (133-138)](#26-acpi--smbios)
27. [Configuration UEFI (124-125, 140, 144-145)](#27-configuration-uefi)
28. [Système (21, 96-99, 107-108, 112, 109, 157)](#28-système)
29. [Drivers (26-27, 146-147)](#29-drivers)
30. [USB / xHCI (132, 180-187, 208-209, 271-273, 375-376)](#30-usb--xhci)
31. [USB Mass Storage (250-253)](#31-usb-mass-storage)
32. [NVMe (171-177)](#32-nvme)
33. [AHCI / SATA (178-179, 196-198)](#33-ahci--sata)
34. [Audio HDA (189-195)](#34-audio-hda)
35. [Réseau couche basse (200-207)](#35-réseau-couche-basse)
36. [Pile réseau IP/TCP/UDP (210-226)](#36-pile-réseau-iptcpudp)
37. [HTTP (284)](#37-http)
38. [GPU (230-249)](#38-gpu)
39. [GPU avancé (280-283)](#39-gpu-avancé)
40. [Dessin avancé gfx: (530-554)](#40-dessin-avancé-gfx)
41. [FAT32 (254-265)](#41-fat32)
42. [Fichiers disque (disk:)](#42-fichiers-disque)
43. [Fichiers système (sys:)](#43-fichiers-système)
44. [VFS v2 (420-434)](#44-vfs-v2)
45. [Sécurité / Sandbox (266-270)](#45-sécurité--sandbox)
46. [Widgets (166-170)](#46-widgets)
47. [Multitâche Forth (160-162)](#47-multitâche-forth)
48. [Processus scheduler v2 (410-418)](#48-processus-scheduler-v2)
49. [Window Manager (500-520)](#49-window-manager)
50. [Debug / Trace (163-165, 345-347)](#50-debug--trace)
51. [JIT (339-344, 359-364)](#51-jit)
52. [Synchronisation (310-311)](#52-synchronisation)
53. [Marker / Restore (300)](#53-marker--restore)
54. [Limite instructions (357-358)](#54-limite-instructions)
55. [Arithmétique ANS étendue (319-322)](#55-arithmétique-ans-étendue)
56. [Opcodes internes (non-primitives)](#56-opcodes-internes)
57. [Mots du compilateur (syntaxe)](#57-mots-du-compilateur)

---

## 1. Arithmétique

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `+` | 0 | `( a b -- a+b )` | Addition (wrapping sur 64 bits) |
| `-` | 1 | `( a b -- a-b )` | Soustraction |
| `*` | 2 | `( a b -- a*b )` | Multiplication |
| `/` | 3 | `( a b -- a/b )` | Division entière signée. Retourne 0 si b=0 |
| `mod` | 4 | `( a b -- a%b )` | Modulo. Retourne 0 si b=0 |
| `1+` | 47 | `( n -- n+1 )` | Incrémente |
| `1-` | 48 | `( n -- n-1 )` | Décrémente |
| `2+` | 49 | `( n -- n+2 )` | Ajoute 2 |
| `2-` | 50 | `( n -- n-2 )` | Soustrait 2 |
| `2*` | 51 | `( n -- n*2 )` | Multiplie par 2 (shift gauche) |
| `2/` | 52 | `( n -- n/2 )` | Divise par 2 |
| `abs` | 53 | `( n -- \|n\| )` | Valeur absolue |
| `negate` | 54 | `( n -- -n )` | Négation |
| `min` | 55 | `( a b -- min )` | Minimum |
| `max` | 56 | `( a b -- max )` | Maximum |
| `/mod` | 57 | `( a b -- reste quotient )` | Division euclidienne. `0 0` si b=0 |
| `*/` | 312 | `( a b c -- a*b/c )` | Multiply-divide. 0 si c=0 |
| `²` | 377 | `( n -- n² )` | Carré |

```forth
10 3 /mod . .      \ → 3 1  (quotient puis reste)
-7 abs .           \ → 7
5 3 min .          \ → 3
4 ² .              \ → 16
10 3 7 */ .        \ → 4  (10*3/7)
```

---

## 2. Manipulation de pile

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `dup` | 5 | `( a -- a a )` | Duplique le sommet |
| `drop` | 6 | `( a -- )` | Supprime le sommet |
| `swap` | 7 | `( a b -- b a )` | Échange les 2 du sommet |
| `over` | 8 | `( a b -- a b a )` | Copie le second |
| `rot` | 9 | `( a b c -- b c a )` | Rotation 3 éléments |
| `-rot` | 38 | `( a b c -- c a b )` | Rotation inverse |
| `nip` | 39 | `( a b -- b )` | Supprime le second |
| `tuck` | 40 | `( a b -- b a b )` | Insert le sommet sous le second |
| `2dup` | 41 | `( a b -- a b a b )` | Duplique la paire |
| `2drop` | 42 | `( a b -- )` | Supprime 2 éléments |
| `2swap` | 43 | `( a b c d -- c d a b )` | Échange 2 paires |
| `2over` | 44 | `( a b c d -- a b c d a b )` | Copie la seconde paire |
| `?dup` | 45 | `( n -- n n \| 0 )` | Duplique si non-zéro |
| `pick` | 46 | `( xn…x0 n -- xn…x0 xn )` | Copie le n-ième élément |
| `depth` | 149 | `( -- n )` | Profondeur de la pile |
| `.s` | 150 | `( -- )` | Affiche la pile (non destructif) |
| `pile` | 36 | `( -- )` | Affiche la pile (alias debug) |

```forth
1 2 3 .s           \ → <3> 1 2 3
5 ?dup .s          \ → <2> 5 5
0 ?dup .s          \ → <1> 0
3 1 2 rot .s       \ → <3> 1 2 3
```

---

## 3. Mémoire cellules

Chaque cellule = 1 entrée dans `memory[]` (i64, 8 octets logiques). Les accès `@` et `!` sont vérifiés par la sandbox (`mem_low..mem_high`).

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `@` | 10 | `( addr -- val )` | Lit une cellule |
| `!` | 11 | `( val addr -- )` | Écrit une cellule |
| `+!` | 113 | `( n addr -- )` | Ajoute n à la cellule |
| `alloc` | 95 | `( size -- addr\|-1 )` | Alloue size cellules, retourne adresse ou -1 |
| `cell+` | 152 | `( addr -- addr+8 )` | Avance d'une cellule |
| `cells` | 153 | `( n -- n*8 )` | Convertit en octets |
| `aligned` | 154 | `( addr -- addr' )` | Aligne à 8 octets |
| `char+` | 155 | `( addr -- addr+1 )` | Avance d'un caractère |
| `chars` | 156 | `( n -- n )` | Identité (char=1 octet) |
| `move` | 158 | `( src dest u -- )` | Copie u octets (adresses physiques) |
| `erase` | 159 | `( addr u -- )` | Met à zéro u octets (adresse physique) |
| `cell` | 313 | `( -- 8 )` | Taille d'une cellule en octets |
| `blank` | 314 | `( addr len -- )` | Remplit avec espaces (32) |
| `c,` | 315 | `( byte -- )` | Compile un octet à HERE |
| `,` | 316 | `( x -- )` | Compile une cellule à HERE |
| `mem-bounds` | 266 | `( low high -- )` | Fixe les bornes sandbox |
| `heap-used` | 148 | `( -- n )` | Octets heap Rust utilisés |

```forth
variable X
42 X !         \ stocke 42
X @ .          \ → 42
10 X +!        \ ajoute 10
X @ .          \ → 52

here . 100 allot here .  \ alloue 100 cellules
```

---

## 4. Mémoire octets / MMIO

Accès directs aux adresses physiques (MMIO). **⚠️ Dangereux** : bloqués en mode secure.

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `c@` | 73 | `( addr -- byte )` | Lit 1 octet (MMIO) |
| `c!` | 74 | `( byte addr -- )` | Écrit 1 octet |
| `w@` | 75 | `( addr -- u16 )` | Lit 16 bits |
| `w!` | 76 | `( u16 addr -- )` | Écrit 16 bits |
| `l@` | 77 | `( addr -- u32 )` | Lit 32 bits |
| `l!` | 78 | `( u32 addr -- )` | Écrit 32 bits |
| `fill` | 79 | `( addr n byte -- )` | Remplit n octets |
| `cmove` | 80 | `( src dest n -- )` | Copie n octets (gère chevauchement) |

```forth
0xFEE00020 l@ .    \ lit le registre APIC TPR
0xB8000 l@ .       \ lit la mémoire vidéo VGA
```

---

## 5. Mémoire u8 séparée (byte memory)

Zone de 256 Ko séparée de `memory[]`, accessible octet par octet. Idéale pour DMA, buffers réseau, données binaires.

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `b@` | 348 | `( addr -- byte )` | Lit un octet dans byte_mem |
| `b!` | 349 | `( byte addr -- )` | Écrit un octet |
| `bbase` | 350 | `( -- 0 )` | Adresse de base (toujours 0) |
| `bsize` | 351 | `( -- n )` | Taille totale (262144) |
| `balloc` | 352 | `( n -- addr\|-1 )` | Alloue n octets (bump) |
| `breset` | 353 | `( -- )` | Reset l'allocateur à 0 |
| `bfill` | 354 | `( addr n val -- )` | Remplit n octets avec val |
| `bmove` | 355 | `( src dst len -- )` | Copie dans byte_mem |
| `b>c` | 356 | `( baddr caddr len -- )` | Copie byte_mem → memory[] |

```forth
512 balloc constant BUF    \ alloue 512 octets
65 0 BUF + b!              \ écrit 'A' au début
0 BUF + b@ emit            \ → A
BUF 512 0 bfill            \ efface le buffer
```

---

## 6. Gestion pages physiques

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `alloc-phys` | 105 | `( pages -- addr )` | Alloue des pages UEFI (4 Ko chacune) |
| `free-phys` | 106 | `( addr pages -- flag )` | Libère des pages |
| `mem-info` | 381 | `( -- total free used )` | Statistiques pages |
| `page-alloc` | 382 | `( -- addr )` | Alloue 1 page |
| `page-free` | 383 | `( addr -- )` | Libère 1 page |
| `page-allocn` | 384 | `( n -- addr )` | Alloue n pages contiguës |
| `page-freen` | 385 | `( addr n -- )` | Libère n pages |
| `mem-dump` | 386 | `( addr count -- )` | Dump hexadécimal (max 512 octets) |
| `mem-used` | 387 | `( -- bytes )` | Heap Rust utilisée |

```forth
page-alloc dup . cr        \ alloue 1 page, affiche l'adresse
16 over mem-dump            \ dump les 16 premiers octets
page-free                   \ libère
```

---

## 7. Affichage texte

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `.` | 22 | `( n -- )` | Affiche un nombre signé + espace |
| `u.` | 84 | `( u -- )` | Affiche un nombre non-signé + espace |
| `cr` | 35 | `( -- )` | Retour à la ligne |
| `space` | 81 | `( -- )` | Un espace |
| `spaces` | 82 | `( n -- )` | n espaces |
| `emit` | 83 | `( char -- )` | Affiche un caractère |
| `type` | 119 | `( addr len -- )` | Affiche une chaîne depuis memory[] |
| `hex` | 85 | `( -- )` | Passe en base 16 |
| `decimal` | 86 | `( -- )` | Passe en base 10 |

```forth
65 emit                     \ → A
cr ." Bonjour" cr           \ → Bonjour
hex 255 . decimal           \ → 0xFF
10 0 do i . loop cr         \ → 0 1 2 3 4 5 6 7 8 9
```

---

## 8. Canvas / Graphiques

Le canvas est un buffer bitmap interne (par défaut 400×300). Transféré au framebuffer via `fb-swap`.

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `pixel` | 12 | `( x y color -- )` | Dessine un pixel |
| `rect` | 13 | `( x y w h color -- )` | Rectangle plein |
| `ligne` | 14 | `( x1 y1 x2 y2 color -- )` | Ligne Bresenham |
| `effacer` | 15 | `( color -- )` | Efface tout le canvas |
| `couleur` | 16 | `( r g b -- color )` | Compose 0xRRGGBB |
| `fb:pixel` | 28 | `( x y color -- )` | Pixel (alias) |
| `fb:rect` | 29 | `( x y w h color -- )` | Rectangle (alias) |
| `fb:line` | 30 | `( x1 y1 x2 y2 color -- )` | Ligne (alias) |
| `fb:text` | 31 | `( x y char color -- )` | Caractère 8×8 |
| `fb:blit` | 188 | `( sx sy w h dx dy -- )` | Blit zone du framebuffer |
| `fb-swap` | 122 | `( -- )` | Copie canvas → framebuffer matériel |
| `canvas-resize` | 325 | `( w h -- )` | Redimensionne le canvas (max 4096×4096) |
| `fb-text` | 326 | `( x y addr len color scale -- )` | Texte string sur canvas |
| `rect-outline` | 327 | `( x y w h color -- )` | Rectangle vide (contour) |

```forth
0 effacer                            \ écran noir
255 0 0 couleur constant RED
50 50 100 80 RED rect                \ rectangle rouge
10 10 200 150 0xFFFFFF ligne         \ ligne blanche
10 10 s" Hello" 0x00FF00 2 fb-text   \ texte vert x2
fb-swap                              \ affiche tout
```

---

## 9. Plein écran

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `fb-size` | 121 | `( -- w h )` | Taille du framebuffer système |
| `fullscreen-mode` | 323 | `( addr len -- )` | Active le mode plein écran. Le mot nommé est appelé chaque frame |
| `fullscreen-off` | 324 | `( -- )` | Retour au bureau Rust |

```forth
: mon-bureau ( x y w h -- )
  0 effacer
  10 10 s" Mon Desktop" 0xFFFFFF 2 fb-text
  fb-swap
;
fb-size canvas-resize            \ canvas = taille écran
s" mon-bureau" fullscreen-mode   \ lance le mode plein écran
\ ESC pour revenir au bureau
```

---

## 10. Entrées clavier / souris

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `touche` | 17 | `( -- char )` | Attend une touche (**bloquant**). 0 si préempté |
| `touche?` | 18 | `( -- char\|0 )` | Lit une touche (**non-bloquant**). 0 = aucune |
| `souris` | 19 | `( -- x y btn )` | Position et bouton de la souris |
| `attendre` / `ms` | 20 | `( ms -- )` | Pause en millisecondes |
| `souris?` | 32 | `( -- flag )` | 1 si pointeur matériel détecté |

```forth
begin
  touche? dup if
    emit
  else
    drop
  then
  50 ms
again

souris . . .   \ affiche btn y x
```

---

## 11. Clavier USB HID

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `kb-found` | 365 | `( -- flag )` | Clavier USB détecté ? |
| `kb-poll` | 366 | `( -- flag )` | Poll le clavier (nouvelles données ?) |
| `kb-mods` | 367 | `( -- mods )` | Modificateurs (bit 0=LCtrl, 1=LShift, 2=LAlt…) |
| `kb-keys` | 368 | `( -- k1 k2 k3 k4 k5 k6 )` | 6 scancodes HID pressés |
| `kb-read` | 369 | `( -- n k1 k2 k3 k4 k5 k6 )` | n chars + 6 codes AZERTY |
| `hid>azerty` | 370 | `( scancode mods -- char )` | Convertit HID → caractère AZERTY |
| `kb-readchar` | 371 | `( -- char\|0 )` | Lit un caractère AZERTY (non-bloquant) |
| `set-cursor` | 372 | `( x y -- )` | Déplace le curseur du bureau |
| `mouse-auto` | 373 | `( flag -- )` | Active/désactive pilotage souris auto |
| `set-buttons` | 374 | `( btn -- )` | Met à jour les boutons souris (bit 0=gauche, 1=droit) |
| `usb:list` | 375 | `( -- )` | Liste les périphériques USB |
| `usb:save` | 376 | `( -- )` | Sauvegarde rapport USB sur disque |

```forth
kb-found if
  begin
    kb-readchar dup if emit then
    50 ms
  again
then
```

---

## 12. Comparaisons

Retournent `1` (vrai) ou `0` (faux).

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `=` | 37 | `( a b -- flag )` | Égal |
| `<>` | 58 | `( a b -- flag )` | Différent |
| `<` | 59 | `( a b -- flag )` | Inférieur (signé) |
| `>` | 60 | `( a b -- flag )` | Supérieur |
| `<=` | 61 | `( a b -- flag )` | Inférieur ou égal |
| `>=` | 62 | `( a b -- flag )` | Supérieur ou égal |
| `0=` | 63 | `( n -- flag )` | Zéro ? |
| `0<>` | 64 | `( n -- flag )` | Non-zéro ? |
| `0<` | 65 | `( n -- flag )` | Négatif ? |
| `0>` | 66 | `( n -- flag )` | Positif ? |

```forth
5 3 > .     \ → 1
0 0= .      \ → 1
-3 0< .     \ → 1
7 7 = .     \ → 1
```

---

## 13. Logique binaire

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `and` | 67 | `( a b -- a&b )` | ET bit à bit |
| `or` | 68 | `( a b -- a\|b )` | OU bit à bit |
| `xor` | 69 | `( a b -- a^b )` | XOR bit à bit |
| `invert` | 70 | `( n -- ~n )` | NOT bit à bit |
| `lshift` | 71 | `( val n -- val<<n )` | Décalage gauche |
| `rshift` | 72 | `( val n -- val>>n )` | Décalage droit |

```forth
0xFF 0x0F and .    \ → 15
1 8 lshift .       \ → 256
0xFF invert .      \ → -256 (complement à 2)
```

---

## 14. Pile de retour

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `>r` | 116 | `( n -- ) R:( -- n )` | Pousse vers la pile de retour |
| `r>` | 117 | `( -- n ) R:( n -- )` | Récupère depuis la pile de retour |
| `r@` | 118 | `( -- n ) R:( n -- n )` | Copie le sommet (sans retirer) |
| `2>r` | 378 | `( a b -- ) R:( -- a b )` | Pousse 2 valeurs |
| `2r>` | 379 | `( -- a b ) R:( a b -- )` | Récupère 2 valeurs |
| `unloop` | 380 | `( -- )` | Nettoie les paramètres de boucle |

```forth
: temp  10 >r  r@ .  r> . ;
temp   \ → 10 10
```

---

## 15. Boucles DO/LOOP

Les boucles utilisent `loop_rstack` (séparé de `rstack`), ce qui permet d'appeler des mots contenant `>r`/`r>` depuis un DO/LOOP sans corruption.

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `i` | 114 | `( -- idx )` | Index de la boucle courante |
| `j` | 115 | `( -- idx )` | Index de la boucle englobante |

```forth
: table  10 0 do  i 3 * .  loop ;
table   \ → 0 3 6 9 12 15 18 21 24 27

: grid  3 0 do  4 0 do
    i j * 3 .r
  loop cr loop ;
```

> Les mots `do`, `?do`, `loop`, `+loop`, `leave` sont gérés par le compilateur et génèrent les opcodes `Op::Do`, `Op::QDo`, `Op::Loop`, `Op::PlusLoop`, `Op::Leave`.

---

## 16. Compilateur / Dictionnaire

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `state` | 100 | `( -- n )` | 0=interprétation, 1=compilation |
| `]` | 101 | `( -- )` | Passe en mode compilation |
| `execute` | 102 | `( xt -- )` | Exécute le mot d'index xt |
| `find` | 103 | `( addr len -- idx\|-1 )` | Cherche un mot dans le dictionnaire |
| `literal` | 104 | `( n -- )` | **IMMEDIATE** : compile un Push(n) |
| `depth` | 149 | `( -- n )` | Profondeur de la pile |
| `.s` | 150 | `( -- )` | Affiche la pile |
| `forget` | 151 | `( idx -- )` | Tronque le dictionnaire à l'index. 0=reset total |
| `count` | 290 | `( addr -- addr+1 len )` | Counted string → addr len |
| `compare` | 291 | `( a1 u1 a2 u2 -- n )` | Compare 2 chaînes (-1/0/1) |
| `search` | 292 | `( a1 u1 a2 u2 -- a3 u3 flag )` | Cherche une sous-chaîne |
| `>body` | 317 | `( xt -- addr )` | Adresse données d'un mot CREATE |
| `evaluate` | 318 | `( addr len -- )` | Évalue une chaîne comme du Forth |

```forth
' dup execute .s       \ exécute 'dup' via son index
s" 5 3 + ." evaluate   \ → 8

: test 42 ;
' test >body .         \ adresse interne
```

---

## 17. Valeurs, Defer, Synonymes

### VALUE / TO

```forth
42 value ANSWER
ANSWER .              \ → 42
100 to ANSWER
ANSWER .              \ → 100
```

### DEFER / IS

```forth
defer greet
: hello ." Bonjour" cr ;
' hello is greet
greet                  \ → Bonjour
```

### SYNONYM

```forth
synonym afficher .     \ 'afficher' = alias de '.'
42 afficher            \ → 42
```

---

## 18. Variables locales

Syntaxe `{ param1 param2 -- local1 local2 }` dans une définition `:`.

```forth
: hyp { x y -- }
  x x * y y * + ;    \ calcule x²+y²

3 4 hyp .             \ → 25
```

Les paramètres sont poppés de la pile dans l'ordre, les locaux après `--` sont initialisés à 0.

---

## 19. Exceptions

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `throw` | 199 | `( n -- )` | Lance exception n. 0=noop. Si pas rattrapé → abort |

```forth
: safe-div ( a b -- q )
  try
    dup 0= if -1 throw then
    /
  catch ( -- err )
    dup if
      drop drop 0
    then
  endtry
;
10 0 safe-div .    \ → 0 (pas de crash)
10 2 safe-div .    \ → 5
```

---

## 20. Vocabulaires

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `vocabulary` | 333 | `( "name" -- )` | Crée un vocabulaire |
| `also` | 334 | `( -- )` | Pousse le vocab courant dans l'ordre de recherche |
| `only` | 335 | `( -- )` | Reset l'ordre à [FORTH] |
| `forth` | 336 | `( -- )` | Pousse FORTH dans l'ordre |
| `definitions` | 337 | `( -- )` | Nouvelles définitions → vocab courant |
| `set-search-order` | 338 | `( vi -- )` | Pousse un vocab dans l'ordre |

```forth
vocabulary MATH
also MATH definitions
: sq  dup * ;           \ défini dans MATH
only forth definitions  \ retour
```

---

## 21. Source / Parsing ANS

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `source` | 328 | `( -- addr u )` | Buffer d'entrée courant (copié dans memory) |
| `parse-name` | 329 | `( -- c-addr u )` | Extrait le prochain mot |
| `parse` | 330 | `( char -- c-addr u )` | Extrait texte jusqu'au délimiteur |
| `refill` | 331 | `( -- flag )` | Lit une ligne clavier. -1=OK, 0=EOF |
| `>in` | 332 | `( -- a-addr )` | Adresse de la position de parsing |

---

## 22. I/O ports

**⚠️ Bloqués en mode secure.**

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `inb` | 87 | `( port -- byte )` | Lit un octet |
| `outb` | 88 | `( byte port -- )` | Écrit un octet |
| `inw` | 89 | `( port -- u16 )` | Lit 16 bits |
| `outw` | 90 | `( u16 port -- )` | Écrit 16 bits |
| `inl` | 91 | `( port -- u32 )` | Lit 32 bits |
| `outl` | 92 | `( u32 port -- )` | Écrit 32 bits |

```forth
0x64 inb .             \ status du contrôleur clavier
0x20 0x20 outb         \ EOI au PIC maître
```

---

## 23. PCI

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `pci@` | 93 | `( bus dev func off -- val )` | Lit registre PCI config space |
| `pci!` | 94 | `( val bus dev func off -- )` | Écrit registre PCI |
| `pci-scan` | 126 | `( -- count )` | Scanne le bus PCI |
| `pci-dev` | 127 | `( idx -- bus dev func vid did class sub )` | Infos device |
| `pci-name` | 128 | `( class sub -- ptr len )` | Nom de classe PCI |
| `pci-bar` | 139 | `( bus dev func bar# -- addr size flag [type pref] )` | Lit un BAR. flag=1→IO, 0→MEM (+ type + prefetchable) |

```forth
pci-scan . cr                          \ nombre de devices
0 pci-dev . . . . . . .               \ infos device 0
0 0 0 0 pci@ hex . decimal            \ VendorID
0 0 0 1 pci-bar . . .                 \ BAR1 : addr size type
```

---

## 24. MMIO / I2C

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `mmio@` | 23 | `( addr -- val )` | Lecture MMIO 32 bits |
| `mmio!` | 24 | `( val addr -- )` | Écriture MMIO 32 bits |
| `i2c.probe` | 25 | `( base -- )` | Scan I2C DesignWare |
| `dw-i2c-init` | 33 | `( base -- flag )` | Init contrôleur I2C DW |
| `dw-i2c-probe` | 34 | `( base addr -- flag )` | Probe un device I2C |
| `i2c-read` | 131 | `( base dev reg -- val\|-1 )` | Lit registre I2C |
| `i2c:status` | 274 | `( -- found init )` | Status I2C HID |
| `i2c:read` | 275 | `( -- x y left right )` | Lecture tactile |
| `i2c:gesture` | 276 | `( -- type dx dy )` | Geste tactile (0=none, 1=tap, 2=drag, 3=scroll, 4=pinch, 5=swipe, 6=right-click, 7=middle-click) |
| `i2c:cal-set` | 277 | `( mx my dz smooth -- )` | Calibration tactile |
| `i2c:cal-get` | 278 | `( -- mx my dz smooth )` | Lit calibration |
| `i2c:contacts` | 279 | `( -- n )` | Nombre de contacts |

---

## 25. MSR / APIC / IOAPIC

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `msr@` | 129 | `( ecx -- edx eax )` | Lit un MSR |
| `msr!` | 130 | `( eax edx ecx -- )` | Écrit un MSR |
| `apic-base` | 141 | `( -- addr )` | Adresse de base APIC locale |
| `ioapic-read` | 142 | `( base reg -- val )` | Lit registre IOAPIC |
| `ioapic-write` | 143 | `( base reg val -- )` | Écrit registre IOAPIC |

```forth
0x1B msr@ . .          \ APIC base MSR
apic-base hex . decimal
```

---

## 26. ACPI / SMBIOS

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `smbios-entry` | 133 | `( -- addr )` | Adresse table SMBIOS |
| `smbios-info` | 134 | `( addr -- len table count maj min )` | Infos SMBIOS |
| `acpi-rsdp` | 135 | `( -- addr )` | Adresse RSDP |
| `acpi-find` | 136 | `( sig -- addr )` | Cherche table par signature 4 octets |
| `acpi-hdr` | 137 | `( addr -- sig len )` | Header d'une table |
| `acpi-tables` | 138 | `( -- n [addr]*n )` | Toutes les tables ACPI |

```forth
acpi-rsdp hex . decimal
acpi-tables .           \ nombre de tables
```

---

## 27. Configuration UEFI

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `get-time` | 124 | `( -- sec min hour day month year )` | Lit l'horloge RTC |
| `set-time` | 125 | `( year month day hour min sec -- )` | Écrit l'horloge |
| `cfg-tables` | 140 | `( -- n [lo hi addr]*n )` | Tables de configuration UEFI |
| `get-var` | 144 | `( name_addr name_len -- data_len\|-1 )` | Lit variable UEFI. Données écrites à name_addr |
| `set-var` | 145 | `( name_addr name_len data_addr data_len -- )` | Écrit variable UEFI |

```forth
get-time . . . . . .  \ year month day hour min sec
```

---

## 28. Système

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `hasard` | 21 | `( max -- n )` | Pseudo-aléatoire [0, max[ |
| `reboot` | 96 | `( -- )` | Redémarre la machine |
| `poweroff` | 97 | `( -- )` | Éteint la machine |
| `cpuid` | 98 | `( eax -- eax ebx ecx edx )` | Instruction CPUID |
| `ticks` | 99 | `( -- ms )` | Millisecondes depuis le boot |
| `rdtsc` | 123 | `( -- tsc )` | Compteur TSC (cycles CPU) |
| `stall` | 107 | `( us -- )` | Pause UEFI en microsecondes |
| `stall-us` | 108 | `( us -- )` | Pause rdtsc en microsecondes |
| `init-idt` | 112 | `( -- )` | Initialise la table des interruptions |
| `irq-handler` | 109 | `( dict_idx vector -- )` | Enregistre un handler Forth pour un vecteur IRQ |
| `beep` | 157 | `( freq ms -- )` | Bip via le PIT (speaker PC) |

```forth
0 cpuid . . . .        \ feature flags CPU
ticks .                 \ temps depuis le boot
100 hasard .            \ 0-99
440 500 beep            \ La 440Hz pendant 500ms
```

---

## 29. Drivers

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `sys:drivers` | 26 | `( -- )` | Liste les drivers enregistrés |
| `sys:probe` | 27 | `( -- )` | Probe et charge tous les drivers (appelle <nom>-init) |
| `newedit` | 146 | `( -- )` | Ouvre un éditeur vide |
| `sys:unregister` | 147 | `( -- )` | No-op (futur) |

---

## 30. USB / xHCI

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `usb-scan` | 132 | `( -- 0 )` | Scan USB (stub post-boot) |
| `xhci-init` | 180 | `( -- flag )` | Init contrôleur xHCI |
| `xhci-souris` | 181 | `( -- dx dy btn )` | Lecture souris USB |
| `xhci-souris?` | 182 | `( -- flag )` | Souris USB présente ? |
| `usb:init` | 183 | `( -- flag )` | Init complet USB |
| `usb:devices` | 184 | `( -- [slot port speed vid pid conf]*n n )` | Liste devices (6 vals/device puis count) |
| `usb:control` | 185 | `( slot bmReq bReq wVal wIdx buf len -- actual )` | Transfert contrôle USB |
| `usb:read` | 186 | `( slot buf len -- actual )` | Lecture interrupt/control |
| `usb:write` | 187 | `( slot buf len -- actual )` | Écriture control |
| `usb:bulk-read` | 208 | `( slot ep buf len -- actual )` | Lecture bulk |
| `usb:bulk-write` | 209 | `( slot ep buf len -- actual )` | Écriture bulk |
| `usb:config-ep` | 271 | `( slot ep attr mps interval -- flag )` | Configure endpoint |
| `usb:stop-ep` | 272 | `( slot ep -- flag )` | Arrête endpoint |
| `usb:reset-ep` | 273 | `( slot ep -- flag )` | Reset endpoint |
| `usb:list` | 375 | `( -- )` | Affiche les périphériques USB |
| `usb:save` | 376 | `( -- )` | Sauvegarde rapport USB sur disque |

```forth
usb:init drop
usb:list               \ affiche tous les périphériques
usb:save               \ sauvegarde USB_REPORT.TXT
```

---

## 31. USB Mass Storage

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `usb:msd-probe` | 250 | `( -- n )` | Détecte les mass storage USB |
| `usb:msd-info` | 251 | `( idx -- slot bin bout lba_sz total_hi total_lo )` | Infos device. -1 si invalide |
| `usb:msd-read` | 252 | `( slot lba count buf -- flag )` | Lit des secteurs |
| `usb:msd-write` | 253 | `( slot lba count buf -- flag )` | Écrit des secteurs |

---

## 32. NVMe

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `nvme:init` | 171 | `( -- flag )` | Initialise le contrôleur NVMe |
| `nvme:read` | 172 | `( idx lba count buf -- bytes )` | Lit des secteurs |
| `nvme:write` | 173 | `( idx lba count buf -- bytes )` | Écrit des secteurs |
| `nvme:lba-size` | 174 | `( -- size )` | Taille d'un secteur (512 ou 4096) |
| `nvme:total-lbas` | 175 | `( -- total )` | Nombre total de secteurs |
| `nvme:capacity` | 176 | `( -- lo hi )` | Capacité en octets (64 bits) |
| `nvme:info` | 177 | `( -- )` | Affiche les infos NVMe |

```forth
nvme:init if
  nvme:info
  nvme:lba-size .
  nvme:total-lbas .
then
```

---

## 33. AHCI / SATA

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `ahci:init` | 178 | `( -- flag )` | Initialise AHCI |
| `ahci:drives` | 179 | `( -- n )` | Nombre de disques SATA |
| `ahci:read` | 196 | `( idx lba count buf -- flag )` | Lit des secteurs |
| `ahci:write` | 197 | `( idx lba count buf -- flag )` | Écrit des secteurs |
| `ahci:info` | 198 | `( -- )` | Affiche infos des disques (modèle, serial, capacité) |

---

## 34. Audio HDA

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `hda-init` | 189 | `( -- flag )` | Initialise le codec HDA |
| `hda-play` | 190 | `( addr len rate -- flag )` | Joue un buffer audio PCM |
| `hda-stop` | 191 | `( -- )` | Arrête la lecture |
| `hda-volume` | 192 | `( vol -- )` | Volume 0-100 |
| `hda-info` | 193 | `( -- )` | Infos HDA |
| `hda-beep` | 194 | `( freq ms -- )` | Bip via le codec |
| `hda-status` | 195 | `( -- flag )` | En cours de lecture ? |

```forth
hda-init if
  hda-info
  440 1000 hda-beep    \ La 440Hz, 1 seconde
then
```

---

## 35. Réseau couche basse

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `net:init` | 200 | `( -- flag )` | Initialise le driver réseau |
| `net:send` | 201 | `( buf len -- flag )` | Envoie un paquet brut |
| `net:recv` | 202 | `( buf maxlen -- actual )` | Reçoit un paquet brut |
| `net:mac` | 203 | `( -- lo hi )` | Adresse MAC (packed) |
| `net:status` | 204 | `( -- flag )` | Lien actif ? |
| `net:info` | 205 | `( -- )` | Affiche infos réseau |
| `net:cards` | 206 | `( -- n )` | Nombre de cartes réseau |
| `net:firmware` | 207 | `( addr len -- flag )` | Upload firmware réseau |

---

## 36. Pile réseau IP/TCP/UDP

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `net:ip!` | 210 | `( a b c d -- )` | Configure l'IP (ex: 192 168 1 100) |
| `net:ip@` | 211 | `( -- a b c d )` | Lit l'IP |
| `net:mask!` | 212 | `( a b c d -- )` | Configure le masque |
| `net:gw!` | 213 | `( a b c d -- )` | Configure la passerelle |
| `net:ping` | 214 | `( a b c d -- ms\|-1 )` | Ping ICMP. -1=timeout |
| `net:udp-send` | 215 | `( a b c d dport sport buf len -- flag )` | Envoie UDP |
| `net:udp-recv` | 216 | `( buf maxlen -- actual ip_packed sport )` | Reçoit UDP |
| `net:arp` | 217 | `( a b c d -- flag )` | Résolution ARP |
| `net:dhcp` | 218 | `( -- flag )` | Configuration DHCP auto |
| `net:poll` | 219 | `( -- )` | Traite les paquets en attente |
| `net:tcp-connect` | 220 | `( a b c d port -- sock\|-1 )` | Connexion TCP |
| `net:tcp-send` | 221 | `( sock buf len -- flag )` | Envoie TCP |
| `net:tcp-recv` | 222 | `( sock buf maxlen -- actual )` | Reçoit TCP |
| `net:tcp-close` | 223 | `( sock -- )` | Ferme TCP |
| `net:dns` | 224 | `( addr len -- a b c d )` | Résolution DNS |
| `net:dns!` | 225 | `( a b c d -- )` | Configure le serveur DNS |
| `net:stack-info` | 226 | `( -- )` | Infos pile réseau |

```forth
net:init drop
net:dhcp if ." DHCP OK" cr then
8 8 8 8 net:ping
dup 0< if drop ." timeout" else . ." ms" then cr

\ Connexion TCP
93 184 216 34 80 net:tcp-connect
dup 0>= if
  dup s" GET / HTTP/1.0\r\n\r\n" rot net:tcp-send drop
  here 1024 rot net:tcp-recv . ." octets" cr
  net:tcp-close
then
```

---

## 37. HTTP

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `net:http-get` | 284 | `( host_a host_len path_a path_len -- data_a data_len status )` | GET HTTP. status=-1 si erreur |

```forth
s" example.com" s" /" net:http-get
dup 0> if
  . ." status, " . ." octets" cr
else
  drop drop drop ." erreur" cr
then
```

---

## 38. GPU

### Base

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `gpu:init` | 230 | `( -- flag )` | Init driver GPU |
| `gpu:info` | 231 | `( -- )` | Affiche infos GPU |
| `gpu:modeset` | 232 | `( w h -- flag )` | Change de résolution |
| `gpu:fill` | 233 | `( x y w h color -- )` | Rectangle plein GPU |
| `gpu:blit` | 234 | `( sx sy w h dx dy -- )` | Copie zone GPU |
| `gpu:flip` | 235 | `( -- )` | Double buffering |
| `gpu:vsync` | 236 | `( -- )` | Attend le vsync |
| `gpu:fb-addr` | 237 | `( -- addr )` | Adresse framebuffer |
| `gpu:fb-stride` | 238 | `( -- stride )` | Stride en octets/ligne |
| `gpu:cursor` | 239 | `( x y -- )` | Position curseur HW |
| `gpu:accel?` | 240 | `( -- flag )` | Accélération 2D ? |
| `gpu:resolution` | 241 | `( -- w h )` | Résolution courante |

### Multi-écran

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `gpu:outputs` | 242 | `( -- n )` | Nombre de sorties vidéo |
| `gpu:select-output` | 243 | `( idx -- flag )` | Sélectionne une sortie |
| `gpu:output-enable` | 244 | `( idx w h -- flag )` | Active une sortie |
| `gpu:output-flip` | 245 | `( idx -- )` | Flip pour une sortie |
| `gpu:output-fb` | 246 | `( idx -- addr stride )` | Framebuffer d'une sortie |
| `gpu:output-info` | 247 | `( idx -- w h enabled )` | Infos sortie |
| `gpu:output-edid` | 248 | `( idx -- valid )` | EDID valide ? |
| `gpu:output-disable` | 249 | `( idx -- )` | Désactive une sortie |

---

## 39. GPU avancé

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `gpu:line` | 280 | `( x1 y1 x2 y2 color -- )` | Ligne GPU |
| `gpu:blend` | 281 | `( x y w h color alpha -- )` | Alpha blending |
| `gpu:text` | 282 | `( x y addr len color scale -- )` | Texte GPU |
| `gpu:cursor-set` | 283 | `( addr w h hotx hoty -- )` | Curseur personnalisé |

---

## 40. Dessin avancé gfx:

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `gfx:circle` | 530 | `( cx cy r color -- )` | Cercle contour |
| `gfx:fill-circle` | 531 | `( cx cy r color -- )` | Cercle plein |
| `gfx:ellipse` | 532 | `( cx cy rx ry color -- )` | Ellipse |
| `gfx:arc` | 533 | `( cx cy r start end color -- )` | Arc de cercle |
| `gfx:polygon` | 534 | `( points_addr n color -- )` | Polygone (points = paires x,y en mémoire) |
| `gfx:bezier` | 535 | `( x1 y1 cx cy x2 y2 color -- )` | Courbe de Bézier quadratique |
| `gfx:gradient` | 536 | `( x y w h c1 c2 dir -- )` | Dégradé (dir: 0=horizontal, 1=vertical) |
| `gfx:alpha-blend` | 537 | `( x y w h src_addr alpha -- )` | Alpha blending buffer |
| `gfx:clip-set` | 538 | `( x y w h -- )` | Rectangle de clipping |
| `gfx:clip-clear` | 539 | `( -- )` | Supprime le clipping |
| `gfx:sprite-load` | 540 | `( addr w h -- id )` | Charge un sprite |
| `gfx:sprite-draw` | 541 | `( id x y -- )` | Dessine un sprite |
| `gfx:sprite-free` | 542 | `( id -- )` | Libère un sprite |
| `gfx:font-load` | 543 | `( size -- id )` | Charge une police |
| `gfx:font-text` | 544 | `( fid x y addr len color size -- )` | Texte avec police |
| `gfx:image-decode` | 545 | `( addr len -- id w h )` | Décode image (BMP/PNG). id=-1 si échec |
| `gfx:image-draw` | 546 | `( id x y -- )` | Dessine une image |
| `gfx:image-scale` | 547 | `( id x y w h -- )` | Dessine redimensionné |
| `gfx:image-free` | 548 | `( id -- )` | Libère une image |
| `gfx:rounded-rect` | 549 | `( x y w h r color -- )` | Rectangle arrondi |
| `gfx:shadow` | 550 | `( x y w h blur color -- )` | Ombre portée |
| `gfx:image-load-file` | 551 | `( path_addr path_len -- id w h )` | Charge image depuis fichier |
| `gfx:image-info` | 552 | `( id -- w h )` | Dimensions d'une image |
| `gfx:image-pixel` | 553 | `( id x y -- color )` | Lit un pixel d'image |
| `gfx:set-target-canvas` | 554 | `( -- )` | Redirige gfx: vers le canvas Forth |

```forth
gfx:set-target-canvas
100 100 50 0xFF0000 gfx:fill-circle    \ cercle rouge
50 50 200 100 10 0x336699 gfx:rounded-rect
s" LOGO.BMP" gfx:image-load-file
dup 0>= if 10 10 gfx:image-draw then
fb-swap
```

---

## 41. FAT32

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `fat:info` | 254 | `( -- bps spc fat_lba data_lba root_clus fat_sz nfats )` | Paramètres FAT32 |
| `fat:root-clus` | 255 | `( -- cluster )` | Cluster racine |
| `fat:cluster-lba` | 256 | `( cluster -- lba )` | Convertit cluster → LBA |
| `fat:read-entry` | 257 | `( cluster -- value )` | Lit entrée FAT |
| `fat:write-entry` | 258 | `( cluster value -- flag )` | Écrit entrée FAT |
| `fat:read-cluster` | 259 | `( cluster buf -- flag )` | Lit un cluster |
| `fat:write-cluster` | 260 | `( cluster buf -- flag )` | Écrit un cluster |
| `fat:alloc-cluster` | 261 | `( -- cluster\|0 )` | Alloue 1 cluster |
| `fat:alloc-chain` | 262 | `( count -- first\|0 )` | Alloue une chaîne |
| `fat:free-chain` | 263 | `( cluster -- )` | Libère une chaîne |
| `fat:dir-entries` | 264 | `( cluster buf -- n [addr len size is_dir]*n )` | Lit un répertoire |
| `fat:eoc?` | 265 | `( value -- flag )` | End-of-chain ? |

---

## 42. Fichiers disque

Mots immédiats et compilés. Le nom de fichier suit le mot (token suivant).

| Mot | Pile | Description |
|-----|------|-------------|
| `disk:init` | `( -- flag )` | Initialise le disque (block devices + VFS) |
| `disk:ls <path>` | `( -- )` | Liste le contenu du répertoire |
| `disk:read <file>` | `( addr -- len )` | Lit un fichier dans memory[addr..] |
| `disk:write <file>` | `( addr len -- )` | Écrit memory[addr..addr+len] dans le fichier |

```forth
disk:init if
  disk:ls /
  0 disk:read BOOT.FTH
  . ." octets lus" cr
then
```

---

## 43. Fichiers système

Utilisent le filesystem UEFI (clé USB).

| Mot | Pile | Description |
|-----|------|-------------|
| `sys:load <file>` | `( -- )` | Charge et compile un fichier Forth |
| `sys:read <file>` | `( addr -- len )` | Lit un fichier dans memory[] |
| `sys:write <file>` | `( addr len -- )` | Écrit memory[] dans un fichier |
| `sys:register <name>` | `( -- )` | Enregistre un driver |
| `sys:log <msg>` | `( -- )` | Envoie un message au log système |
| `include <file>` | `( -- )` | Charge un fichier (alias sys:load) |
| `require <file>` | `( -- )` | Charge un fichier une seule fois |

```forth
sys:load BOOT.FTH          \ charge et compile
require MATH.FTH            \ charge si pas déjà fait
require MATH.FTH            \ skip (déjà chargé)
```

---

## 44. VFS v2

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `open` | 420 | `( path_addr path_len flags -- fd )` | Ouvre un fichier. -1=erreur |
| `close` | 421 | `( fd -- )` | Ferme un descripteur |
| `read` | 422 | `( fd buf count -- n )` | Lit des octets |
| `write` | 423 | `( fd buf count -- n )` | Écrit des octets |
| `seek` | 424 | `( fd pos whence -- offset )` | Déplace le curseur |
| `stat` | 425 | `( path_addr path_len -- size type mode )` | Infos fichier |
| `readdir` | 426 | `( path_addr path_len -- )` | Liste un répertoire |
| `mkdir` | 427 | `( path_addr path_len -- )` | Crée un répertoire |
| `unlink` | 428 | `( path_addr path_len -- )` | Supprime un fichier |
| `mount` | 429 | | Non implémenté |
| `umount` | 430 | | Non implémenté |
| `sync` | 431 | `( -- )` | Synchronise les FS |
| `dup-fd` | 432 | | Non implémenté |
| `pipe` | 433 | | Non implémenté |
| `fcntl` | 434 | | Non implémenté |

---

## 45. Sécurité / Sandbox

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `mem-bounds` | 266 | `( low high -- )` | Fixe les bornes de la sandbox mémoire |
| `file-allow` | 267 | `( addr len -- )` | Autorise un préfixe de chemin |
| `file-revoke-all` | 268 | `( -- )` | Révoque toutes les autorisations fichier |
| `net-allow` | 269 | `( -- )` | Autorise le réseau |
| `net-revoke` | 270 | `( -- )` | Révoque le réseau |
| `device-id` | 360 | `( -- lo hi )` | Identifiant unique machine (64 bits) |
| `jit-verify` | 361 | `( addr len -- flag )` | Vérifie intégrité JIT |
| `jit-sign` | 362 | `( -- )` | Signe le code JIT |
| `jit-mode` | 363 | `( -- )` | Affiche état JIT (signé/non) |
| `security-info` | 364 | `( -- )` | Affiche device-id + état sécurité |

```forth
0 1024 mem-bounds          \ restreint la mémoire à 0-1023
s" /safe/" file-allow      \ autorise seulement /safe/
net-revoke                 \ bloque le réseau
security-info              \ affiche le statut
```

---

## 46. Widgets

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `widgets-draw` | 166 | `( wx wy ww wh -- )` | Dessine tous les widgets |
| `textfield:` | 167 | `( x y w h -- )` | Crée un champ texte |
| `list:` | 168 | `( x y w h -- )` | Crée une liste |
| `list-add` | 169 | `( addr len -- )` | Ajoute un item à la dernière liste |
| `widgets-clear` | 170 | `( -- )` | Supprime tous les widgets |

Boutons : créés via la syntaxe `button-push` ou `button:` dans le compilateur.

```forth
10 10 100 25 button-push "Cliquer" mon-callback
10 50 200 20 textfield:
10 80 200 100 list:
s" Item 1" list-add
s" Item 2" list-add
0 0 400 300 widgets-draw
```

---

## 47. Multitâche Forth

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `task` | 160 | `( dict_idx -- tid )` | Crée une tâche à partir d'un mot |
| `stop` | 161 | `( -- )` | Termine la tâche courante |
| `tasks` | 162 | `( -- )` | Liste les tâches |

```forth
: worker  begin ." tick " 1000 ms again ;
' worker task .     \ crée la tâche, affiche son tid
tasks               \ liste les tâches
```

---

## 48. Processus scheduler v2

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `proc-create` | 410 | `( name_addr name_len -- pid )` | Crée un processus |
| `proc-kill` | 411 | `( pid -- )` | Tue un processus |
| `proc-list` | 412 | `( -- )` | Liste les processus |
| `proc-info` | 413 | `( pid -- )` | Infos d'un processus |
| `proc-wait` | 414 | `( pid -- )` | Attend la fin (sleep 100ms) |
| `getpid` | 415 | `( -- pid )` | PID courant |
| `yield` | 416 | `( -- )` | Cède le CPU |
| `sleep` | 417 | `( ms -- )` | Dort pendant ms |
| `nice` | 418 | `( priority -- )` | Change la priorité |

---

## 49. Window Manager

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `win:create` | 500 | `( x y w h title_a title_len flags -- wid )` | Crée une fenêtre |
| `win:destroy` | 501 | `( wid -- )` | Détruit |
| `win:move` | 502 | `( wid x y -- )` | Déplace |
| `win:resize` | 503 | `( wid w h -- )` | Redimensionne |
| `win:show` | 504 | `( wid -- )` | Affiche |
| `win:hide` | 505 | `( wid -- )` | Cache |
| `win:focus` | 506 | `( wid -- )` | Donne le focus |
| `win:title!` | 507 | `( wid addr len -- )` | Change le titre |
| `win:fb` | 508 | `( wid -- addr stride w h )` | Buffer de la fenêtre |
| `win:flip` | 509 | `( wid -- )` | Flip (no-op, le compositeur gère) |
| `win:event` | 510 | `( wid -- type x y key )` | Lit un événement. Types : 0=none, 1=mouse-down, 2=mouse-up, 3=mouse-move, 4=key-down, 5=close, 6=focus, 7=unfocus, 8=resize |
| `win:list` | 511 | `( -- n wid1 wid2… )` | Liste les fenêtres |
| `win:raise` | 512 | `( wid -- )` | Premier plan |
| `win:lower` | 513 | `( wid -- )` | Arrière-plan |
| `win:maximize` | 514 | `( wid -- )` | Maximise |
| `win:minimize` | 515 | `( wid -- )` | Minimise |
| `win:restore` | 516 | `( wid -- )` | Restaure |
| `win:flags` | 517 | `( wid -- flags )` | Lit les flags |
| `win:flags!` | 518 | `( flags wid -- )` | Écrit les flags |
| `win:drag-start` | 519 | `( wid x y -- )` | Début de drag |
| `win:drag-end` | 520 | `( wid -- )` | Fin de drag |

```forth
100 100 300 200 s" Ma Fenêtre" 0 win:create constant W
W win:show
W win:focus
begin
  W win:event
  dup 5 = if drop drop drop exit then  \ close
  dup 4 = if                           \ key
    drop drop swap emit drop
  else
    drop drop drop drop
  then
  50 ms
again
W win:destroy
```

---

## 50. Debug / Trace

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `step` | 163 | `( -- )` | Toggle mode pas-à-pas |
| `trace` | 164 | `( -- )` | Toggle mode trace |
| `.ops` | 165 | `( -- )` | Affiche les opcodes en cours de compilation |
| `bt` | 345 | `( -- )` | Affiche la backtrace |
| `bt-on` | 346 | `( -- )` | Active la backtrace |
| `bt-off` | 347 | `( -- )` | Désactive la backtrace |

Mots interactifs du compilateur (pas des primitives) :

| Mot | Description |
|-----|-------------|
| `see <nom>` | Décompile un mot |
| `word-info <nom>` | Infos détaillées sur un mot |
| `break <nom>` | Ajoute un breakpoint |
| `unbreak <nom>` | Supprime un breakpoint |
| `watch <var>` | Surveille une variable |
| `unwatch <var>` | Arrête de surveiller |

```forth
bt-on
step
: test 1 2 + . ;
test                   \ exécute pas à pas
\ s=step c=continue t=trace q=quit p=stack h=help
bt                     \ affiche la backtrace
```

---

## 51. JIT

Le moteur JIT compile les mots Forth en code machine x86_64 natif. Il supporte l'inlining, le tail-call, le constant folding, et la sérialisation signée.

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `jit-prof` | 339 | `( -- )` | Affiche les stats de profiling (top 20) |
| `jit-prof-reset` | 340 | `( -- )` | Remet les compteurs à zéro |
| `jit-prof-on` | 341 | `( -- )` | Active le profiling |
| `jit-prof-off` | 342 | `( -- )` | Désactive le profiling |
| `jit-off` | 343 | `( -- )` | Désactive le JIT (mode interpréteur pur) |
| `jit-on` | 344 | `( -- )` | Active le JIT |
| `jit-reset` | 359 | `( -- )` | Vide le cache JIT |

### Primitives JIT compilées nativement

Les primitives suivantes sont compilées en instructions x86_64 directes (pas de fallback interpréteur) :

| Catégorie | Primitives |
|-----------|-----------|
| Arithmétique | `+` `-` `*` `/` `mod` `/mod` `1+` `1-` `2+` `2-` `2*` `2/` `abs` `negate` `min` `max` |
| Pile | `dup` `drop` `swap` `over` `rot` `-rot` `nip` `tuck` `2dup` `2drop` `2swap` `2over` `?dup` `pick` |
| Mémoire | `@` `!` `+!` |
| Comparaison | `=` `<>` `<` `>` `<=` `>=` `0=` `0<>` `0<` `0>` |
| Logique | `and` `or` `xor` `invert` `lshift` `rshift` |
| Retour | `>r` `r>` `r@` |
| Boucles | `i` `j` `do` `?do` `loop` `+loop` `leave` |

Toutes les autres primitives passent par le fallback interpréteur (`jit_prim_fallback`).

---

## 52. Synchronisation

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `critical-begin` | 310 | `( -- )` | Entre en section critique (bloque la préemption) |
| `critical-end` | 311 | `( -- )` | Sort de section critique |

```forth
critical-begin
  \ code atomique — pas de préemption
  X @ 1+ X !
critical-end
```

> ⚠️ Si une section critique dépasse 100 000 instructions, la préemption est forcée avec un warning.

---

## 53. Marker / Restore

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `restore-marker` | 300 | `( pool dict here vars -- )` | Restaure l'état du dictionnaire à un snapshot |

Utilisé via `marker` :

```forth
marker CLEAN
\ ... définitions ...
CLEAN               \ restaure l'état d'avant marker
```

---

## 54. Limite instructions

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `max-instr` | 357 | `( -- n )` | Lit la limite d'instructions |
| `set-max-instr` | 358 | `( n -- )` | Fixe la limite. 0=illimité |

```forth
max-instr .          \ → 10000000
0 set-max-instr      \ désactive la limite
```

---

## 55. Arithmétique ANS étendue

| Mot | Idx | Pile | Description |
|-----|-----|------|-------------|
| `fm/mod` | 319 | `( d_lo d_hi n -- rem quot )` | Division floored (résultat arrondi vers -∞) |
| `sm/rem` | 320 | `( d_lo d_hi n -- rem quot )` | Division symétrique |
| `um*` | 321 | `( u1 u2 -- ud_lo ud_hi )` | Multiplication non-signée double |
| `um/mod` | 322 | `( ud_lo ud_hi u -- rem quot )` | Division non-signée double/simple |

---

## 56. Opcodes internes

Ces opcodes sont générés par le compilateur, pas appelables directement :

| Opcode | Description |
|--------|-------------|
| `Push(i64)` | Pousse une constante |
| `Call(usize)` | Appelle un mot compilé |
| `CallPrim(usize)` | Appelle une primitive |
| `Jump(usize)` | Saut inconditionnel |
| `JumpIfZero(usize)` | Saut si TOS = 0 |
| `VariableAddr(usize)` | Pousse l'adresse d'une variable |
| `ValueAddr(usize)` | Pousse la valeur d'un VALUE |
| `ToValue(usize)` | Écrit dans un VALUE |
| `CallDeferred(usize)` | Appelle un mot DEFER |
| `Exit` | Retour du mot courant |
| `Do(exit)` | Début de boucle DO |
| `QDo(exit)` | Début de boucle ?DO |
| `Loop(body)` | Fin de boucle LOOP |
| `PlusLoop(body)` | Fin de boucle +LOOP |
| `Leave(exit)` | Sortie anticipée |
| `Try(catch_ip)` | Début bloc try |
| `Catch` | Marqueur catch |
| `EndTry` | Fin bloc try |
| `Throw` | Lance exception |
| `LocalGet(n)` | Lit local[n] |
| `LocalSet(n)` | Écrit local[n] |
| `LocalsAlloc(n)` | Alloue n locaux |
| `LocalsFree(n)` | Libère n locaux |
| `Recurse` | Appel récursif |
| `Here` | Pousse HERE |
| `Allot` | Alloue des cellules |
| `Comma` | Compile une valeur |
| `Words` | Liste les mots |
| `Nop` | Ne fait rien |
| `PrintStr(off,len)` | Affiche une chaîne |
| `PushStr(off,len)` | Pousse addr+len d'une chaîne |
| `AbortQuote(off,len)` | ABORT" |
| `ConstantCreate(off,len)` | Crée une constante |
| `CreateWord(off,len)` | CREATE |
| `CreateDefining` | Mot créateur |
| `DoesMarker` | Marqueur DOES> |
| `SysLoad/Read/Write/Register/Log` | Opérations fichier/système |
| `DiskInit/Ls/Read/Write` | Opérations disque |
| `AppCreate` | Crée une application |
| `ButtonPush` | Crée un bouton |

---

## 57. Mots du compilateur

Ces mots ne sont pas des primitives indexées mais sont gérés directement par le tokenizer/compilateur :

### Définitions

| Mot | Description |
|-----|-------------|
| `: nom … ;` | Définit un mot |
| `constant nom` | `( n -- )` Crée une constante |
| `variable nom` | Crée une variable |
| `value nom` | `( n -- )` Crée une valeur modifiable via `to` |
| `create nom` | Crée un mot qui pousse son adresse de données |
| `does>` | Définit le comportement des mots créés par un mot créateur |
| `defer nom` | Crée un mot à liaison tardive |
| `is nom` | `( xt -- )` Assigne un XT à un defer |
| `synonym nouveau ancien` | Crée un alias |
| `immediate` | Rend le dernier mot immédiat |
| `marker nom` | Crée un point de restauration |
| `buffer: nom` | `( size -- )` Crée un buffer nommé |
| `struct` / `field nom` / `end-struct` | Définition de structures |
| `enum nom` | `( n -- n+1 )` Crée une constante énumérée |

### Contrôle de flux (compilation)

| Mot | Description |
|-----|-------------|
| `if … else … then` | Conditionnel |
| `begin … until` | Boucle (sort quand TOS≠0) |
| `begin … again` | Boucle infinie |
| `begin … while … repeat` | Boucle tant que |
| `do … loop` | Boucle comptée |
| `?do … loop` | Boucle comptée (skip si start=limit) |
| `do … +loop` | Boucle avec incrément variable |
| `leave` | Sort de la boucle |
| `exit` | Sort du mot courant |
| `case … of … endof … endcase` | Switch/case |
| `try … catch … endtry` | Gestion d'exceptions |
| `recurse` | Appel récursif du mot en cours de définition |

### Chaînes

| Mot | Description |
|-----|-------------|
| `." texte"` | Affiche une chaîne |
| `s" texte"` | `( -- addr len )` Pousse addr+len d'une chaîne |
| `," texte"` | Compile une counted string à HERE |
| `abort" texte"` | Abort conditionnel avec message |

### Compilation conditionnelle

| Mot | Description |
|-----|-------------|
| `[defined] nom` | `( -- flag )` Le mot existe ? |
| `[undefined] nom` | `( -- flag )` Le mot n'existe pas ? |
| `[if]` / `[else]` / `[then]` | Compilation conditionnelle |
| `[char] c` | `( -- n )` Code ASCII du caractère |
| `['] nom` | `( -- xt )` XT d'un mot (en compilation) |

### Divers

| Mot | Description |
|-----|-------------|
| `see nom` | Décompile un mot |
| `words` | Liste tous les mots du dictionnaire |
| `word-info nom` | Infos détaillées |
| `'` | `( -- xt )` XT du mot suivant |
| `postpone nom` | Compile l'appel au mot (même s'il est immédiat) |
| `action-of nom` | `( -- xt )` Lit le XT d'un defer |
| `true` | `( -- -1 )` |
| `false` | `( -- 0 )` |
| `bl` | `( -- 32 )` Espace |
| `tab` | `( -- 9 )` Tabulation |
| `nop` | Ne fait rien |
| `char c` | `( -- n )` Code ASCII |
| `here` | `( -- addr )` Pointeur dictionnaire |
| `allot` | `( n -- )` Avance HERE de n |

---

## Annexe : Constantes système

| Constante | Valeur | Description |
|-----------|--------|-------------|
| `MAX_STACK` | 4096 | Profondeur maximale de la pile de données |
| `MAX_RSTACK` | 1024 | Profondeur maximale de la pile de retour |
| `MAX_DICT` | 2048 | Nombre maximum de mots dans le dictionnaire |
| `MAX_MEM` | 4096 | Taille initiale de memory[] (cellules i64) |
| `byte_mem` | 256 Ko | Mémoire u8 séparée |
| `string_pool` | 64 Ko initial | Pool de chaînes (extensible) |
| `JIT code_buf` | 1 Mo | Buffer de code JIT x86_64 |
| `max_instructions` | 10 000 000 | Limite par défaut (configurable via `set-max-instr`) |

---

## Annexe : Convention de registres JIT

Le moteur JIT utilise la convention de registres suivante :

| Registre | Rôle |
|----------|------|
| `R13` | TOS (Top Of Stack) |
| `R15` | DSP (Data Stack Pointer) — décroît vers le bas |
| `R14` | RSP (Return Stack Pointer) |
| `R12` | MEM (pointeur vers memory[]) |
| `RAX` | Registre temporaire / résultat |
| `RCX` | Temporaire / compteur shift |
| `RDX` | Temporaire / reste division |
| `RBX` | Temporaire (boucles) |
| `R10-R11` | Temporaires |

Les boucles DO/LOOP utilisent les cellules `memory[4063]` (loop stack pointer) et `memory[4064..4095]` (loop stack) pour stocker les paires (limit, index).