Voici le document de référence `reference-primitive.md`, structuré spécifiquement pour qu'un agent IA ou un développeur puisse écrire des programmes `.fth` pour Epona OS 1.98 de manière précise et autonome.

---

# Référence des Primitives Forth — Epona OS 1.98

# Documentation complète des primitives Forth — Epona OS

## Version : extraite de `interpreter.rs`

---

# Table des matières

1. [Architecture de la VM](#1-architecture-de-la-vm)
2. [Conventions](#2-conventions)
3. [Primitives par domaine avec exemples](#3-primitives-par-domaine-avec-exemples)
   - [3.1 Arithmétique entière](#31-arithmétique-entière)
   - [3.2 Manipulation de pile](#32-manipulation-de-pile)
   - [3.3 Comparaisons](#33-comparaisons)
   - [3.4 Logique binaire](#34-logique-binaire)
   - [3.5 Mémoire cellulaire](#35-mémoire-cellulaire)
   - [3.6 Mémoire octets / mots / longs](#36-mémoire-octets--mots--longs)
   - [3.7 Mémoire bloc](#37-mémoire-bloc)
   - [3.8 Pile de retour](#38-pile-de-retour)
   - [3.9 Boucles indexées](#39-boucles-indexées)
   - [3.10 Sortie texte](#310-sortie-texte)
   - [3.11 Sortie numérique formatée (PNO)](#311-sortie-numérique-formatée-pno)
   - [3.12 Entrée clavier](#312-entrée-clavier)
   - [3.13 Souris](#313-souris)
   - [3.14 Canvas Forth](#314-canvas-forth)
   - [3.15 Framebuffer natif](#315-framebuffer-natif)
   - [3.16 GPU accéléré](#316-gpu-accéléré)
   - [3.17 GPU multi-écran](#317-gpu-multi-écran)
   - [3.18 Dessin vectoriel avancé](#318-dessin-vectoriel-avancé)
   - [3.19 Images et sprites](#319-images-et-sprites)
   - [3.20 Window Manager](#320-window-manager)
   - [3.21 Widgets GUI](#321-widgets-gui)
   - [3.22 Dialogues modaux](#322-dialogues-modaux)
   - [3.23 Menus popup](#323-menus-popup)
   - [3.24 Presse-papiers](#324-presse-papiers)
   - [3.25 Thème GUI](#325-thème-gui)
   - [3.26 Compilateur et interpréteur](#326-compilateur-et-interpréteur)
   - [3.27 Chaînes (runtime)](#327-chaînes-runtime)
   - [3.28 Source et parsing](#328-source-et-parsing)
   - [3.29 Vocabulaires](#329-vocabulaires)
   - [3.30 Exceptions](#330-exceptions)
   - [3.31 Variables locales](#331-variables-locales)
   - [3.32 Fichiers FAT32 directs](#332-fichiers-fat32-directs)
   - [3.33 FAT32 bas niveau](#333-fat32-bas-niveau)
   - [3.34 VFS POSIX](#334-vfs-posix)
   - [3.35 Inclusion de fichiers](#335-inclusion-de-fichiers)
   - [3.36 Port I/O x86](#336-port-io-x86)
   - [3.37 PCI](#337-pci)
   - [3.38 MMIO](#338-mmio)
   - [3.39 Mémoire physique / pages](#339-mémoire-physique--pages)
   - [3.40 Mémoire virtuelle / pagination](#340-mémoire-virtuelle--pagination)
   - [3.41 ACPI / SMBIOS](#341-acpi--smbios)
   - [3.42 APIC / IOAPIC](#342-apic--ioapic)
   - [3.43 MSR / CPUID / TSC](#343-msr--cpuid--tsc)
   - [3.44 IRQ](#344-irq)
   - [3.45 USB xHCI](#345-usb-xhci)
   - [3.46 USB Mass Storage](#346-usb-mass-storage)
   - [3.47 Clavier USB HID](#347-clavier-usb-hid)
   - [3.48 AHCI / SATA](#348-ahci--sata)
   - [3.49 NVMe](#349-nvme)
   - [3.50 Audio Intel HDA](#350-audio-intel-hda)
   - [3.51 Audio PCM streaming](#351-audio-pcm-streaming)
   - [3.52 I2C / tactile](#352-i2c--tactile)
   - [3.53 Réseau bas niveau](#353-réseau-bas-niveau)
   - [3.54 Pile réseau IP/TCP/UDP](#354-pile-réseau-iptcpudp)
   - [3.55 Réseau avancé / serveur](#355-réseau-avancé--serveur)
   - [3.56 HTTP](#356-http)
   - [3.57 Flottants SSE2](#357-flottants-sse2)
   - [3.58 Mathématiques avancées](#358-mathématiques-avancées)
   - [3.59 Vecteurs et matrices](#359-vecteurs-et-matrices)
   - [3.60 Unicode / polices](#360-unicode--polices)
   - [3.61 Processus et scheduler](#361-processus-et-scheduler)
   - [3.62 IPC synchronisation](#362-ipc-synchronisation)
   - [3.63 Signaux](#363-signaux)
   - [3.64 Atomiques](#364-atomiques)
   - [3.65 Interruptions CPU](#365-interruptions-cpu)
   - [3.66 Temps et timers](#366-temps-et-timers)
   - [3.67 Mémoire u8 séparée (byte_mem)](#367-mémoire-u8-séparée-byte_mem)
   - [3.68 JIT](#368-jit)
   - [3.69 Sécurité / sandbox](#369-sécurité--sandbox)
   - [3.70 Debug / backtrace](#370-debug--backtrace)
   - [3.71 Drivers Forth](#371-drivers-forth)
   - [3.72 Tâches coopératives](#372-tâches-coopératives)
   - [3.73 CMOS / RTC](#373-cmos--rtc)
   - [3.74 Environnement ANS](#374-environnement-ans)
   - [3.75 Système / lifecycle](#375-système--lifecycle)
   - [3.76 Divers / constantes](#376-divers--constantes)
4. [Mots spéciaux du compilateur](#4-mots-spéciaux-du-compilateur)
5. [Opcodes internes](#5-opcodes-internes)
6. [Shadowing et duplicats](#6-shadowing-et-duplicats)
7. [Primitives immédiates](#7-primitives-immédiates)
8. [Mode sécurisé](#8-mode-sécurisé)
9. [Index alphabétique complet](#9-index-alphabétique-complet)

---

# 1. Architecture de la VM

## Structure de la VM

```
ForthVm
├── stack: Vec<i64>              pile de données, max 4096 cellules
├── rstack: Vec<usize>           pile de retour, max 1024
├── loop_rstack: Vec<(usize,usize)>  pile DO..LOOP séparée
├── dictionary: Vec<Word>        dictionnaire, max 2048 mots
├── memory: Vec<i64>             131072 cellules (1 Mo logique)
├── byte_mem: Vec<u8>            256 Ko (DMA, réseau, polices)
├── canvas: ForthCanvas          surface de dessin off-screen
├── string_pool: Vec<u8>         littéraux chaîne compilés
├── widgets: Vec<Widget>         widgets GUI
├── menus: Vec<Menu>             menus popup
├── handler_stack                pile de handlers d'exception
├── locals: Vec<i64>             variables locales
├── jit: Option<JitEngine>       compilateur JIT x86-64
└── ... (scheduler, pilotes, réseau, etc.)
```

## Couches d'exécution

```
Code source Forth
       │
       ▼
   compile()          ← tokenise, reconnaît mots spéciaux, produit bytecode
       │
       ▼
   Vec<Op>            ← bytecode interne (Push, Call, Jump, Do, Try, etc.)
       │
       ▼
   execute_ops()      ← boucle d'interprétation
       │
       ▼
   exec_primitive()   ← dispatch des primitives par index numérique
```

## Entrée dictionnaire (`Word`)

```rust
pub struct Word {
    pub name: [u8; 64],
    pub is_primitive: bool,
    pub prim_idx: usize,
    pub ops: Vec<Op>,
    pub immediate: bool,
    pub create_data: usize,
    pub is_defining: bool,
    pub does_ops: Vec<Op>,
    pub vocab: u16,
}
```

---

# 2. Conventions

## Notation de pile

```
( avant -- après )
```

Exemples :
- `( n1 n2 -- somme )` : prend `n1` puis `n2`, laisse `somme`
- `( -- )` : aucun effet de pile
- `( R: -- n )` : effet sur la pile de retour

## Types implicites

| Notation | Signification |
|---|---|
| `n` | entier signé i64 |
| `u` | entier non signé (interprété comme u64) |
| `addr` | index dans `memory[]` |
| `c-addr` | adresse chaîne comptée |
| `f` | flottant (bits f64 dans i64) |
| `flag` | booléen : `-1` = vrai, `0` = faux |
| `xt` | execution token = index dans `dictionary[]` |
| `d` / `ud` | double cellule `( lo hi )`, hi au sommet |
| `char` | code ASCII/Unicode |

## Booléens

```forth
\ vrai = -1 (tous les bits à 1)
\ faux = 0
3 4 = .    \ affiche 0
3 3 = .    \ affiche -1
```

> **Attention** : certaines primitives système retournent `1/0` au lieu de `-1/0`.

## Adressage mémoire

- **1 cellule = 1 unité d'adresse** (pas d'adressage octet)
- `cell` = 1, `cells` = identité, `aligned` = identité
- `char+` = `+1`, `chars` = identité
- `c@` / `c!` lisent/écrivent l'octet bas (bits 0..7) d'une cellule i64

## Zones mémoire réservées

```
Adresse         Zone
─────────────────────────────────
0..here         Espace données utilisateur
129936          PAD (1024 cellules)
130960          WORD buffer (40 cellules)
131000          PNO <# ... #> (68 cellules)
131068          HOLD pointer
131069          BASE
131070          STATE (0=interp, 1=compil)
131071          >IN
```

## Flottants

Les flottants f64 sont stockés comme des i64 contenant leurs bits IEEE 754 :

```forth
3 i>f        \ convertit 3 → 3.0 (bits f64 dans i64)
fpi          \ pousse π
fsin f.      \ affiche sin(π) ≈ 0.000000
```

## Execution tokens

Un `xt` est un **index dans `dictionary[]`**, pas une adresse mémoire :

```forth
' dup .      \ affiche l'index de DUP dans le dictionnaire
' dup execute  \ exécute DUP
```

---

# 3. Primitives par domaine avec exemples

---

## 3.1 Arithmétique entière

### `+` — idx 0
```
( n1 n2 -- n3 )
```
Addition wrapping (pas de débordement signalé).

```forth
3 4 + .          \ 7
-10 3 + .        \ -7
```

### `-` — idx 1
```
( n1 n2 -- n3 )
```
```forth
10 3 - .         \ 7
3 10 - .         \ -7
```

### `*` — idx 2
```
( n1 n2 -- n3 )
```
```forth
6 7 * .          \ 42
-3 4 * .         \ -12
```

### `/` — idx 3
```
( n1 n2 -- quotient )
```
Division signée. **Division par zéro retourne `0`** (pas de panic).

```forth
10 3 / .         \ 3
-7 2 / .         \ -3
10 0 / .         \ 0 (silencieux)
```

### `mod` — idx 4
```
( n1 n2 -- reste )
```
```forth
10 3 mod .       \ 1
-7 3 mod .       \ -1
```

### `/mod` — idx 57
```
( n1 n2 -- reste quotient )
```
Reste en dessous, quotient au sommet.

```forth
10 3 /mod . .    \ affiche 3 puis 1
\ pile après /mod : ( 1 3 ) → . affiche 3, . affiche 1
```

### `1+` — idx 47 / `1-` — idx 48
```
( n -- n±1 )
```
```forth
5 1+ .           \ 6
5 1- .           \ 4
```

### `2+` — idx 49 / `2-` — idx 50 / `2*` — idx 51 / `2/` — idx 52
```forth
10 2+ .          \ 12
10 2- .          \ 8
5 2* .           \ 10
10 2/ .          \ 5
```

### `abs` — idx 53
```
( n -- |n| )
```
```forth
-42 abs .        \ 42
42 abs .         \ 42
```

### `negate` — idx 54
```
( n -- -n )
```
```forth
7 negate .       \ -7
-3 negate .      \ 3
```

### `min` — idx 55 / `max` — idx 56
```
( n1 n2 -- min|max )
```
```forth
3 7 min .        \ 3
3 7 max .        \ 7
```

### `*/` — idx 312
```
( n1 n2 n3 -- (n1*n2)/n3 )
```
Produit intermédiaire en **i128** pour éviter le débordement.

```forth
1000000 1000000 3 */ .   \ 333333333333
\ sans */ : 1000000 1000000 * déborde en i64
```

### `*/mod` — idx 395
```
( n1 n2 n3 -- reste quotient )
```
```forth
10 7 3 */mod . .    \ quotient=23, reste=1
```

### `m*` — idx 394
```
( n1 n2 -- d )
```
Produit signé → double cellule `( lo hi )`.

```forth
1000000000 1000000000 m* . .   \ hi puis lo
```

### `um*` — idx 321
```
( u1 u2 -- ud )
```
Produit non signé → double cellule.

### `um/mod` — idx 322
```
( ud u1 -- reste quotient )
```
Division non signée d'une double cellule.

### `fm/mod` — idx 319
```
( d n -- reste quotient )
```
Division **floorée** : le reste a le même signe que le diviseur.

```forth
-7 0 s>d 2 fm/mod . .    \ quotient=-4 reste=1
```

### `sm/rem` — idx 320
```
( d n -- reste quotient )
```
Division **symétrique** (truncated) : le reste a le même signe que le dividende.

```forth
-7 0 s>d 2 sm/rem . .    \ quotient=-3 reste=-1
```

### `s>d` — idx 393
```
( n -- d )
```
Extension de signe vers double cellule.

```forth
42 s>d . .        \ 0 42
-1 s>d . .        \ -1 -1
```

### `4*` — idx 1846 / `4/` — idx 1847 / `8*` — idx 1848 / `8/` — idx 1849

```forth
10 4* .           \ 40
40 4/ .           \ 10
5 8* .            \ 40
40 8/ .           \ 5
```

### `²` — idx 377
```
( n -- n² )
```
Caractère Unicode `²`.

```forth
7 ² .             \ 49
```

---

## 3.2 Manipulation de pile

### `dup` — idx 5
```
( n -- n n )
```
```forth
42 dup . .        \ 42 42
```

### `drop` — idx 6
```
( n -- )
```
```forth
1 2 3 drop . .    \ 2 1
```

### `swap` — idx 7
```
( a b -- b a )
```
```forth
1 2 swap . .      \ 1 2
```

### `over` — idx 8
```
( a b -- a b a )
```
```forth
1 2 over . . .    \ 1 2 1
```

### `rot` — idx 9
```
( a b c -- b c a )
```
```forth
1 2 3 rot . . .   \ 1 3 2
```

### `-rot` — idx 38
```
( a b c -- c a b )
```
```forth
1 2 3 -rot . . .  \ 2 1 3
```

### `nip` — idx 39
```
( a b -- b )
```
```forth
1 2 nip .         \ 2
```

### `tuck` — idx 40
```
( a b -- b a b )
```
```forth
1 2 tuck . . .    \ 2 1 2
```

### `2dup` — idx 41
```
( a b -- a b a b )
```
```forth
3 4 2dup . . . .  \ 4 3 4 3
```

### `2drop` — idx 42
```
( a b -- )
```
```forth
1 2 3 4 2drop . . \ 2 1
```

### `2swap` — idx 43
```
( a b c d -- c d a b )
```
```forth
1 2 3 4 2swap . . . .  \ 2 1 4 3
```

### `2over` — idx 44
```
( a b c d -- a b c d a b )
```

### `?dup` — idx 45
```
( n -- n n | 0 )
```
Duplique seulement si non nul.

```forth
5 ?dup . .        \ 5 5
0 ?dup .          \ 0
```

### `pick` — idx 46
```
( xn ... x0 n -- xn ... x0 xn )
```
```forth
10 20 30 0 pick .    \ 30 (= dup)
10 20 30 1 pick .    \ 20 (= over)
10 20 30 2 pick .    \ 10
```

### `depth` — idx 436
```
( -- n )
```
```forth
1 2 3 depth .     \ 3
```

### `roll` — idx 1841
```
( xu ... x0 u -- xu-1 ... x0 xu )
```
```forth
10 20 30 40 2 roll .   \ 20 (élément à profondeur 2 remonté)
```

### `.s` — idx 150
```
( -- )
```
Affiche la pile sans la modifier.

```forth
1 2 3 .s          \ <3> 1 2 3
```

### `pile` — idx 36
```
( -- )
```
Alias francophone de `.s`.

```forth
10 20 pile        \ Pile: [10, 20]
```

---

## 3.3 Comparaisons

### `=` — idx 37
```
( a b -- flag )
```
```forth
3 3 = .           \ -1  (vrai)
3 4 = .           \ 0   (faux)
```

### `<>` — idx 58
```
( a b -- flag )
```
```forth
3 4 <> .          \ -1
3 3 <> .          \ 0
```

### `<` — idx 59 / `>` — idx 60 / `<=` — idx 61 / `>=` — idx 62
```forth
3 5 < .           \ -1
5 3 < .           \ 0
3 3 <= .          \ -1
```

### `0=` — idx 63 / `0<>` — idx 64 / `0<` — idx 65 / `0>` — idx 66
```forth
0 0= .            \ -1
5 0= .            \ 0
-3 0< .           \ -1
5 0> .            \ -1
```

### `u<` — idx 392 / `u>` — idx 1832
```
( u1 u2 -- flag )
```
Comparaison **non signée** :

```forth
-1 1 u< .         \ 0 (-1 = 0xFFFF... est grand en non signé)
1 -1 u< .         \ -1
```

### `within` — idx 1833
```
( n lo hi -- flag )
```
Vrai si `lo ≤ n < hi` (arithmétique non signée circulaire).

```forth
5 3 8 within .    \ -1
2 3 8 within .    \ 0
8 3 8 within .    \ 0 (borne haute exclue)
```

---

## 3.4 Logique binaire

### `and` — idx 67 / `or` — idx 68 / `xor` — idx 69
```forth
255 15 and .      \ 15
240 15 or .       \ 255
255 15 xor .      \ 240
```

### `invert` — idx 70
```
( n -- ~n )
```
```forth
0 invert .        \ -1
-1 invert .       \ 0
```

### `lshift` — idx 71 / `rshift` — idx 72
```forth
1 8 lshift .      \ 256
256 4 rshift .    \ 16
```

> `rshift` est un décalage **logique** (non signé).

---

## 3.5 Mémoire cellulaire

### `@` — idx 10 / `!` — idx 11
```
( addr -- val )   @
( val addr -- )   !
```
```forth
variable compteur
42 compteur !
compteur @ .      \ 42
```

### `+!` — idx 113
```
( n addr -- )
```
```forth
variable total
100 total !
25 total +!
total @ .         \ 125
```

### `2@` — idx 390 / `2!` — idx 391
```
( addr -- x1 x2 )    2@
( x1 x2 addr -- )    2!
```
```forth
variable paire  1 allot  \ réserve 2 cellules
10 20 paire 2!
paire 2@ . .     \ 20 10
```

### `cell` — idx 313
```
( -- 1 )
```
```forth
cell .            \ 1
```

### `cell+` — idx 152 / `cells` — idx 153 / `aligned` — idx 154
```forth
100 cell+ .       \ 101
5 cells .         \ 5  (identité)
100 aligned .     \ 100 (identité)
```

### `char+` — idx 155 / `chars` — idx 156
```forth
100 char+ .       \ 101
5 chars .         \ 5  (identité)
```

### `>body` — idx 317
```
( xt -- addr )
```
```forth
create tableau 10 allot
' tableau >body .   \ adresse des données
```

---

## 3.6 Mémoire octets / mots / longs

### `c@` — idx 73 / `c!` — idx 74
```
( addr -- u8 )     c@
( u8 addr -- )     c!
```
Lit/écrit l'octet bas d'une cellule. En dehors de `memory[]` → MMIO natif.

```forth
variable buf
65 buf c!         \ stocke 'A'
buf c@ emit       \ affiche A
```

### `w@` — idx 75 / `w!` — idx 76
```
( addr -- u16 )    w@
( u16 addr -- )    w!
```
```forth
variable x
12345 x w!
x w@ .            \ 12345
```

### `l@` — idx 77 / `l!` — idx 78
```
( addr -- u32 )    l@
( u32 addr -- )    l!
```
```forth
variable y
100000 y l!
y l@ .            \ 100000
```

---

## 3.7 Mémoire bloc

### `fill` — idx 79
```
( addr n byte -- )
```
Remplit `n` cellules avec `byte & 0xFF`.

```forth
here 10 42 fill   \ remplit 10 cellules avec 42
```

### `cmove` — idx 80
```
( src dest n -- )
```
Copie `n` cellules avec gestion du recouvrement.

```forth
variable src  variable dst
here 10 65 fill    \ 'A' partout
src here !         \ src pointe ici
```

### `move` — idx 158
```
( src dest n -- )
```
Comme `cmove` avec fallback natif pour adresses hors `memory[]`.

### `erase` — idx 159
```
( addr n -- )
```
Met à zéro `n` cellules.

```forth
here 100 erase
```

### `blank` — idx 314
```
( addr n -- )
```
Remplit de `32` (espace).

```forth
pad 80 blank      \ pad rempli d'espaces
```

---

## 3.8 Pile de retour

### `>r` — idx 116 / `r>` — idx 117 / `r@` — idx 118
```
( n -- ) ( R: -- n )      >r
( -- n ) ( R: n -- )      r>
( -- n ) ( R: n -- n )    r@
```
```forth
: test  10 >r  r@ .  r> . ;
test              \ 10 10
```

### `2>r` — idx 378 / `2r>` — idx 379 / `2r@` — idx 1842
```forth
: test2  1 2 2>r  2r@ . .  2r> . . ;
test2             \ 2 1 2 1
```

### `unloop` — idx 380
```
( -- ) ( R: lim idx -- )
```
Retire une frame de `loop_rstack` pour sortir proprement d'une boucle DO..LOOP avec `exit`.

```forth
: cherche  10 0 do  i 5 = if  unloop exit  then  loop ;
```

---

## 3.9 Boucles indexées

### `i` — idx 114 / `j` — idx 115
```
( -- idx )
```

> **Note** : `loop_rstack` est **séparé** de `rstack`. Les appels de mots n'interfèrent pas.

```forth
: table
    3 0 do
        3 0 do
            i . j . cr
        loop
    loop ;
table
\ 0 0 / 1 0 / 2 0 / 0 1 / 1 1 / ...
```

### Structures de boucle (compilées)

```forth
\ DO .. LOOP
10 0 do  i .  loop       \ 0 1 2 3 4 5 6 7 8 9

\ DO .. +LOOP
20 0 do  i .  3 +loop    \ 0 3 6 9 12 15 18

\ ?DO .. LOOP (ne boucle pas si limit=start)
0 0 ?do  i .  loop       \ (rien)

\ LEAVE
10 0 do  i dup . 5 = if leave then loop  \ 0 1 2 3 4 5
```

---

## 3.10 Sortie texte

### `.` — idx 22
```
( n -- )
```
Affiche `n` suivi d'un espace. En base 16 → `0xHEX`.

```forth
42 .              \ 42
hex 255 .         \ 0xFF
decimal
```

### `u.` — idx 84
```
( u -- )
```
```forth
-1 u. cr          \ 18446744073709551615 (u64 max)
```

### `cr` — idx 35
```
( -- )
```
```forth
." ligne 1" cr ." ligne 2"
```

### `space` — idx 81 / `spaces` — idx 82
```forth
42 . space 43 .   \ 42  43
10 spaces         \ 10 espaces
```

### `emit` — idx 83
```
( char -- )
```
```forth
65 emit           \ A
10 emit           \ saut de ligne
```

### `type` — idx 119
```
( addr len -- )
```
Affiche `len` caractères depuis `memory[addr..]`.

```forth
s" Bonjour" type  \ Bonjour
```

### `.r` — idx 1834
```
( n width -- )
```
```forth
42 10 .r          \         42
```

### `u.r` — idx 1835
```
( u width -- )
```
Version non signée alignée à droite.

### `d.` — idx 403 / `ud.` — idx 402
```forth
100000 0 d.       \ 100000  (double cellule signée)
```

---

## 3.11 Sortie numérique formatée (PNO)

### `<#` — idx 396 / `#` — idx 397 / `#s` — idx 398 / `hold` — idx 399 / `sign` — idx 400 / `#>` — idx 401

```forth
: .prix ( n -- )
    dup abs 0 <# # # 44 hold #s rot sign #> type ;

1234 .prix        \ 12,34
-567 .prix        \ -5,67
```

### `holds` — idx 1836
```
( addr len -- )
```
Insère une chaîne entière dans la zone PNO.

```forth
: euros ( n -- )
    0 <# s" EUR" holds #s #> type ;
42 euros          \ 42EUR
```

---

## 3.12 Entrée clavier

### `touche` / `key` — idx 17 / 404
```
( -- char )
```
**Bloquant** : attend une touche.

```forth
." Appuie: " key emit cr
```

### `touche?` — idx 18
```
( -- char|0 )
```
**Non bloquant** : retourne le caractère ou `0`.

```forth
begin touche? dup 0<> until emit
```

### `key?` — idx 405
```
( -- flag )
```
Retourne un **flag** (`-1`/`0`), pas le caractère.

```forth
key? if key emit then
```

### `accept` — idx 406
```
( c-addr +n1 -- +n2 )
```
Édition interactive avec backspace/escape.

```forth
pad 80 accept     \ l'utilisateur tape...
pad swap type     \ affiche ce qui a été tapé
```

### `refill` — idx 331
```
( -- flag )
```
Lit une ligne complète au clavier.

```forth
refill if source type then
```

### `touche:inject` — idx 407
```
( char -- )
```
Injecte un caractère dans la file clavier (pour les tests).

```forth
65 touche:inject  \ injecte 'A'
key emit          \ affiche A
```

---

## 3.13 Souris

### `souris` — idx 19
```
( -- x y btn )
```
```forth
souris . . .      \ btn y x
```

### `souris?` — idx 32
```
( -- flag )
```
```forth
souris? if ." Souris détectée" then
```

### `set-cursor` — idx 372
```
( x y -- )
```
```forth
100 200 set-cursor
```

### `mouse-auto` — idx 373
```
( flag -- )
```
```forth
0 mouse-auto      \ désactive le pilotage auto
-1 mouse-auto     \ réactive
```

### `set-buttons` — idx 374
```
( btn -- )
```
Bit 0 = gauche, bit 1 = droit.

### `mouse:set-accel` — idx 1160
```
( speed_f threshold -- )
```
```forth
2 i>f 5 mouse:set-accel   \ accélération ×2, seuil 5 pixels
```

### `mouse:double-click` / `mouse:double-click!` — idx 1161 / 1162
```forth
mouse:double-click .     \ affiche le délai actuel en ms
300 mouse:double-click!  \ fixe à 300 ms
```

---

## 3.14 Canvas Forth

Le canvas est une surface off-screen (par défaut 400×300) utilisée pour le dessin 2D.

### `pixel` — idx 12
```
( x y color -- )
```
```forth
255 0 0 couleur   \ rouge
100 50 pixel      \ erreur: il manque la couleur !

\ correct :
100 50  255 0 0 couleur  pixel
```

### `rect` — idx 13
```
( x y w h color -- )
```
```forth
10 10 100 50  0 255 0 couleur  rect    \ rectangle vert
```

### `ligne` — idx 14
```
( x1 y1 x2 y2 color -- )
```
```forth
0 0 200 150  255 255 255 couleur  ligne
```

### `effacer` — idx 15
```
( color -- )
```
```forth
0 0 0 couleur effacer     \ fond noir
```

### `couleur` — idx 16
```
( r g b -- color )
```
Compose `0x00RRGGBB`.

```forth
255 128 0 couleur .       \ couleur orange
```

### `rect-outline` — idx 327
```
( x y w h color -- )
```
Rectangle vide (contour seulement).

```forth
50 50 100 80  255 255 255 couleur  rect-outline
```

### `fb-text` — idx 326
```
( x y addr len color scale -- )
```
```forth
10 10  s" Hello"  255 255 255 couleur  2  fb-text
```

### `canvas-resize` — idx 325
```
( w h -- )
```
```forth
800 600 canvas-resize
```

### `fb-swap` — idx 122
```
( -- )
```
Copie le canvas vers le framebuffer GOP natif.

```forth
0 0 0 couleur effacer
100 100 50 50 255 0 0 couleur rect
fb-swap           \ résultat visible à l'écran
```

### `fb-size` — idx 121
```
( -- w h )
```
```forth
fb-size . .       \ hauteur largeur du framebuffer GOP
```

### `fullscreen-mode` — idx 323
```
( addr len -- )
```
```forth
: ma-frame
    0 0 0 couleur effacer
    ticks 200 mod  100  255 0 0 couleur pixel
    fb-swap ;
s" ma-frame" fullscreen-mode
```

### `fullscreen-off` — idx 324
```
( -- )
```
```forth
fullscreen-off    \ retour au bureau
```

---

## 3.15 Framebuffer natif

Accès direct au framebuffer GOP sans passer par le canvas.

### `fb:pixel` — idx 28 / `fb:rect` — idx 29 / `fb:line` — idx 30 / `fb:text` — idx 31

```forth
100 200  255 0 0 couleur  fb:pixel
0 0 800 600  0 0 0 couleur  fb:rect    \ fond noir
10 10 65  255 255 255 couleur  fb:text  \ caractère 'A'
```

### `fb:blit` — idx 188
```
( src_x src_y w h dst_x dst_y -- )
```
```forth
0 0 100 100 200 200 fb:blit    \ copie zone 100x100
```

### GOP Info

```forth
gfb-addr .        \ adresse physique du framebuffer
gfb-width .       \ largeur
gfb-height .      \ hauteur
gfb-stride .      \ stride en pixels
gfb-bpp .         \ 32
gfb-pixel-format . \ 0 = BGR
```

---

## 3.16 GPU accéléré

```forth
gpu:init . cr                   \ -1 si succès
800 600 gpu:modeset . cr        \ change résolution
100 100 200 150  255 0 0 couleur  gpu:fill
gpu:flip                        \ affiche
gpu:resolution . .              \ h w
```

| Idx | Mot | Signature |
|---:|---|---|
| 230 | `gpu:init` | `( -- flag )` |
| 231 | `gpu:info` | `( -- )` |
| 232 | `gpu:modeset` | `( w h -- flag )` |
| 233 | `gpu:fill` | `( x y w h color -- )` |
| 234 | `gpu:blit` | `( sx sy w h dx dy -- )` |
| 235 | `gpu:flip` | `( -- )` |
| 236 | `gpu:vsync` | `( -- )` |
| 237 | `gpu:fb-addr` | `( -- addr )` |
| 238 | `gpu:fb-stride` | `( -- n )` |
| 239 | `gpu:cursor` | `( x y -- )` |
| 240 | `gpu:accel?` | `( -- flag )` |
| 241 | `gpu:resolution` | `( -- w h )` |
| 280 | `gpu:line` | `( x1 y1 x2 y2 color -- )` |
| 281 | `gpu:blend` | `( x y w h color alpha -- )` |
| 282 | `gpu:text` | `( x y addr len color scale -- )` |
| 283 | `gpu:cursor-set` | `( addr w h hot_x hot_y -- )` |

---

## 3.17 GPU multi-écran

```forth
gpu:outputs .                      \ nombre de sorties
0 gpu:output-info . . .           \ w h enabled
1 1920 1080 gpu:output-enable .   \ active sortie 1
1 gpu:output-flip                  \ affiche sur sortie 1
```

| Idx | Mot | Signature |
|---:|---|---|
| 242 | `gpu:outputs` | `( -- n )` |
| 243 | `gpu:select-output` | `( idx -- flag )` |
| 244 | `gpu:output-enable` | `( idx w h -- flag )` |
| 245 | `gpu:output-flip` | `( idx -- )` |
| 246 | `gpu:output-fb` | `( idx -- addr stride )` |
| 247 | `gpu:output-info` | `( idx -- w h enabled )` |
| 248 | `gpu:output-edid` | `( idx -- valid )` |
| 249 | `gpu:output-disable` | `( idx -- )` |

---

## 3.18 Dessin vectoriel avancé

```forth
\ Cercle plein rouge
200 150 50  255 0 0 couleur  gfx:fill-circle

\ Ellipse
200 150 80 40  0 255 0 couleur  gfx:ellipse

\ Bézier
10 10 100 200 300 50  255 255 0 couleur  gfx:bezier

\ Dégradé horizontal
0 0 400 300  255 0 0 couleur  0 0 255 couleur  0  gfx:gradient

\ Rectangle arrondi
50 50 200 100 15  128 128 255 couleur  gfx:rounded-rect

\ Clipping
100 100 200 200 gfx:clip-set
\ ... dessins limités à cette zone ...
gfx:clip-clear
```

| Idx | Mot | Signature |
|---:|---|---|
| 530 | `gfx:circle` | `( cx cy r color -- )` |
| 531 | `gfx:fill-circle` | `( cx cy r color -- )` |
| 532 | `gfx:ellipse` | `( cx cy rx ry color -- )` |
| 533 | `gfx:arc` | `( cx cy r start end color -- )` |
| 534 | `gfx:polygon` | `( pts_addr n color -- )` |
| 535 | `gfx:bezier` | `( x1 y1 cx cy x2 y2 color -- )` |
| 536 | `gfx:gradient` | `( x y w h c1 c2 dir -- )` |
| 537 | `gfx:alpha-blend` | `( x y w h src_addr alpha -- )` |
| 538 | `gfx:clip-set` | `( x y w h -- )` |
| 539 | `gfx:clip-clear` | `( -- )` |
| 549 | `gfx:rounded-rect` | `( x y w h r color -- )` |
| 550 | `gfx:shadow` | `( x y w h blur color -- )` |
| 1140 | `gfx:triangle` | `( x1 y1 x2 y2 x3 y3 color -- )` |
| 1142 | `gfx:polygon-fill` | `( pts_addr n color -- )` |
| 1143 | `gfx:aa-line` | `( x1 y1 x2 y2 color alpha -- )` |
| 1144 | `gfx:blur` | `( x y w h radius -- )` |

---

## 3.19 Images et sprites

```forth
\ Charger une image depuis un fichier
s" /logo.bmp" gfx:image-load-file  ( img_id w h )
." Image: " . ." x" . cr           \ affiche dimensions
100 50 gfx:image-draw               \ dessine à (100,50)

\ Mise à l'échelle
0 dup 400 300 gfx:image-scale       \ dessine en 400x300

\ Nettoyage
gfx:image-free
```

| Idx | Mot | Signature |
|---:|---|---|
| 540 | `gfx:sprite-load` | `( ptr w h -- sprite_id )` |
| 541 | `gfx:sprite-draw` | `( sprite_id x y -- )` |
| 542 | `gfx:sprite-free` | `( sprite_id -- )` |
| 545 | `gfx:image-decode` | `( ptr len -- img_id w h )` |
| 546 | `gfx:image-draw` | `( img_id x y -- )` |
| 547 | `gfx:image-scale` | `( img_id x y w h -- )` |
| 548 | `gfx:image-free` | `( img_id -- )` |
| 551 | `gfx:image-load-file` | `( path_addr path_len -- img_id w h )` |
| 552 | `gfx:image-info` | `( img_id -- w h )` |
| 553 | `gfx:image-pixel` | `( img_id x y -- color )` |

---

## 3.20 Window Manager

```forth
\ Créer une fenêtre
100 100 400 300 s" Mon App" 0  win:create  ( wid )
constant ma-fenetre

ma-fenetre win:show

\ Obtenir le framebuffer de la fenêtre
ma-fenetre win:fb   ( addr stride w h )

\ Boucle événements
: event-loop
    begin
        ma-fenetre win:event   ( type x y key )
        over over over
        ." evt=" . ."  x=" . ."  y=" . ."  key=" . cr
        \ type 5 = close
        3 pick 5 =
    until
    2drop 2drop ;

\ Nettoyage
ma-fenetre win:destroy
```

### Types d'événements (`win:event`)

| Code | Type |
|---:|---|
| 0 | None |
| 1 | MouseDown |
| 2 | MouseUp |
| 3 | MouseMove |
| 4 | KeyDown |
| 5 | Close |
| 6 | Focus |
| 7 | Unfocus |
| 8 | Resize |

| Idx | Mot | Signature |
|---:|---|---|
| 500 | `win:create` | `( x y w h title_addr title_len flags -- wid )` |
| 501 | `win:destroy` | `( wid -- )` |
| 502 | `win:move` | `( wid x y -- )` |
| 503 | `win:resize` | `( wid w h -- )` |
| 504 | `win:show` | `( wid -- )` |
| 505 | `win:hide` | `( wid -- )` |
| 506 | `win:focus` | `( wid -- )` |
| 507 | `win:title!` | `( wid addr len -- )` |
| 508 | `win:fb` | `( wid -- addr stride w h )` |
| 509 | `win:flip` | `( wid -- )` |
| 510 | `win:event` | `( wid -- type x y key )` |
| 511 | `win:list` | `( -- n wid1 wid2 ... )` |
| 512–520 | `win:raise` .. `win:drag-end` | voir §3.20 référence complète |
| 1100–1106 | `win:grab` .. `win:border` | avancé |

---

## 3.21 Widgets GUI

```forth
\ Bouton (via mot spécial du compilateur)
\ button-push est un mot [C]

\ Textfield
10 10 200 25 textfield:

\ Liste
10 50 200 100 list:
s" Item 1" list-add
s" Item 2" list-add
s" Item 3" list-add

\ Checkbox
10 160 20 20 s" Activer" 0 checkbox:  constant cb1
cb1 checkbox? .    \ 0 ou -1

\ Slider
10 200 200 20 0 100 slider:  constant sl1
sl1 slider@ .      \ valeur actuelle

\ Label
10 230  255 255 255 couleur  s" Mon texte" label:

\ Dessiner les widgets dans une zone
0 0 400 300 widgets-draw

\ Nettoyer
widgets-clear
```

| Idx | Mot | Signature |
|---:|---|---|
| 166 | `widgets-draw` | `( wx wy ww wh -- )` |
| 167 | `textfield:` | `( x y w h -- )` |
| 168 | `list:` | `( x y w h -- )` |
| 169 | `list-add` | `( addr len -- )` |
| 170 | `widgets-clear` | `( -- )` |
| 1130 | `scrollbar:` | `( x y w h orient -- wid )` |
| 1131 | `scrollbar:pos` | `( wid -- pos max )` |
| 1132 | `checkbox:` | `( x y w h label_addr label_len state -- wid )` |
| 1133 | `checkbox?` | `( wid -- flag )` |
| 1134 | `radio:` | `( x y w h group label_addr label_len state -- wid )` |
| 1135 | `label:` | `( x y color addr len -- )` |
| 1136 | `slider:` | `( x y w h min max -- wid )` |
| 1137 | `slider@` | `( wid -- val )` |
| 1138 | `radio?` | `( wid -- flag )` |

---

## 3.22 Dialogues modaux

```forth
s" Info" s" Opération terminée !" dlg:msg drop

s" Confirmer" s" Sauvegarder ?" dlg:yesno
if  ." Oui" cr  else  ." Non" cr  then

s" /docs" dlg:file-open
dup if  type cr  else  2drop ." Annulé" cr  then
```

| Idx | Mot | Signature |
|---:|---|---|
| 1110 | `dlg:msg` | `( title_addr tl msg_addr ml -- wid )` |
| 1111 | `dlg:yesno` | `( title_addr tl msg_addr ml -- choice )` |
| 1112 | `dlg:file-open` | `( path_addr pl -- addr len )` |

---

## 3.23 Menus popup

```forth
menu:create constant mon-menu

mon-menu s" Copier"  ' ma-copie  menu:add
mon-menu s" Coller"  ' mon-colle menu:add
mon-menu s" Quitter" ' bye       menu:add

\ Afficher le menu à la position souris
souris drop  mon-menu -rot menu:popup
```

| Idx | Mot | Signature |
|---:|---|---|
| 1120 | `menu:create` | `( -- mid )` |
| 1121 | `menu:add` | `( mid label_addr label_len xt -- )` |
| 1122 | `menu:popup` | `( mid x y -- )` |

---

## 3.24 Presse-papiers

```forth
s" Texte copié" clipboard:set
clipboard:has if
    clipboard:get type cr
then
```

| Idx | Mot | Signature |
|---:|---|---|
| 1150 | `clipboard:set` | `( addr len -- )` |
| 1151 | `clipboard:get` | `( -- addr len )` |
| 1152 | `clipboard:has` | `( -- flag )` |

---

## 3.25 Thème GUI

```forth
0 theme:set         \ thème sombre
1 theme:set         \ thème clair

\ Couleurs personnalisées : fg bg highlight button selection
$FFFFFF $1A1A2E $E94560 $16213E $0F3460  theme:colors
```

| Idx | Mot | Signature |
|---:|---|---|
| 1165 | `theme:set` | `( thid -- )` |
| 1166 | `theme:colors` | `( fg bg hl btn sel -- )` |

---

## 3.26 Compilateur et interpréteur

### Définitions

```forth
\ Définition simple
: carre  ( n -- n² )  dup * ;
5 carre .             \ 25

\ Définition anonyme
:noname  dup * ;      \ ( -- xt )
5 swap execute .      \ 25

\ Récursion
: fact ( n -- n! )
    dup 1 <= if drop 1 else dup 1- recurse * then ;
10 fact .             \ 3628800
```

### Variables, constantes, values

```forth
variable compteur
0 compteur !
compteur @ 1+ compteur !

42 constant reponse
reponse .             \ 42

100 value seuil
seuil .               \ 100
200 to seuil
seuil .               \ 200
```

### Defer

```forth
defer afficher
: afficher-dec  . ;
: afficher-hex  hex . decimal ;

' afficher-dec is afficher
42 afficher           \ 42
' afficher-hex is afficher
42 afficher           \ 0x2A
```

### Create / Does>

```forth
: tableau:  ( n -- )
    create  dup , 0 do 0 , loop
    does>  ( idx -- addr )  swap 1+ + ;

5 tableau: mon-tab
42 0 mon-tab !
42 0 mon-tab @ .     \ 42
```

### Immediate / Postpone

```forth
: [salut]  immediate  ." Salut compilé!" cr ;
\ [salut] s'exécute pendant la compilation

: mon-if  postpone if ; immediate
\ mon-if compile le même code que IF
```

### Compilation conditionnelle

```forth
[defined] gpu:init [if]
    ." GPU disponible" cr
[else]
    ." Pas de GPU" cr
[then]
```

### Structures de contrôle

```forth
\ IF / ELSE / THEN
: signe ( n -- )
    dup 0> if ." positif"
    else dup 0< if ." négatif"
    else ." nul"
    then then drop ;

\ BEGIN / UNTIL
: countdown  10 begin dup . 1- dup 0= until drop ;

\ BEGIN / WHILE / REPEAT
: attendre-touche
    begin key? while key emit repeat ;

\ CASE / OF / ENDOF / ENDCASE
: decode ( n -- )
    case
        1 of ." un" endof
        2 of ." deux" endof
        3 of ." trois" endof
        ." autre"
    endcase ;
```

### Chaînes compilées

```forth
." Hello World" cr

s" une chaîne"          \ ( addr len )
type cr

s\" tab:\there\n"       \ avec échappements

c" counted"             \ ( c-addr ) chaîne comptée
count type cr

," une chaîne comptée"  \ compile dans le dictionnaire
```

### Primitives de compilation

| Idx | Mot | Signature |
|---:|---|---|
| 100 | `state` | `( -- addr )` |
| 101 | `]` | `( -- )` passe en compilation |
| 102 | `execute` | `( xt -- )` |
| 103 | `find` | `( c-addr -- c-addr 0 | xt 1 | xt -1 )` |
| 104 | `literal` | `( n -- )` compile un littéral — **IMMEDIATE** |
| 318 | `evaluate` | `( addr len -- )` |

### Structures de données

```forth
\ Buffer
256 buffer: mon-buf
65 mon-buf c!
mon-buf c@ emit       \ A

\ Struct
struct
    field .x
    field .y
    field .color
end-struct point-size

create pt1  point-size allot
42 pt1 .x !
100 pt1 .y !
pt1 .x @ .            \ 42

\ Enum
0 enum ROUGE
enum VERT
enum BLEU
ROUGE .                \ 0
BLEU .                 \ 2

\ Synonym
synonym copie dup      \ copie = alias de dup

\ Marker
marker ici
\ ... code temporaire ...
ici                    \ restaure l'état d'avant
```

---

## 3.27 Chaînes (runtime)

### `count` — idx 290
```
( c-addr -- addr len )
```
```forth
c" hello" count type    \ hello
```

### `compare` — idx 291
```
( addr1 len1 addr2 len2 -- n )
```
```forth
s" abc" s" abd" compare .   \ -1 (abc < abd)
s" abc" s" abc" compare .   \ 0
```

### `search` — idx 292
```
( addr1 len1 addr2 len2 -- addr3 len3 flag )
```
```forth
s" hello world" s" world" search
if type cr           \ world
else 2drop ." pas trouvé" cr then
```

### `word` — idx 408
```
( char -- c-addr )
```
```forth
32 word count type    \ parse le prochain token
```

### `>number` — idx 409
```
( ud addr len -- ud' addr' len' )
```
```forth
0 0  s" 12345" >number
2drop d.              \ 12345
```

---

## 3.28 Source et parsing

```forth
source type cr             \ affiche le buffer source courant

parse-name type cr         \ extrait le prochain token

32 parse type cr           \ parse jusqu'à l'espace

>in @ .                    \ position de parsing courante

source-id .                \ 0=terminal, -1=evaluate
```

### `save-input` / `restore-input` — idx 1837 / 1838

```forth
save-input            \ ( x3 x2 x1 3 )
\ ... parse ailleurs ...
restore-input drop    \ restaure la position
```

### `unused` — idx 1840
```
( -- u )
```
```forth
unused . ." cellules libres" cr
```

---

## 3.29 Vocabulaires

```forth
vocabulary graphique
also graphique definitions

: pixel-rouge  255 0 0 couleur pixel ;

only forth definitions

\ pixel-rouge n'est plus visible ici (sauf avec also graphique)
also graphique
pixel-rouge           \ maintenant accessible
```

| Idx | Mot | Signature |
|---:|---|---|
| 334 | `also` | `( -- )` |
| 335 | `only` | `( -- )` |
| 336 | `forth` | `( -- )` |
| 337 | `definitions` | `( -- )` |
| 338 | `set-search-order` | `( vocab_idx -- )` |

---

## 3.30 Exceptions

### `throw` — idx 199
```
( code -- )
```
```forth
: safe-div ( a b -- q )
    dup 0= if -10 throw then / ;

' safe-div catch
if ." Erreur!" cr else ." OK" cr then
```

### Structures try/catch/endtry (compilées)

```forth
: test-exception
    try
        ." Essai..." cr
        -1 throw
    catch
        ." Attrapé : " . cr
    endtry ;
test-exception        \ Essai... / Attrapé : -1
```

### `abort` — idx 419
```forth
: vérifier ( n -- )
    0< if abort then ;
-1 vérifier           \ vide tout, revient à l'interpréteur
```

### `abort"` (compilateur)
```forth
: diviser ( a b -- q )
    dup 0= abort" Division par zéro!"
    / ;
```

### `quit` — idx 437
```forth
quit    \ conserve la pile de données, réinitialise le reste
```

---

## 3.31 Variables locales

```forth
: distance { x1 y1 x2 y2 -- d }
    x2 x1 - ²
    y2 y1 - ²
    + i>f fsqrt ;

0 0 3 4 distance f.    \ 5.000000

\ Avec locaux supplémentaires initialisés à 0
: compute { a b -- r / temp }
    a b + to temp
    temp ² ;
```

- `{ ... }` déclare les locaux
- `--` ou `/` sépare paramètres et locaux initialisés à 0
- `to NOM` écrit dans un local (priorité sur les values)

---

## 3.32 Fichiers FAT32 directs

```forth
\ Lire un fichier
here 65536 s" /docs/readme.txt" file-read
dup 0> if
    here swap type cr
else
    drop ." Erreur lecture" cr
then

\ Écrire
s" Hello!" s" /test.txt" file-write .

\ Vérifier l'existence
s" /boot.fth" file-exists if ." Trouvé" then

\ Taille
s" /image.bmp" file-size .

\ Lister
s" /" file-list
```

| Idx | Mot | Signature |
|---:|---|---|
| 565 | `file-read` | `( buf buf_len path_addr path_len -- n )` |
| 566 | `file-write` | `( addr len path_addr path_len -- n )` |
| 567 | `file-exists` | `( path_addr path_len -- flag )` |
| 568 | `file-size` | `( path_addr path_len -- size\|-1 )` |
| 569 | `file-list` | `( path_addr path_len -- )` |

---

## 3.33 FAT32 bas niveau

```forth
fat:info   \ ( -- bps spc fat_lba data_lba root_clus fat_sz nfats )
." Sectors/cluster: " . cr

fat:root-clus .         \ cluster racine

2 fat:read-entry .      \ valeur de la FAT pour cluster 2

2 fat:eoc? .            \ est-ce la fin de chaîne ?
```

| Idx | Mot | Immediate |
|---:|---|---|
| 254 | `fat:info` | non |
| 255 | `fat:root-clus` | non |
| 256 | `fat:cluster-lba` | non |
| 257 | `fat:read-entry` | non |
| 258 | `fat:write-entry` | **oui** |
| 259 | `fat:read-cluster` | non |
| 260 | `fat:write-cluster` | **oui** |
| 261 | `fat:alloc-cluster` | **oui** |
| 262 | `fat:alloc-chain` | **oui** |
| 263 | `fat:free-chain` | **oui** |
| 264 | `fat:dir-entries` | non |
| 265 | `fat:eoc?` | non |

---

## 3.34 VFS POSIX

```forth
\ Ouvrir / lire / fermer
s" /docs/readme.txt" 0 open    \ fd
dup pad 256 read               \ n octets lus
pad swap type cr
close

\ Écrire
s" /log.txt" 1 open   \ flags: 1=write
dup s" Log entry" rot swap write drop
close

\ Répertoire
s" /" readdir drop

\ Créer / supprimer
s" /nouveau" mkdir .
s" /ancien" unlink .

\ Monter un FS en RAM
s" /tmp" 0 mount .    \ 0=RamFs
```

| Idx | Mot | Signature |
|---:|---|---|
| 420 | `open` | `( path_addr path_len flags -- fd )` |
| 421 | `close` | `( fd -- )` |
| 422 | `read` | `( fd buf count -- n )` |
| 423 | `write` | `( fd buf count -- n )` |
| 424 | `seek` | `( fd offset whence -- new_pos )` |
| 425 | `stat` | `( path_addr path_len -- size mtime type )` |
| 426 | `readdir` | `( path_addr path_len -- n )` |
| 427 | `mkdir` | `( path_addr path_len -- flag )` |
| 428 | `unlink` | `( path_addr path_len -- flag )` |
| 429 | `mount` | `( path_addr path_len fs_type -- flag )` |
| 430 | `umount` | `( path_addr path_len -- flag )` |
| 431 | `sync` | `( -- )` |
| 432 | `dup-fd` | `( fd -- fd2 )` |
| 433 | `pipe` | `( -- read_fd write_fd )` |
| 434 | `fcntl` | `( fd cmd arg -- result )` |

---

## 3.35 Inclusion de fichiers

```forth
include /apps/monprog.fth
require /lib/utils.fth        \ inclus une seule fois

\ Depuis un programme
s" /lib/math.fth" included
```

---

## 3.36 Port I/O x86

> **Shadowing** : les versions 740–745 remplacent 87–92 via `lookup_word`.

```forth
$3F8 inb .        \ lit port série COM1
65 $3F8 outb      \ écrit 'A' sur COM1
```

| Idx | Mot | Signature |
|---:|---|---|
| 740 | `inb` | `( port -- u8 )` |
| 741 | `outb` | `( val port -- )` |
| 742 | `inw` | `( port -- u16 )` |
| 743 | `outw` | `( val port -- )` |
| 744 | `inl` | `( port -- u32 )` |
| 745 | `outl` | `( val port -- )` |

---

## 3.37 PCI

```forth
\ Scanner tous les périphériques
pci-scan . ." devices" cr

\ Info d'un device
0 pci-dev  . . . . . . .    \ bus dev func vid did class sub

\ Lire config PCI
0 0 0 0 pci:read-cfg32 .    \ vendor/device ID

\ Lire un BAR
0 0 0 0 pci:bar . .         \ addr size
```

| Idx | Mot | Signature |
|---:|---|---|
| 93 | `pci@` | `( bus dev func offset -- val )` |
| 94 | `pci!` | `( val bus dev func offset -- )` |
| 126 | `pci-scan` | `( -- count )` |
| 127 | `pci-dev` | `( idx -- bus dev func vid did class sub )` |
| 128 | `pci-name` | `( class sub -- ptr len )` |
| 139 | `pci-bar` | `( bus dev func barn -- addr size flag ... )` |
| 750–758 | `pci:read-cfg*` etc. | voir tableau §3.37 |

---

## 3.38 MMIO

```forth
\ Lecture MMIO 32-bit
$FEE00000 mmio@ .        \ registre APIC

\ Écriture
$B0 $FEE00000 mmio!

\ MMIO 8/16 bits
$FEE00010 mmio-b@ .
$1234 $FEE00020 mmio-w!
```

### Mémoire physique directe

```forth
$1000 phys@ .            \ lit 64 bits à l'adresse physique 0x1000
$DEADBEEF $2000 phys!    \ écrit
```

---

## 3.39 Mémoire physique / pages

```forth
mem-info . . .           \ total free used (en pages)

page-alloc .             \ alloue 1 page de 4 Ko
dup page-free            \ libère

10 page-allocn .         \ 10 pages contiguës

mem-dump                 \ ( addr count -- ) hex dump

mem:total . .            \ total-kb free-kb
```

### Allocation data-space

```forth
100 alloc .              \ réserve 100 cellules depuis here
heap-used .              \ octets utilisés dans le heap Rust
```

---

## 3.40 Mémoire virtuelle / pagination

```forth
vm:init .                \ initialise la pagination

\ Mapper une page
$200000 $200000 3 vm:map   \ vaddr=paddr, flags=3 (present+write)

\ Traduire adresse
$200000 vm:virt->phys .

\ Allocation de pages virtuelles
4 vm:alloc .             \ alloue 4 pages

cr3@ .                   \ table PML4 courante

\ Espace d'adressage séparé
as:new constant autre-as
autre-as as:switch
\ ... dans un autre espace ...
```

| Idx | Mot | Signature |
|---:|---|---|
| 700–729 | `vm:*`, `mmap`, `munmap`, etc. | voir tableau §3.40 |

---

## 3.41 ACPI / SMBIOS

```forth
acpi-rsdp .              \ adresse RSDP

\ Trouver la table APIC (signature "APIC" = 0x43495041)
$43495041 acpi-find
dup if acpi-hdr . . then

acpi-tables              \ ( -- n [addr]*n )

smbios-entry .           \ adresse table SMBIOS
```

---

## 3.42 APIC / IOAPIC

```forth
apic-base .              \ adresse base APIC (MSR 0x1B)

$FEC00000 0 ioapic-read .    \ lit registre 0 du I/O APIC
```

---

## 3.43 MSR / CPUID / TSC

```forth
\ CPUID
0 cpuid . . . .          \ eax ebx ecx edx — info fabricant

\ MSR
$1B msr@ . .             \ APIC Base — hi lo

\ TSC
rdtsc .                  \ timestamp counter
tsc:freq .               \ fréquence en kHz
```

---

## 3.44 IRQ

```forth
\ Enregistrer un handler Forth pour IRQ 1 (clavier)
: mon-handler  ." IRQ!" cr ;
1 ' mon-handler irq:attach .

\ Masquer/démasquer
1 irq:mask
1 irq:unmask

\ Acquitter
1 irq:ack
```

---

## 3.45 USB xHCI

```forth
usb:init .               \ -1 si OK

usb:devices              \ affiche les périphériques
\ ( -- slot port speed vid pid conf ... n )

usb:list                 \ rapport complet

\ Transfert control
1  $80 6 $0100 0  pad 18  usb:control .   \ GET_DESCRIPTOR
```

---

## 3.46 USB Mass Storage

```forth
usb:msd-probe .          \ nombre de périphériques MSD

0 usb:msd-info           \ ( -- slot bin bout lba_sz total_hi total_lo )
." LBA size: " . cr

\ Lire le secteur 0
0  0 1 here  usb:msd-read .
```

---

## 3.47 Clavier USB HID

```forth
kb-found if
    kb-poll drop
    kb-mods .             \ modificateurs (shift, ctrl, etc.)
    kb-readchar           \ ( -- char|0 )
    dup if emit else drop then
then
```

---

## 3.48 AHCI / SATA

```forth
ahci:init .              \ -1 si OK
ahci:drives .            \ nombre de disques

\ Lire 1 secteur du disque 0, LBA 0
0  0 1 here  ahci:read .
```

---

## 3.49 NVMe

```forth
nvme:init .
nvme:info                \ affiche capacité, taille LBA, etc.
nvme:lba-size .          \ taille d'un bloc
nvme:total-lbas .        \ nombre total de blocs

\ Lire
0  0 1 here  nvme:read .
```

---

## 3.50 Audio Intel HDA

```forth
hda-init .
hda-info                 \ affiche codec/widgets

\ Bip
440 500 hda-beep         \ La4, 500 ms

\ Volume
75 hda-volume

\ Jouer des données PCM
here 44100 hda-play .    \ addr len rate
hda-stop
```

---

## 3.51 Audio PCM streaming

```forth
44100 2 16 audio:format .    \ 44.1 kHz, stéréo, 16 bits

\ Écrire des samples
here 4096 audio:write .      \ retourne nb octets écrits

audio:queued .               \ combien en attente
audio:avail .                \ espace libre

0 audio:pause                \ play
-1 audio:pause               \ pause

\ Jouer un WAV
here 1000 wav:info           \ ( -- ch rate bits data_addr data_len )
here 1000 wav:play .

\ Bip synthétisé
440 200 beep:hz .            \ 440 Hz pendant 200 ms
```

---

## 3.52 I2C / tactile

```forth
i2c:status . .           \ found initialized

i2c:read . . . .         \ x y left right

i2c:gesture . . .        \ type dx dy
\ types: 0=None 1=Tap 2=Drag 3=Scroll 4=Pinch 5=Swipe 6=RightClick

i2c:contacts .           \ nombre de doigts
```

---

## 3.53 Réseau bas niveau

```forth
net:init .               \ -1 si OK
net:status .             \ -1 si link up
net:mac . .              \ lo hi (6 octets packés)
net:info                 \ affiche tout
net:cards .              \ nombre de cartes
```

---

## 3.54 Pile réseau IP/TCP/UDP

```forth
\ Configuration IP
192 168 1 100 net:ip!
255 255 255 0 net:mask!
192 168 1 1 net:gw!

net:ip@ . . . .         \ vérifie

\ DHCP automatique
net:dhcp .

\ Ping
8 8 8 8 net:ping .       \ ms ou -1

\ DNS
s" example.com" net:dns . . . .    \ a b c d

\ TCP
93 184 216 34  80  net:tcp-connect   \ ( -- sock|-1 )
dup s" GET / HTTP/1.0\r\n\r\n" rot net:tcp-send .
dup pad 4096 net:tcp-recv            \ ( -- actual )
pad swap type cr
net:tcp-close

\ UDP
10 0 0 1  5000 1234  here 100  net:udp-send .
here 4096 net:udp-recv . . .   \ actual ip port
```

---

## 3.55 Réseau avancé / serveur

```forth
\ Serveur TCP
8080 5 net:listen        \ ( -- sock )
dup net:accept           \ ( -- sock2 ip port )
." Connexion de " . . . cr
dup pad 1024 net:tcp-recv
pad swap type
s" HTTP/1.0 200 OK\r\n\r\nHello!" rot net:tcp-send drop
net:tcp-close

\ Socket UDP
0 net:socket             \ type 0=UDP
dup 5000 net:bind .      \ bind port 5000
dup pad 1024 net:recv-from . . .   \ n ip port
```

---

## 3.56 HTTP

```forth
s" example.com" s" /" net:http-get
." Status: " . cr
dup if type cr else 2drop then

s" api.example.com" s" /data" s" {\"key\":\"val\"}" http-post
." Status: " . cr
type cr

s" Content-Type: application/json\r\n" http:headers
```

---

## 3.57 Flottants SSE2

Les flottants sont stockés comme **bits f64 dans i64** sur la pile unifiée.

### Arithmétique

```forth
3 i>f 4 i>f f+ f.        \ 7.000000
10 i>f 3 i>f f/ f.       \ 3.333333
2 i>f fsqrt f.            \ 1.414214
```

### Trigonométrie

```forth
fpi 4 i>f f/ fsin f.      \ sin(π/4) ≈ 0.707107
fpi fcos f.                \ cos(π) ≈ -1.000000
1 i>f 1 i>f fatan2 f.     \ atan2(1,1) ≈ 0.785398
```

### Comparaisons

```forth
3 i>f 4 i>f f< .          \ -1 (vrai)
0 i>f f0= .               \ -1
```

### Conversion

```forth
42 i>f f.                 \ 42.000000
3 i>f 7 i>f f/ f>i .      \ 0 (troncature)
```

### Précision d'affichage

```forth
fpi 15 f.prec             \ 3.141592653589793
```

### Constantes

```forth
fpi f.                    \ 3.141593
fe f.                     \ 2.718282
fpi2 f.                   \ 1.570796  (π/2)
```

### Pile flottante

```forth
3 i>f 4 i>f fdup f. f.   \ 4.000000 4.000000
fswap f. f.               \ 3.000000 4.000000
```

### Mémoire

```forth
variable fvar
fpi fvar f!
fvar f@ f.                \ 3.141593
```

---

## 3.58 Mathématiques avancées

```forth
5 i>f f2* f.              \ 10.000000
10 i>f f2/ f.             \ 5.000000
3 i>f f**2 f.             \ 9.000000

0 i>f 5 i>f fsinπ f.     \ sin(0.5·π) = 1.0
fpi 4 i>f f/ fsincos f. f.  \ cos sin

45 i>f fdeg>rad f.        \ 0.785398
fpi frad>deg f.            \ 180.000000

frand f.                   \ nombre aléatoire [0, 1)
-10 i>f 10 i>f frand2 f.  \ aléatoire dans [-10, 10)

2 i>f 8 i>f 0 i>f 1 i>f fclamp f.    \ clamp(2, 8, [0,1]) → ici 1.0

0 i>f 100 i>f  0 i>f 5 i>f f/ flerp f.   \ lerp(0, 100, 0.5) = 50
```

---

## 3.59 Vecteurs et matrices

```forth
\ Addition de vecteurs 2D
1 i>f 2 i>f  3 i>f 4 i>f  vec2+ f. f.    \ 6.0 4.0

\ Longueur
3 i>f 4 i>f vec2. f.      \ 5.0 (hypot)

\ Multiplication scalaire
3 i>f 4 i>f 2 i>f vec2* f. f.   \ 8.0 6.0

\ Matrice identité 2×2
variable mat  3 allot
mat mat2:identity          \ écrit [1,0,0,1] en f64
```

---

## 3.60 Unicode / polices

```forth
\ Décoder UTF-8
here 3 utf8:encode drop      \ encoder un codepoint
here 3 utf8:decode . .       \ codepoint bytes_consumed

s" Héllo" utf8:len .         \ 5 codepoints

65 up:case .                 \ 65 (déjà majuscule)
97 down:case .               \ 97 (déjà minuscule)
65 is:alpha? .               \ -1
48 is:digit? .               \ -1

1 kbd:map                    \ passe en AZERTY
```

### Polices PSF

```forth
\ Charger une police PSF depuis byte_mem
here 1000 font:load-psf     \ ( -- fid )
font:select
font:size . .                \ w h
s" Test" font:measure . .   \ largeur hauteur en pixels
```

---

## 3.61 Processus et scheduler

```forth
init-scheduler

s" mon-proc" proc-create constant pid1

proc-list                    \ affiche tous les processus
pid1 proc-info               \ détails

yield                        \ cède le CPU
500 sleep                    \ attend 500 ms

getpid .                     \ PID courant

\ Spawn d'une tâche Forth
:noname  begin ." tick" cr 1000 sleep again ;
spawn constant worker

worker proc-wait             \ attend la fin (bloquant)
worker proc-kill             \ ou tue le processus
```

---

## 3.62 IPC synchronisation

### Sémaphores

```forth
1 sem:create constant sem1
sem1 sem:wait .              \ acquiert
sem1 sem:post .              \ relâche
sem1 sem:destroy .
```

### Mutex

```forth
mutex:new constant mtx1
mtx1 mutex:lock .
\ ... section critique ...
mtx1 mutex:unlock .
mtx1 mutex:destroy .
```

### Canaux

```forth
256 chan:new constant ch1

\ Envoi
ch1 pad 10 chan:send

\ Réception
ch1 pad 256 chan:recv .      \ n octets reçus

ch1 chan:destroy .
```

---

## 3.63 Signaux

```forth
\ Installer un handler
: mon-handler  ." Signal reçu!" cr ;
2 ' mon-handler sig:catch drop

\ Envoyer un signal
getpid 2 signal

\ Restaurer le handler par défaut
2 sig:default drop
```

---

## 3.64 Atomiques

Opèrent sur l'**octet bas** de la cellule `memory[]`.

```forth
variable compteur
0 compteur !

compteur 1 atomic:add .       \ retourne l'ancienne valeur (0)
compteur @ .                  \ 1

compteur 1 2 atomic:cas .     \ -1 si succès (1 → 2)
```

---

## 3.65 Interruptions CPU

```forth
cli         \ désactive les interruptions
\ ... section critique matérielle ...
sti         \ réactive
```

> **Attention** : bloqué en `secure_mode`.

---

## 3.66 Temps et timers

```forth
time:now . .                  \ secondes nanosecondes (monotone TSC)
time:unix .                   \ secondes depuis epoch

uptime .                      \ secondes depuis le boot
ticks:us .                    \ µs monotones

100 ms                        \ attend 100 ms (alias de attendre)
500000 usleep                 \ attend 500 ms (coopératif)

get-time . . . . . .         \ sec min hour day month year

\ Timer one-shot
: alarme  ." DING!" cr ;
5000 ' alarme alarm:new constant a1
a1 alarm:cancel

\ Timer périodique
: tick  ." ." ;
1000 ' tick periodic:new constant t1
t1 periodic:cancel

\ Performance
perf:counter .                \ TSC brut
1000000 delay-cycles          \ exactement 1M cycles
```

---

## 3.67 Mémoire u8 séparée (byte_mem)

Zone de 256 Ko d'octets natifs, séparée de `memory[]`. Utilisée pour DMA, réseau, polices, buffers binaires.

```forth
bbase .                       \ 0
bsize .                       \ taille totale

100 balloc constant buf       \ alloue 100 octets
65 buf b!                     \ écrit 'A'
buf b@ .                      \ 65

buf 100 0 bfill               \ remplit de zéros
buf buf 50 + 50 bmove         \ copie interne

\ Copie byte_mem → memory
buf here 100 b>c              \ 100 octets transférés

breset                        \ remet byte_here = 0
```

---

## 3.68 JIT

Le JIT compile les mots chauds en code natif x86-64.

```forth
jit-on                        \ active le JIT
jit-off                       \ désactive

jit-mode                      \ affiche l'état
jit-prof                      \ statistiques
jit-prof-reset

jit-reset                     \ vide le cache de code natif

device-id . .                 \ identifiant machine (u64)
security-info                 \ infos sécurité
```

---

## 3.69 Sécurité / sandbox

```forth
\ Limiter l'accès mémoire
0 10000 mem-bounds

\ Autoriser un préfixe de fichier
s" /docs/" file-allow
file-revoke-all

\ Réseau
net-allow
net-revoke

\ Limites d'instructions
max-instr .                   \ limite actuelle
1000000 set-max-instr         \ fixe à 1M instructions
0 set-max-instr               \ illimité
```

---

## 3.70 Debug / backtrace

```forth
see dup                       \ désassemble le mot DUP
word-info dup                 \ infos détaillées

step                          \ active le pas-à-pas
trace                         \ active la trace

break mon-mot                 \ breakpoint
unbreak mon-mot

watch compteur                \ surveille une variable
unwatch compteur

bt                            \ affiche le backtrace
bt-on                         \ active backtrace auto sur erreur
bt-off

.ops                          \ dump du bytecode en cours de compilation

.s                            \ affiche la pile
```

### Mode pas-à-pas interactif

| Touche | Action |
|---|---|
| `s` / Entrée | Step (une instruction) |
| `c` | Continue (jusqu'au prochain breakpoint) |
| `t` | Toggle trace |
| `q` | Quitter le debug |
| `p` | Afficher la pile |
| `h` | Aide |

---

## 3.71 Drivers Forth

```forth
\ Enregistrer un driver
s" mon-driver" 0 driver-register .

\ Vérifier
s" mon-driver" driver-find .
s" mon-driver" drv:loaded? .

\ Log
s" Driver initialisé" drv:log

\ Enregistrer un périphérique
s" eth0" 1 0 dev:register .    \ nom type priv → devid

sys:drivers                    \ liste tous les drivers
sys:probe                      \ tente l'init de tous
```

---

## 3.72 Tâches coopératives

```forth
: blinker  begin ." *" 500 ms again ;
' blinker task constant t1

tasks                          \ liste les tâches

stop                           \ arrête la tâche courante

critical-begin
\ ... pas d'interruption de tâche ici ...
critical-end
```

---

## 3.73 CMOS / RTC

```forth
cmos:time . . .               \ secondes minutes heures
cmos:date . . .               \ jour mois année

$0A cmos:read .               \ lit registre CMOS 0x0A
42 $0A cmos:write             \ écrit
```

---

## 3.74 Environnement ANS

```forth
s" MAX-N" environment? if . then        \ i64::MAX
s" STACK-CELLS" environment? if . then  \ 4096
s" /PAD" environment? if . then         \ 1024
```

Requêtes reconnues :

| Requête | Réponse |
|---|---|
| `/COUNTED-STRING` | 39 |
| `/HOLD` | 68 |
| `/PAD` | 1024 |
| `ADDRESS-UNIT-BITS` | 64 |
| `FLOORED` | 0 |
| `MAX-CHAR` | 255 |
| `MAX-N` | `i64::MAX` |
| `MAX-U` | `-1` (u64::MAX) |
| `RETURN-STACK-CELLS` | 1024 |
| `STACK-CELLS` | 4096 |

---

## 3.75 Système / lifecycle

```forth
reboot                        \ redémarrage
poweroff                      \ extinction

exit-uefi                     \ transition boot→runtime

newedit                       \ ouvre l'éditeur intégré

\ Initialisation (typiquement dans boot.fth)
init-gop
init-acpi
init-pit
init-usb
init-drivers
init-fs
init-scheduler
init-gfx
init-window
```

---

## 3.76 Divers / constantes

### Constantes

```forth
true .                        \ -1
false .                       \ 0
bl .                          \ 32
```

### HERE / PAD / allot

```forth
here .                        \ position d'allocation courante
pad .                         \ 129936
10 allot                      \ avance here de 10
42 ,                          \ compile 42 à here, avance de 1
65 c,                         \ compile un octet (octet bas)
words                         \ liste tous les mots
base @ .                      \ base numérique courante (10)
align                         \ no-op dans cette VM
```

### Beep

```forth
440 200 beep                  \ 440 Hz, 200 ms (PC speaker via PIT)
```

### Variables UEFI

```forth
s" BootOrder" get-var
dup -1 <> if ." Taille: " . then

s" MyVar" pad 4 set-var       \ écrit 4 octets depuis pad
```

### FPU save/restore

```forth
\ buf doit être 512 octets, aligné 16
512 alloc constant fpu-buf
fpu-buf fpu:save
\ ... opérations SSE ...
fpu-buf fpu:restore
```

---

# 4. Mots spéciaux du compilateur

Ces mots sont reconnus directement dans `compile()` et ne sont pas des primitives indexées.

| Mot | Mode | Description |
|---|---|---|
| `:` | I | Commence une définition |
| `;` | C | Termine une définition |
| `:noname` | I | Définition anonyme, pousse `xt` |
| `[` | C | Retour temporaire en interprétation |
| `]` | I/C | Retour en compilation |
| `immediate` | I | Marque le dernier mot immédiat |
| `'` | I/C | Pousse l'`xt` du mot suivant |
| `[']` | C | Version compilante de `'` |
| `postpone` | C | Compile la sémantique du mot suivant |
| `[compile]` | C | Identique à `postpone` |
| `compile,` | C | Compile un `xt` depuis la pile |
| `recurse` | C | Appel récursif |
| `exit` | C | Génère `Op::Exit` |
| `if`/`else`/`then` | C (I aussi) | Conditionnel |
| `begin`/`until`/`again` | C | Boucles |
| `while`/`repeat` | C | Boucle conditionnelle |
| `do`/`?do`/`loop`/`+loop`/`leave` | C | Boucles indexées |
| `case`/`of`/`endof`/`endcase` | C | Sélection multiple |
| `try`/`catch`/`endtry` | C | Exceptions structurées |
| `throw` | C/I | Lève exception |
| `abort"` | C/I | Abort conditionnel avec message |
| `."` / `.\"` | C/I | Affichage chaîne |
| `s"` / `s\"` | C/I | Chaîne littérale `( addr len )` |
| `c"` | C/I | Chaîne comptée `( c-addr )` |
| `,"` | C/I | Compile chaîne comptée |
| `[char]` | C | Compile code ASCII |
| `variable` | I/C | Crée variable |
| `constant` | I/C | Crée constante |
| `value` | I/C | Crée value modifiable |
| `to` | I/C | Affecte value ou local |
| `defer` | I | Crée mot différé |
| `is` | I/C | Affecte defer |
| `action-of` | I/C | Lit xt d'un defer |
| `create` | I/C | Crée header + data |
| `does>` | C | Spécialise runtime |
| `marker` | I | Snapshot restaurable |
| `synonym` | I/C | Alias |
| `buffer:` | I | Réserve zone |
| `struct`/`field`/`end-struct` | I | Structures |
| `enum` | I | Constantes incrémentales |
| `vocabulary` | I/C | Crée vocabulaire |
| `also`/`only`/`forth`/`definitions` | I/C | Ordre de recherche |
| `include`/`require` | I | Inclusion fichier |
| `see` | I | Désassembleur |
| `word-info` | I | Infos détaillées |
| `step`/`trace`/`break`/`unbreak`/`watch`/`unwatch` | I | Debug |
| `{` ... `}` | C | Variables locales |
| `[defined]`/`[undefined]`/`[if]`/`[else]`/`[then]` | I | Compilation conditionnelle |
| `here`/`pad`/`allot`/`words`/`nop`/`true`/`false`/`bl`/`tab` | I/C | Divers |

---

# 5. Opcodes internes

| Opcode | Paramètres | Description |
|---|---|---|
| `Push(i64)` | valeur | Empile un littéral |
| `Call(usize)` | dict_idx | Appel d'un mot |
| `CallPrim(usize)` | prim_idx | Appel direct primitive |
| `Jump(usize)` | ip | Saut inconditionnel |
| `JumpIfZero(usize)` | ip | Saut conditionnel |
| `VariableAddr(usize)` | mem_addr | Empile adresse variable |
| `Exit` | — | Retour de mot |
| `Do(exit_ip)` / `QDo(exit_ip)` | — | Début DO / ?DO |
| `Loop(body_ip)` / `PlusLoop(body_ip)` | — | Fin LOOP / +LOOP |
| `Leave(exit_ip)` | — | LEAVE |
| `Try(catch_ip)` / `Catch` / `EndTry` / `Throw` | — | Exceptions |
| `LocalGet(idx)` / `LocalSet(idx)` | — | Accès locaux |
| `LocalsAlloc(n)` / `LocalsFree(n)` | — | Gestion frame locaux |
| `PrintStr(off,len)` | string_pool | Affiche chaîne |
| `PushStr(off,len)` | string_pool | Pousse `(addr,len)` |
| `ValueAddr(addr)` / `ToValue(addr)` | — | Accès values |
| `CallDeferred(addr)` | — | Appel defer |
| `Here` / `Allot` / `Pad` / `Comma` | — | Mémoire |
| `Recurse` / `Nop` / `Words` | — | Divers |
| `SysLoad` / `SysRead` / `SysWrite` / `SysRegister` / `SysLog` | string_pool | Système |
| `DiskInit` / `DiskLs` / `DiskRead` / `DiskWrite` | — | Disque |
| `AbortQuote(off,len)` | — | ABORT" |
| `ButtonPush` / `AppCreate` | — | GUI |

---

# 6. Shadowing et duplicats

Certains mots sont enregistrés deux fois. `lookup_word()` prend le **dernier** :

| Nom | Ancien idx | Nouveau idx | **Effectif** |
|---|---:|---:|---:|
| `mmio@` | 23 | 720 | **720** |
| `mmio!` | 24 | 721 | **721** |
| `inb` | 87 | 740 | **740** |
| `outb` | 88 | 741 | **741** |
| `inw` | 89 | 742 | **742** |
| `outw` | 90 | 743 | **743** |
| `inl` | 91 | 744 | **744** |
| `outl` | 92 | 745 | **745** |
| `depth` | 149 | 436 | **436** |
| `nvme:init` | 171 | 819 | **819** |
| `ahci:init` | 178 | 813 | **813** |
| `ahci:read` | 196 | 817 | **817** |
| `ahci:write` | 197 | 818 | **818** |

Cas voisins mais **non** dupliqués : `xhci-init` ≠ `xhci:init`, `hda-init` ≠ `hda:init`, `fb:text` ≠ `fb-text`.

---

# 7. Primitives immédiates

Enregistrées avec `immediate=true` dans `add_primitive()` :

| Mot | Idx |
|---|---:|
| `literal` | 104 |
| `fat:write-entry` | 258 |
| `fat:write-cluster` | 260 |
| `fat:alloc-cluster` | 261 |
| `fat:alloc-chain` | 262 |
| `fat:free-chain` | 263 |
| `net-allow` | 269 |
| `net-revoke` | 270 |
| `c,` | 315 |
| `,` | 316 |

Les mots du compilateur (`if`, `then`, `s"`, `postpone`, etc.) sont aussi immédiats de fait, mais gérés dans `compile()`.

---

# 8. Mode sécurisé

Quand `secure_mode = true`, les familles suivantes sont bloquées :

- MMIO / Ports I/O
- PCI config
- Mémoire physique
- APIC / IOAPIC / MSR
- Reboot / Poweroff
- FAT écriture
- IRQ / Drivers
- VMM / Pagination / CR3
- `cli` / `sti`
- Certains IPC sensibles

Message affiché :
```
secure: op <idx> interdite
```

---

# 9. Index alphabétique complet

Tous les mots de la VM : primitives indexées + mots spéciaux du compilateur **[C]**.

```
!                  idx 11          #                  idx 397
#>                 idx 401         #s                 idx 398
'                  [C]             (                  [C] commentaire
*/                 idx 312         */mod              idx 395
+                  idx 0           +!                 idx 113
+loop              [C]             ,                  idx 316/[C]
-                  idx 1           -rot               idx 38
.                  idx 22          ."                 [C]
.\"                [C]             .ops               idx 165
.r                 idx 1834        .s                 idx 150
/                  idx 3           /mod               idx 57
0<                 idx 65          0<>                idx 64
0=                 idx 63          0>                 idx 66
1+                 idx 47          1-                 idx 48
2!                 idx 391         2*                 idx 51
2+                 idx 49          2-                 idx 50
2/                 idx 52          2>r                idx 378
2@                 idx 390         2drop              idx 42
2dup               idx 41          2over              idx 44
2r>                idx 379         2r@                idx 1842
2swap              idx 43          4*                 idx 1846
4/                 idx 1847        8*                 idx 1848
8/                 idx 1849        :                  [C]
:noname            [C]             ;                  [C]
<                  idx 59          <#                 idx 396
<=                 idx 61          <>                 idx 58
=                  idx 37          >                  idx 60
>=                 idx 62          >body              idx 317
>in                idx 332         >number            idx 409
>r                 idx 116         ?do                [C]
?dup               idx 45          @                  idx 10
²                  idx 377         abort              idx 419
abort"             [C]             abs                idx 53
accept             idx 406         acpi-find          idx 136
acpi-hdr           idx 137         acpi-rsdp          idx 135
acpi-tables        idx 138         action-of          [C]
again              [C]             ahci:*             idx 178+/813+
alarm:cancel       idx 604         alarm:new          idx 603
align              idx 389         aligned            idx 154
alloc              idx 95          alloc-phys         idx 105
allot              [C]             also               idx 334/[C]
and                idx 67          as:*               idx 718+
atomic:add         idx 1822        atomic:cas         idx 1823
atomic:xchg        idx 1824        attendre/ms        idx 20
audio:*            idx 1000+       b!                 idx 349
b>c                idx 356         b@                 idx 348
balloc             idx 352         base               idx 388
bbase              idx 350         beep               idx 157
beep:hz            idx 1020        begin              [C]
bfill              idx 354         bits>f             idx 966
bl                 [C]             blank              idx 314
bmove              idx 355         break              [C]
breset             idx 353         brk                idx 709
bsize              idx 351         bt                 idx 345
bt-off             idx 347         bt-on              idx 346
buffer:            [C]             c!                 idx 74
c"                 [C]             c,                 idx 315
c@                 idx 73          canvas-resize      idx 325
case               [C]             catch              [C]
cell               idx 313         cell+              idx 152
cells              idx 153         cfg-tables         idx 140
chan:*              idx 1807+       char               idx 1843
char+              idx 155         chars              idx 156
checkbox:          idx 1132        checkbox?          idx 1133
cli                idx 1825        clipboard:*        idx 1150+
close              idx 421         cmove              idx 80
cmos:*             idx 850+        compare            idx 291
compile,           [C]             constant           [C]
count              idx 290         couleur            idx 16
cr                 idx 35          cr3!               idx 717
cr3@               idx 716         create             [C]
critical-begin     idx 310         critical-end       idx 311
cpuid              idx 98          d.                 idx 403
decimal            idx 86          defer              [C]
defer!             idx 1845        defer@             idx 1844
definitions        idx 337/[C]     delay-cycles       idx 609
depth              idx 436         dev:register       idx 848
device-id          idx 360         disk:*             [C]
dlg:*              idx 1110+       do                 [C]
does>              [C]             down:case          idx 874
drop               idx 6           driver-find        idx 575
driver-register    idx 574         drv:*              idx 840+
dup                idx 5           dup-fd             idx 432
effacer            idx 15          else               [C]
emit               idx 83          endcase            [C]
endof              [C]             endtry             [C]
enum               [C]             environment?       idx 435
erase              idx 159         evaluate           idx 318
execute            idx 102         exit               [C]/idx 1814
exit-uefi          idx 555         f!                 idx 940
f*                 idx 902         f**2               idx 952
f+                 idx 900         f-                 idx 901
f.                 idx 904         f.prec             idx 934
f/                 idx 903         f0<                idx 911
f0=                idx 910         f2*                idx 950
f2/                idx 951         f<                 idx 905
f<=                idx 908         f=                 idx 907
f>                 idx 906         f>=                idx 909
f>bits             idx 965         f>i                idx 928
f>s                idx 930         f@                 idx 941
fabs               idx 913         facos              idx 944
false              [C]             fasin              idx 943
fat:*              idx 254+        fb-size            idx 121
fb-swap            idx 122         fb-text            idx 326
fb:*               idx 28+         fclamp             idx 972
fcos               idx 918         fcosπ              idx 954
fceil              idx 926         fdeg>rad           idx 975
fdrop              idx 936         fdup               idx 935
fe                 idx 933         ffract             idx 959
ffloor             idx 925         field              [C]
file-*             idx 267/565+    fill               idx 79
find               idx 103         finf?              idx 962
flerp              idx 973         flog10             idx 958
flog2              idx 923         fln                idx 922
fm/mod             idx 319         fmax               idx 915
fmin               idx 914         fmin+              idx 964
fmod               idx 960         fnan?              idx 961
fnegate            idx 912         font:*             idx 868+
forget             idx 151         forth              idx 336/[C]
fover              idx 938         fpi                idx 932
fpi2               idx 979         fpow               idx 924
fpow10             idx 957         fpu:*              idx 1820+
frad>deg           idx 976         frand              idx 977
frand2             idx 978         free-phys          idx 106
frot               idx 939         fround             idx 927
fsin               idx 917         fsincos            idx 955
fsinπ              idx 953         fsmooth            idx 974
fsqrt              idx 916         fswap              idx 937
ftan               idx 919         fullscreen-*       idx 323+
fz?                idx 963         get-time           idx 124
get-var            idx 144         getpid             idx 415
gfb-*              idx 800+        gfx:*              idx 530+/1140+
gpu:*              idx 230+/280+   hasard             idx 21
hda-*              idx 189+        hda:*              idx 822+
heap-used          idx 148         here               [C]
hex                idx 85          hid>azerty         idx 370
hold               idx 399         holds              idx 1836
http-post          idx 1330        http:headers       idx 1331
i                  idx 114         i2c-read           idx 131
i2c.probe          idx 25          i2c:*              idx 274+
i>f                idx 929         if                 [C]
immediate          [C]             inb                idx 740
include            [C]             included           idx 862
init-*             idx 556+        inl                idx 744
invert             idx 70          inw                idx 742
ioapic-*           idx 142+        irq-*              idx 109+/570+
irq:*              idx 790+        is                 [C]
is:alpha?          idx 875         is:digit?          idx 876
j                  idx 115         jit-*              idx 339+/359+
kb-*               idx 365+        kbd:map            idx 878
key                idx 404         key?               idx 405
kill               idx 1818        l!                 idx 78
l@                 idx 77          label:             idx 1135
leave              [C]             ligne              idx 14
list-add           idx 169         list-dir           idx 864
list:              idx 168         literal            idx 104
loop               [C]             lshift             idx 71
m*                 idx 394         marker             [C]
mat2:identity      idx 971         max                idx 56
max-instr          idx 357         mem-*              idx 266/381+
mem:*              idx 770+        menu:*             idx 1120+
min                idx 55          mkdir              idx 427
mmap               idx 706         mmio*              idx 720+
mod                idx 4           mount              idx 429
mouse-auto         idx 373         mouse:*            idx 1160+
move               idx 158         mprotect           idx 708
ms                 idx 20          ms-delay           idx 842
msr!               idx 130         msr@               idx 129
munmap             idx 707         mutex:*            idx 1804+
negate             idx 54          net-allow          idx 269
net-revoke         idx 270         net:*              idx 200+/1300+
newedit            idx 146         nice               idx 418
nip                idx 39          nop                [C]
nvme:*             idx 171+/819+   nx-enabled         idx 712
of                 [C]             only               idx 335/[C]
open               idx 420         or                 idx 68
outb               idx 741         outl               idx 745
outw               idx 743         over               idx 8
pad                [C]             page-*             idx 382+
parse              idx 330         parse-name         idx 329
pci!               idx 94          pci-*              idx 126+
pci:*              idx 750+        pci@               idx 93
perf:counter       idx 614         periodic:*         idx 605/615
phys!              idx 111         phys@              idx 110
pick               idx 46          pile               idx 36
pipe               idx 433         pixel              idx 12
postpone           [C]             poweroff           idx 97
proc-*             idx 410+        quit               idx 437
r>                 idx 117         r@                 idx 118
radio:             idx 1134        radio?             idx 1138
rdtsc              idx 123         read               idx 422
read-file          idx 863         readdir            idx 426
reboot             idx 96          rect               idx 13
rect-outline       idx 327         recurse            [C]
refill             idx 331         repeat             [C]
require            [C]             restore-input      idx 1838
restore-marker     idx 300         roll               idx 1841
rot                idx 9           rshift             idx 72
s"                 [C]             s\"                [C]
s>d                idx 393         s>f                idx 931
save-input         idx 1837        sbrk               idx 710
scrollbar:         idx 1130        scrollbar:pos      idx 1131
search             idx 292         security-info      idx 364
see                [C]             seek               idx 424
sem:*              idx 1800+       set-buttons        idx 374
set-cursor         idx 372         set-max-instr      idx 358
set-search-order   idx 338         set-time           idx 125
set-var            idx 145         shared:*           idx 727+
sig:*              idx 1811+       sign               idx 400
signal             idx 1810        sleep              idx 417
slider:            idx 1136        slider@            idx 1137
sm/rem             idx 320         smbios-*           idx 133+
source             idx 328         source-id          idx 1839
souris             idx 19          souris?            idx 32
space              idx 81          spaces             idx 82
spawn              idx 1817        stall              idx 107
stall-us           idx 108         state              idx 100
stat               idx 425         step               idx 163
sti                idx 1826        stop               idx 161
struct             [C]             swap               idx 7
sync               idx 431         synonym            [C]
sys:*              idx 26+/[C]     tab                [C]
task               idx 160         tasks              idx 162
textfield:         idx 167         theme:*            idx 1165+
then               [C]             throw              idx 199
ticks              idx 99          ticks:us           idx 608
time:*             idx 600+        tlb:*              idx 714+
tls@               idx 1819        to                 [C]
touche             idx 17          touche:inject      idx 407
touche?            idx 18          trace              idx 164
true               [C]             try                [C]
tsc                idx 844         tsc:freq           idx 854
tuck               idx 40          type               idx 119
u.                 idx 84          u.r                idx 1835
u<                 idx 392         u>                 idx 1832
ud.                idx 402         um*                idx 321
um/mod             idx 322         umount             idx 430
unbreak            [C]             unicode:combining? idx 877
unlink             idx 428         unloop             idx 380
until              [C]             unused             idx 1840
unwatch            [C]             up:case            idx 873
uptime             idx 607         us-delay           idx 843
usb-scan           idx 132         usb:*              idx 183+/250+
usleep             idx 606         utf8:*             idx 865+
value              [C]             variable           [C]
vec2*              idx 969         vec2+              idx 967
vec2.              idx 968         vm:*               idx 700+
vocabulary         [C]             w!                 idx 76
w@                 idx 75          waitpid            idx 1815
watch              [C]             wav:*              idx 1010+
while              [C]             widgets-clear      idx 170
widgets-draw       idx 166         win:*              idx 500+/1100+
within             idx 1833        word               idx 408
word-info          [C]             words              [C]
wp-enabled         idx 713         write              idx 423
xhci-*             idx 180+        xhci:*             idx 810+
xor                idx 69          yield              idx 416
```

---

*Document généré à partir de `interpreter.rs` — Epona OS Forth VM*