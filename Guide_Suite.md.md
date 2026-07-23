# GUIDE.md — Suite complète

---

# Exemples complets de programmes

## Hello World

```forth
: principal
    ." Bonjour depuis EponaForth !" cr
;
```

## Compteur simple

```forth
: compter ( n -- )
    0 do
        i . space
    loop
    cr
;

10 compter
```

Résultat :

```text
0 1 2 3 4 5 6 7 8 9
```

## Fibonacci

```forth
: fib ( n -- résultat )
    dup 2 < if
        exit
    then
    dup 1- fib
    swap 2- fib
    +
;

10 fib .
```

Résultat :

```text
55
```

## Tri par insertion

```forth
variable tableau
tableau 8 allot

: t@ ( idx -- val )
    tableau + @
;

: t! ( val idx -- )
    tableau + !
;

: tri-insertion ( n -- )
    1 do
        i t@ \ clé
        i 1- \ j
        begin
            dup 0>=
        while
            dup t@ over 1+ t@ >
            if
                dup t@ over 1+ t!
                1-
            else
                drop -1 \ forcer sortie
            then
        repeat
        drop
        swap over 1+ t!
    loop
;
```

## Programme interactif

```forth
: lire-nombre ( -- n )
    0
    begin
        touche
        dup 13 = if drop exit then
        dup 48 >= over 57 <= and if
            48 -
            swap 10 * +
        else
            drop
        then
    again
;

: calculatrice
    ." Premier nombre : " lire-nombre
    ." Operateur (+) : " touche drop
    ." Deuxieme nombre : " lire-nombre
    + ." Resultat = " . cr
;

calculatrice
```

## Jeu de dés

```forth
: lancer-de ( n -- val )
    hasard 1+
;

: jeu
    ." Lancer deux dés..." cr
    6 lancer-de dup ." De 1 : " . cr
    6 lancer-de dup ." De 2 : " . cr
    + ." Total : " . cr
;

jeu
```

## Barre de progression

```forth
: barre ( pourcent -- )
    50 * 100 /
    ." [" 50 0 do
        i over < if
            ." #"
        else
            ." ."
        then
    loop
    drop ." ]" cr
;

0 barre
25 barre
50 barre
75 barre
100 barre
```

## Minuteur

```forth
: minuteur ( secondes -- )
    0 do
        i . ."  secondes" cr
        1000 attendre
    loop
    ." Terminé !" cr
;

5 minuteur
```

## Application graphique minimale

```forth
variable couleur-fond
variable couleur-texte
0x1a1a2e couleur-fond !
0xe0e0e0 couleur-texte !

: dessiner-interface
    couleur-fond @ effacer
    50 50 300 40 0x16213e rect
    60 58 s" EPONA OS 2.0" fb-text drop drop
    fb-swap
;

: principal
    fb-size canvas-resize
    begin
        dessiner-interface
        touche? drop
        exit-requested? if exit then
    again
;
```

---

# API complète de chaque primitive avec exemples

## Arithmétique

### `+` — Addition

```text
( a b -- a+b )
```

```forth
3 4 + .          \ 7
-5 10 + .        \ 5
0x10 0x20 + .    \ 48
```

### `-` — Soustraction

```text
( a b -- a-b )
```

```forth
10 3 - .         \ 7
5 10 - .         \ -5
```

### `*` — Multiplication

```text
( a b -- a*b )
```

```forth
6 7 * .          \ 42
-3 4 * .         \ -12
```

### `/` — Division entière

```text
( a b -- a/b )
```

```forth
20 4 / .         \ 5
7 2 / .          \ 3
10 0 / .         \ 0 (division par zéro protégée)
```

### `mod` — Reste

```text
( a b -- a mod b )
```

```forth
10 3 mod .       \ 1
7 2 mod .        \ 1
```

### `/mod` — Division et reste

```text
( a b -- reste quotient )
```

```forth
10 3 /mod . .    \ 1 3
```

### `*/` — Multiplication puis division

```text
( n1 n2 n3 -- n1*n2/n3 )
```

```forth
100 3 4 */ .     \ 75   (100*3/4)
```

### `abs` — Valeur absolue

```text
( n -- |n| )
```

```forth
-42 abs .        \ 42
42 abs .         \ 42
```

### `negate` — Opposé

```text
( n -- -n )
```

```forth
5 negate .       \ -5
-3 negate .      \ 3
```

### `min` et `max`

```text
( a b -- min )
( a b -- max )
```

```forth
3 7 min .        \ 3
3 7 max .        \ 7
```

### `²` — Carré

```text
( n -- n*n )
```

```forth
9 ² .            \ 81
5 ² .            \ 25
```

---

## Comparaisons

### `=`

```text
( a b -- flag )
```

```forth
3 3 = .          \ 1  (vrai)
3 4 = .          \ 0  (faux)
```

### `<>`, `<`, `>`, `<=`, `>=`

```forth
5 3 > .          \ 1
5 3 < .          \ 0
5 5 <= .         \ 1
```

### `0=`, `0<>`, `0<`, `0>`

```forth
0 0= .           \ 1
5 0= .           \ 0
-3 0< .          \ 1
3 0> .           \ 1
```

---

## Opérations logiques

### `and`, `or`, `xor`, `invert`

```forth
0b1010 0b1100 and . \ 8   (0b1000)
0b1010 0b1100 or  . \ 14  (0b1110)
0b1010 0b1100 xor . \ 6   (0b0110)
0b1111 invert .     \ -16 (complément à deux)
```

### `lshift`, `rshift`

```forth
1 4 lshift .     \ 16
256 4 rshift .   \ 16
```

---

## Manipulation de pile

### `dup`

```forth
42 dup . .       \ 42 42
```

### `drop`

```forth
1 2 3 drop . .   \ 1 2
```

### `swap`

```forth
1 2 swap . .     \ 2 1
```

### `over`

```forth
1 2 over . . .   \ 2 1 2
```

### `rot`

```forth
1 2 3 rot . . .  \ 2 1 3
```

### `nip`

```forth
1 2 nip .        \ 2
```

### `tuck`

```forth
1 2 tuck . . .   \ 1 2 1
```

### `?dup`

```forth
0 ?dup depth .   \ 1 (pas dupliqué)
5 ?dup . .       \ 5 5
```

### `pick`

```forth
1 2 3 1 pick .   \ 2
```

### `depth`

```forth
1 2 3 depth .    \ 3
```

### `.s`

```forth
10 20 30 .s      \ <3> 10 20 30
```

---

## Return stack

### `>r`, `r>`, `r@`

```forth
10 >r
r@ .             \ 10
r> .             \ 10
```

Exemple d'usage typique :

```forth
: additionner-avec ( a b c -- a+c b+c )
    >r
    over r@ + swap
    over r@ + swap
    r> drop
;
```

### `2>r`, `2r>`

```forth
1 2 2>r
2r> . .          \ 2 1
```

---

## Mémoire Forth

### `@` et `!`

```forth
variable compteur

42 compteur !
compteur @ .     \ 42
```

### `+!`

```forth
variable total
0 total !
10 total +!
5 total +!
total @ .        \ 15
```

### `c@`, `c!`

Ces mots accèdent à des adresses MMIO en octets :

```forth
0xFED00000 c@    \ lire un octet depuis l'adresse MMIO
```

> Ces primitives sont protégées en mode sandbox.

### `fill`

```forth
tableau-addr 256 0 fill
```

### `cmove`

```forth
source-addr dest-addr 128 cmove
```

---

## Variables

### `variable`

```forth
variable x
10 x !
x @ .            \ 10
```

Les variables sont stockées dans la mémoire Forth partagée.

### `value`

```forth
42 value réponse
réponse .        \ 42
100 to réponse
réponse .        \ 100
```

### `constant`

```forth
3 constant trois
trois .          \ 3
```

---

## Mots différés

### `defer` et `is`

```forth
defer afficher-résultat

: afficher-simple ( n -- )
    . cr
;

' afficher-simple is afficher-résultat

42 afficher-résultat
```

### `action-of`

```forth
action-of afficher-résultat .
```

Renvoie l'exécution token actuellement associé au mot différé.

---

## Mots définissants

### `create` et `does>`

```forth
: tableau ( n -- )
    create allot
does>
    +
;

10 tableau mon-tableau
42 5 mon-tableau !
5 mon-tableau @ .   \ 42
```

---

## Marqueurs

```forth
marker sauvegarde

: mot-temporaire
    ." je serai oublié"
;

sauvegarde
```

Après exécution de `sauvegarde`, tous les mots définis après le marqueur sont supprimés du dictionnaire.

---

## `see`

```forth
: carré dup * ;
see carré
```

Affiche les opcodes compilés du mot `carré`.

---

## `evaluate`

```forth
s" 3 4 + ." evaluate
```

Résultat :

```text
7
```

---

## `words`

```forth
words
```

Affiche tous les mots du dictionnaire courant.

---

## `word-info`

```forth
word-info carré
```

Affiche les informations internes du mot : index, nombre d'opcodes, flags.

---

## `forget`

```forth
' mon-mot forget
```

Supprime tous les mots à partir de l'index donné.

---

# Accès PCI, ACPI et SMBIOS

## PCI

### Scanner le bus PCI

```forth
pci-scan ( -- count )
```

Exemple :

```forth
pci-scan
." Nombre de dispositifs PCI : " . cr
```

### Lire les informations d'un dispositif

```forth
pci-dev ( idx -- bus dev func vid did class sub )
```

Exemple complet :

```forth
: afficher-pci ( idx -- )
    pci-dev
    ." Bus " . ." Dev " . ." Func " .
    ." VID=0x" hex . decimal
    ." DID=0x" hex . decimal
    ." Class " . ." Sub " . cr
;

pci-scan
0 do
    i afficher-pci
loop
```

### Lire un registre de configuration PCI

```forth
pci@ ( bus dev func offset -- value )
```

Exemple :

```forth
0 2 0 0 pci@    \ lire le premier DWORD du device 2 sur le bus 0
hex . decimal
```

### Écrire un registre de configuration PCI

```forth
pci! ( value bus dev func offset -- )
```

### Lire un BAR

```forth
pci-bar ( bus dev func barn -- addr size flag [type pref] )
```

Exemple :

```forth
0 2 0 0 pci-bar
." flag=" . ." size=" . ." addr=" hex . decimal cr
```

Si `flag = 1`, c'est un BAR I/O. Sinon c'est un BAR MMIO, et `type` et `pref` sont également disponibles sur la pile.

### Lire le nom d'une classe PCI

```forth
pci-name ( class sub -- ptr len )
```

Exemple :

```forth
pci-scan
0 pci-dev 2drop 2drop 2swap drop
pci-name type cr
```

### Tables de configuration UEFI

```forth
cfg-tables ( -- n [lo hi addr]*n )
```

Exemple :

```forth
cfg-tables
." Tables UEFI : " . cr
```

---

## MSR

### Lecture

```forth
msr@ ( ecx -- edx eax )
```

Exemple :

```forth
0x1B msr@    \ lire l'adresse de base APIC
." APIC HI=" . ." LO=" . cr
```

### Écriture

```forth
msr! ( eax edx ecx -- )
```

---

## IOAPIC

### Base IOAPIC

```forth
apic-base ( -- addr )
```

### Lecture et écriture

```forth
ioapic-read  ( base reg -- val )
ioapic-write ( base reg val -- )
```

Exemple :

```forth
apic-base 0 ioapic-read
." Registre 0 IOAPIC = " hex . decimal cr
```

---

## ACPI

### Adresse du RSDP

```forth
acpi-rsdp ( -- addr )
```

### Trouver une table

```forth
acpi-find ( sig -- addr )
```

La signature est encodée en entier sur 4 octets (little-endian) :

```forth
0x43495041 acpi-find    \ trouver APIC
hex . decimal
```

### Lire l'en-tête d'une table

```forth
acpi-hdr ( addr -- sig len )
```

### Lister toutes les tables

```forth
acpi-tables ( -- n [addr]*n )
```

Exemple :

```forth
: lister-acpi
    acpi-tables
    0 do
        acpi-hdr
        ." Table len=" . ." sig=" hex . decimal cr
    loop
;

lister-acpi
```

---

## SMBIOS

### Trouver l'entrée SMBIOS

```forth
smbios-entry ( -- addr )
```

### Informations SMBIOS

```forth
smbios-info ( addr -- len table_addr count maj min )
```

Exemple :

```forth
smbios-entry
dup 0= if
    ." SMBIOS non trouvé" cr
else
    smbios-info
    ." Maj=" . ." Min=" .
    ." Structures=" . cr
then
```

---

# USB HID détaillé

## Architecture USB dans EponaForth

EponaForth gère le bus USB via le contrôleur **xHCI** intégré directement au noyau.

Les dispositifs sont identifiés par un numéro de **slot** (1 à 255).

## Initialisation

```forth
usb:init ( -- ok? )
```

Exemple :

```forth
usb:init 0= if
    ." Erreur initialisation USB" cr
then
```

Initialisation bas niveau xHCI :

```forth
xhci-init ( -- ok? )
```

## Lister les dispositifs

```forth
usb:devices ( -- slot1 port1 speed1 vid1 pid1 conf1 ... n )
```

Le nombre de dispositifs est au sommet de la pile. Pour chaque dispositif, six valeurs sont empilées (slot, port, vitesse, VID, PID, configuré).

Exemple :

```forth
: afficher-usb
    usb:devices
    0 do
        ." conf=" . ." pid=0x" hex . decimal
        ." vid=0x" hex . decimal
        ." speed=" . ." port=" . ." slot=" . cr
    loop
;

afficher-usb
```

Affichage détaillé :

```forth
usb:list
```

## Transfert de contrôle

```forth
usb:control
( slot bmReqType bReq wVal wIdx buf_addr buf_len -- actual )
```

Exemple — lecture du descripteur de device :

```forth
256 balloc constant desc-buf

1             \ slot_id
0x80          \ bmRequestType (IN, Standard, Device)
0x06          \ bRequest (GET_DESCRIPTOR)
0x0100        \ wValue (Device Descriptor)
0             \ wIndex
desc-buf      \ buf_addr
18            \ buf_len
usb:control
." Octets lus : " . cr
```

## Lecture par interruption

```forth
usb:read ( slot buf_addr buf_len -- actual )
```

Exemple — lecture clavier HID :

```forth
8 balloc constant hid-buf

: lire-clavier ( slot -- )
    hid-buf 8 usb:read
    ." Lu " . ." octets" cr
    hid-buf 0 b@ ." mods=" . cr
    hid-buf 2 b@ ." key1=" . cr
;
```

## Transfert Bulk

```forth
usb:bulk-read  ( slot ep_addr buf_addr buf_len -- actual )
usb:bulk-write ( slot ep_addr buf_addr buf_len -- actual )
```

Exemple :

```forth
: lire-msd ( slot lba buf -- ok? )
    512 balloc
    1 0x81 rot 512 usb:bulk-read
    512 =
;
```

## Configuration d'endpoint

```forth
usb:config-ep ( slot ep_addr attr mps interval -- ok? )
usb:stop-ep   ( slot ep_addr -- ok? )
usb:reset-ep  ( slot ep_addr -- ok? )
```

Exemple :

```forth
1     \ slot
0x81  \ endpoint IN
0x03  \ type Interrupt
8     \ max packet size
10    \ interval
usb:config-ep
```

## Clavier USB HID

### Vérifier la présence

```forth
kb-found ( -- flag )
```

### Lire un caractère AZERTY

```forth
kb-readchar ( -- char|0 )
```

Exemple :

```forth
: attendre-touche ( -- char )
    begin
        kb-readchar
        dup 0<>
    until
;

attendre-touche emit cr
```

### Lire le rapport brut

```forth
kb-read ( -- n k1 k2 k3 k4 k5 k6 )
```

### Modificateurs

```forth
kb-mods ( -- mods )
```

Les bits du résultat :

| Bit | Modificateur |
|-----|-------------|
| 0 | Left Ctrl |
| 1 | Left Shift |
| 2 | Left Alt |
| 3 | Left GUI |
| 4 | Right Ctrl |
| 5 | Right Shift |
| 6 | Right Alt |
| 7 | Right GUI |

### Conversion HID vers AZERTY

```forth
hid>azerty ( hid_code mods -- char )
```

Exemple :

```forth
kb-poll if
    kb-mods >r
    kb-keys 5 drop 4 drop 3 drop 2 drop drop
    r> hid>azerty
    dup 0<> if emit then
then
```

## USB Mass Storage

### Détecter les dispositifs MSD

```forth
usb:msd-probe ( -- n )
```

### Informations d'un MSD

```forth
usb:msd-info ( idx -- slot bin bout lba_sz total_lo total_hi )
```

### Lire des secteurs

```forth
usb:msd-read ( slot lba count buf_addr -- ok? )
```

### Écrire des secteurs

```forth
usb:msd-write ( slot lba count buf_addr -- ok? )
```

Exemple complet :

```forth
: lire-mbr-usb ( -- )
    usb:msd-probe 0= if
        ." Aucun MSD trouvé" cr exit
    then

    0 usb:msd-info
    ." Slot=" . ." LBA size=" . cr
    2drop 2drop drop

    512 balloc constant mbr-buf

    \ slot=1 lba=0 count=1 buf
    1 0 1 mbr-buf usb:msd-read
    if
        ." MBR lu OK" cr
        mbr-buf 510 b@ hex . decimal
        mbr-buf 511 b@ hex . decimal
        ." Signature : " cr
    else
        ." Erreur lecture" cr
    then
;

lire-mbr-usb
```

---

# FAT32 et VFS

## Initialisation du disque

```forth
disk:init ( -- ok? )
```

Ce mot initialise le contrôleur de stockage (NVMe, AHCI ou USB MSD), monte le système de fichiers et rend le disque accessible.

```forth
disk:init 0= if
    ." Erreur disque" cr
then
```

## Lister un répertoire

```forth
disk:ls chemin
```

Exemple :

```forth
disk:ls \
disk:ls \FORTH\
```

## Lire un fichier

```forth
disk:read nom-fichier ( addr -- bytes_lus )
```

Exemple :

```forth
4096 alloc constant buf

buf disk:read BOOT.FTH
." Lu " . ." octets" cr
```

## Écrire un fichier

```forth
disk:write nom-fichier ( addr len -- )
```

Exemple :

```forth
s" Bonjour depuis EponaForth" drop
buf 27 disk:write LOG.TXT
```

## Interface FAT32 bas niveau

### Informations du filesystem

```forth
fat:info ( -- bps spc fat_lba data_lba root_clus fat_sz nfats )
```

Exemple :

```forth
fat:info
." Bytes/sec=" . ." Sec/cluster=" .
." FAT LBA=" . ." Data LBA=" .
." Root cluster=" . cr
2drop
```

### Cluster racine

```forth
fat:root-clus ( -- cluster )
```

### Conversion cluster vers LBA

```forth
fat:cluster-lba ( cluster -- lba )
```

### Lire une entrée FAT

```forth
fat:read-entry ( cluster -- value )
```

### Écrire une entrée FAT

```forth
fat:write-entry ( cluster value -- ok? )
```

### Lire un cluster

```forth
fat:read-cluster ( cluster buf_addr -- ok? )
```

### Écrire un cluster

```forth
fat:write-cluster ( cluster buf_addr -- ok? )
```

### Allouer un cluster

```forth
fat:alloc-cluster ( -- cluster|0 )
```

### Allouer une chaîne de clusters

```forth
fat:alloc-chain ( count -- first|0 )
```

### Libérer une chaîne

```forth
fat:free-chain ( cluster -- )
```

### Lire les entrées d'un répertoire

```forth
fat:dir-entries ( cluster buf_addr -- n [addr len size is_dir]... )
```

Exemple :

```forth
4096 alloc constant dir-buf

fat:root-clus dir-buf fat:dir-entries
0 do
    is_dir . ." taille=" . ." len=" . ." nom=" type cr
loop
```

### Fin de chaîne

```forth
fat:eoc? ( value -- flag )
```

### Parcourir une chaîne de clusters

```forth
: chaque-cluster ( cluster -- )
    begin
        dup fat:eoc? 0=
    while
        dup ." cluster=" . cr
        fat:read-entry
    repeat
    drop
;
```

## Accès VFS haut niveau

### Via sys:read et sys:write

```forth
buf sys:read MONNOM.TXT
buf 128 sys:write RESULTAT.TXT
```

### Via disk:read et disk:write

```forth
buf disk:read \FORTH\BIBLIO.FTH
buf 1024 disk:write \SORTIE.TXT
```

---

# Réseau TCP/IP

## Initialisation

```forth
net:init ( -- ok? )
```

```forth
net:init 0= if ." Réseau non disponible" cr then
```

## Configuration IP

```forth
192 168 1 50 net:ip!     \ IP : 192.168.1.50
255 255 255 0 net:mask!  \ Masque
192 168 1 1 net:gw!      \ Passerelle
8 8 8 8 net:dns!         \ DNS Google
```

## Lire la configuration

```forth
net:ip@    ( -- a b c d )
```

```forth
net:ip@
." IP : " . ." ." . ." ." . ." ." . cr
```

## DHCP

```forth
net:dhcp ( -- ok? )
```

```forth
net:dhcp if ." IP obtenue par DHCP" cr then
net:ip@
." IP = " . ." ." . ." ." . ." ." . cr
```

## ARP

```forth
net:arp ( a b c d -- ok? )
```

```forth
192 168 1 1 net:arp
if ." Passerelle joignable" cr then
```

## Ping

```forth
net:ping ( a b c d -- ms|-1 )
```

```forth
8 8 8 8 net:ping
dup -1 = if
    drop ." Hôte injoignable" cr
else
    ." Temps aller-retour : " . ." ms" cr
then
```

## UDP

### Envoyer

```forth
net:udp-send
( a b c d dst_port src_port buf_addr len -- ok? )
```

```forth
s" Hello UDP" drop constant udp-msg

192 168 1 255  \ destination
5000           \ port destination
4000           \ port source
udp-msg 9      \ buffer et longueur
net:udp-send drop
```

### Recevoir

```forth
net:udp-recv
( buf_addr maxlen -- actual src_ip_packed src_port )
```

```forth
512 balloc constant udp-buf

udp-buf 512 net:udp-recv
." De port " . ." ip " hex . decimal cr
." Reçu " . ." octets" cr
```

## TCP

### Se connecter

```forth
net:tcp-connect ( a b c d port -- sock|-1 )
```

```forth
93 184 216 34   \ example.com
80              \ port HTTP
net:tcp-connect
dup -1 = if
    drop ." Connexion échouée" cr
else
    ." Connecté, socket = " . cr
then
```

### Envoyer

```forth
net:tcp-send ( sock buf_addr len -- ok? )
```

```forth
s" GET / HTTP/1.0\r\nHost: example.com\r\n\r\n"
2drop constant requete-http
constant requete-http-len

sock requete-http requete-http-len net:tcp-send drop
```

### Recevoir

```forth
net:tcp-recv ( sock buf_addr maxlen -- actual )
```

```forth
2048 balloc constant rep-buf

sock rep-buf 2048 net:tcp-recv
." Réponse " . ." octets" cr
rep-buf swap type
```

### Fermer

```forth
net:tcp-close ( sock -- )
```

```forth
sock net:tcp-close
```

### Exemple HTTP GET complet

```forth
variable sock-http

: http-get-exemple
    8 8 8 8 net:dns!

    \ Résoudre l'hôte
    s" example.com" net:dns
    ." IP résolue : " . . . . cr

    \ Connexion
    93 184 216 34 80 net:tcp-connect
    dup -1 = if drop ." Erreur connexion" cr exit then
    sock-http !

    \ Requête
    s" GET / HTTP/1.0\r\nHost: example.com\r\n\r\n"
    sock-http @ rot rot net:tcp-send drop

    \ Réponse
    2048 balloc constant rep-buf
    sock-http @ rep-buf 2048 net:tcp-recv
    dup 0> if
        ." Reçu " . ." octets" cr
        rep-buf swap type
    else
        drop ." Aucune donnée" cr
    then

    sock-http @ net:tcp-close
;

net:init if http-get-exemple then
```

## HTTP GET simplifié

```forth
net:http-get
( host_addr host_len path_addr path_len
  -- data_addr data_len status )
```

Exemple :

```forth
s" example.com" s" /" net:http-get
." Status HTTP : " . cr
." Taille : " . cr
type
```

## Informations réseau

```forth
net:info       ( -- )
net:status     ( -- link_up? )
net:mac        ( -- mac_lo mac_hi )
net:cards      ( -- n )
net:stack-info ( -- )
net:poll       ( -- )
```

---

# GPU

## Initialisation

```forth
gpu:init ( -- ok? )
```

## Informations

```forth
gpu:info       ( -- )
gpu:resolution ( -- w h )
gpu:accel?     ( -- flag )
gpu:fb-addr    ( -- addr )
gpu:fb-stride  ( -- stride )
```

## Changer la résolution

```forth
1920 1080 gpu:modeset
```

## Dessiner

```forth
gpu:fill ( x y w h color -- )
gpu:line ( x1 y1 x2 y2 color -- )
gpu:text ( x y addr len color scale -- )
gpu:blend ( x y w h color alpha -- )
gpu:blit ( sx sy w h dx dy -- )
```

## Présentation

```forth
gpu:flip  ( -- )
gpu:vsync ( -- )
```

## Multi-écran

```forth
gpu:outputs ( -- n )
gpu:output-info ( idx -- w h enabled )
gpu:output-enable ( idx w h -- ok? )
gpu:output-flip ( idx -- )
gpu:output-disable ( idx -- )
gpu:output-edid ( idx -- valid )
```

Exemple :

```forth
gpu:outputs . cr   \ nombre de sorties

0 gpu:output-info
." Sortie 0 : " . ." x" . ." activée=" . cr

1 1920 1080 gpu:output-enable drop
```

## Curseur hardware

```forth
gpu:cursor     ( x y -- )
gpu:cursor-set ( addr w h hot_x hot_y -- )
```

---

# Audio

## Initialisation HDA

```forth
hda-init ( -- ok? )
```

## Informations

```forth
hda-info ( -- )
```

## Contrôle volume

```forth
200 hda-volume
```

Volume de 0 à 255.

## Bip HDA

```forth
440 500 hda-beep    \ La 440 Hz pendant 500 ms
```

## Lecture audio PCM

```forth
hda-play ( addr len rate -- ok? )
```

Exemple :

```forth
buf 4096 44100 hda-play drop
```

## Arrêt

```forth
hda-stop
```

## État

```forth
hda-status ( -- playing? )
```

---

# Système de sécurité

## Mode sandbox

EponaForth peut restreindre les accès d'un programme via des politiques configurables.

### Limites de mémoire

```forth
mem-bounds ( low high -- )
```

```forth
100 3800 mem-bounds
```

Toute tentative d'accès mémoire hors de `[100, 3800[` est bloquée :

```forth
5000 @ .   \ bloqué et signalé
```

### Accès fichiers

```forth
file-allow     ( addr len -- )
file-revoke-all ( -- )
```

Exemple :

```forth
s" \FORTH\" file-allow

\ Seuls les fichiers dans \FORTH\ sont accessibles
disk:read \SYSTEM.INI    \ bloqué
disk:read \FORTH\APP.FTH \ autorisé
```

Révoquer tous les accès :

```forth
file-revoke-all
```

### Accès réseau

```forth
net-allow  ( -- )
net-revoke ( -- )
```

```forth
net-revoke
net:init   \ sera bloqué
```

## Limite d'instructions

```forth
max-instr     ( -- n )
set-max-instr ( n -- )
```

Exemple :

```forth
100000 set-max-instr
```

Après 100 000 instructions, une erreur est générée :

```text
Dépassement de la limite d'instructions (boucle infinie suspectée).
```

Désactiver la limite :

```forth
0 set-max-instr
```

## Sections critiques

```forth
critical-begin ( -- )
critical-end   ( -- )
```

Une section critique empêche la préemption pendant son exécution.

```forth
critical-begin
    variable-partagée @ 1+ variable-partagée !
critical-end
```

> Si une section critique dure plus de 100 000 instructions, la préemption est forçée avec un avertissement.

## Primitives dangereuses

Les primitives marquées comme dangereuses sont bloquées en mode sécurisé. Les primitives affectées incluent notamment :

- `mmio@`, `mmio!`
- `c@`, `c!`, `w@`, `w!`, `l@`, `l!`
- `fill`, `cmove`
- `phys@`, `phys!`
- `irq-handler`
- `msr@`, `msr!`
- `ioapic-read`, `ioapic-write`
- `fat:write-entry`, `fat:write-cluster`
- `fat:alloc-cluster`, `fat:alloc-chain`, `fat:free-chain`

---

# Exceptions

## Structure try/catch/endtry

```forth
try
    code-risqué
    1 throw
catch
    ." Exception reçue : " . cr
endtry
```

## Lever une exception

```forth
throw ( err -- )
```

La valeur doit être différente de zéro :

```forth
42 throw
```

## Imbrication

```forth
try
    try
        -1 throw
    catch
        ." Exception interne : " . cr
    endtry
catch
    ." Exception externe" cr
endtry
```

## `abort"`

```forth
flag abort" Message d'erreur si vrai"
```

---

# Vocabulaires

## Créer un vocabulaire

```forth
vocabulary mes-mots
```

Ce mot crée un nouveau vocabulaire nommé `mes-mots` et un mot Forth du même nom qui, à l'exécution, pousse ce vocabulaire dans l'ordre de recherche.

## Activer un vocabulaire

```forth
mes-mots definitions
```

Les mots définis ensuite appartiennent à `mes-mots`.

## Ordre de recherche

```forth
only forth
```

Réinitialise l'ordre de recherche à `[FORTH]`.

```forth
also mes-mots
```

Ajoute `mes-mots` à l'ordre de recherche.

```forth
definitions
```

Définit le vocabulaire courant comme étant le dernier ajouté à l'ordre de recherche.

## Exemple complet

```forth
vocabulary graphique

graphique definitions

: cercle ( x y r color -- )
    \ implémentation spécifique à ce vocabulaire
    drop drop drop drop
;

only forth

\ le mot cercle n'est plus visible ici
```

---

# Variables locales

EponaForth supporte des variables locales déclarées entre `{` et `}` dans une définition.

## Syntaxe

```forth
: nom { param1 param2 -- local1 local2 }
    corps
;
```

Les valeurs après `--` sont des variables locales initialisées à zéro.

Les paramètres avant `--` sont dépilés et assignés à des locaux.

## Exemple simple

```forth
: additionner-deux { a b -- }
    a b + . cr
;

3 7 additionner-deux
```

Résultat :

```text
10
```

## Avec variables locales supplémentaires

```forth
: calcul { x y -- résultat }
    x y * résultat !
    résultat @
;
```

## Affectation

```forth
to local-name
```

Exemple :

```forth
: incrémenter { n -- }
    n 1+ to n
    n . cr
;

5 incrémenter
```

---

# Multitâche

## Créer une tâche

```forth
task ( idx -- tid )
```

Exemple :

```forth
: fond
    begin
        ." tick" cr
        500 attendre
    again
;

' fond task
```

## Arrêter une tâche

```forth
stop ( -- )
```

Ce mot arrête la tâche courante.

## Lister les tâches

```forth
tasks ( -- )
```

Exemple de sortie :

```text
#0 principal [Ready]
#1 fond [Ready]
```

## Préemption

Le moteur préempte automatiquement les tâches toutes les `max-instr` instructions.

Une tâche peut se suspendre coopérativement en appelant `attendre`.

## Sections critiques et préemption

```forth
critical-begin
    \ cette zone ne sera pas préemptée
critical-end
```

---

# Débogueur

## Mode pas-à-pas

```forth
step
```

En mode pas-à-pas, l'interpréteur s'arrête à chaque opcode et attend une touche.

| Touche | Action |
|--------|--------|
| `s` ou Entrée | Exécuter l'opcode et s'arrêter au suivant |
| `c` | Continuer jusqu'au prochain breakpoint |
| `t` | Activer ou désactiver le mode trace |
| `p` | Afficher la pile |
| `q` | Quitter le débogueur |
| `h` | Aide |

## Mode trace

```forth
trace
```

En mode trace, chaque opcode est affiché avant son exécution.

Exemple de sortie :

```text
[0000] Push(42)
[0001] CallPrim(22)
42
[0002] Exit
```

## Afficher les opcodes en cours de compilation

```forth
.ops
```

## Breakpoints

```forth
break mon-mot     \ ajouter un breakpoint sur mon-mot
break             \ lister les breakpoints
unbreak mon-mot   \ supprimer un breakpoint
```

## Watchpoints

```forth
watch ma-variable  \ surveiller une variable
watch              \ afficher toutes les valeurs surveillées
unwatch ma-variable
```

## Backtrace

```forth
bt-on   ( -- )
bt      ( -- )
bt-off  ( -- )
```

Exemple de sortie de `bt` :

```text
Backtrace (3 niveaux):
  #0 mon-mot
  #1 appelant
  #2 principal
```

## Profiling JIT

```forth
jit-prof-on
\ exécuter du code
jit-prof
```

Exemple de sortie :

```text
JIT Profiling:
0 +: 15024 calls
1 dup: 8341 calls
2 @: 6200 calls
```

## Réinitialiser le profiling

```forth
jit-prof-reset
jit-prof-off
```

---

# Compilateur JIT

## Architecture

Le JIT compile les mots Forth en **code machine x86_64** dans un buffer de 1 Mo. Les appels aux mots compilés contournent entièrement l'interpréteur.

### Convention de registres

| Registre | Rôle |
|----------|------|
| `R13` | Sommet de pile (TOS) |
| `R15` | Pointeur pile données |
| `R14` | Pointeur pile de retour |
| `R12` | Pointeur mémoire Forth |

### Trampoline

Le trampoline est un stub d'appel qui assure la transition entre Rust et le code JIT :

```rust
let new_tos = trampoline(psp, rsp, tos, mem, fn_ptr);
```

### Fallback interpréteur

Les primitives non compilées nativement passent par `jit_prim_fallback`, qui reconstruit la pile Forth, appelle la primitive Rust, puis remet à jour les registres JIT.

## Activer et désactiver

```forth
jit-on    ( -- )
jit-off   ( -- )
```

## Compiler manuellement

EponaForth compile automatiquement les mots au premier appel. Il est possible de forcer la compilation de tous les mots utilisateur :

```forth
: forcer-jit
    jit-prof-on
    \ exécuter un benchmark
    jit-prof
;
```

## Réinitialiser le cache

```forth
jit-reset ( -- )
```

Vide le buffer de code JIT et force la recompilation.

## Statistiques

```forth
jit-prof ( -- )
```

## Optimisations réalisées

### Constant folding

Deux valeurs constantes suivies d'une primitive arithmétique sont remplacées par leur résultat :

```forth
3 4 +    \ compilé comme Push(7)
2 dup    \ compilé comme Push(2) Push(2)
5 1+     \ compilé comme Push(6)
```

### Inlining

Les petits mots contenant uniquement des `Push` et `CallPrim` sont inlinés jusqu'à 4 niveaux de profondeur et 48 octets estimés.

### Tail-call optimization

```forth
: mon-mot
    autre-mot
;
```

Le dernier appel est compilé comme un `jmp` plutôt qu'un `call/ret`.

### Boucles natives

Les boucles `DO LOOP`, `?DO`, `+LOOP` et `LEAVE` sont compilées en code x86_64 natif utilisant la pile de boucles stockée dans `memory[4064..]`.

## Primitives compilées nativement

Les 48 primitives suivantes ont une implémentation native :

```text
+  -  *  /  mod  dup  drop  swap  over  rot
@  !  =  <>  <  >  <=  >=  0=  0<>  0<  0>
and  or  xor  invert  lshift  rshift
-rot  nip  tuck  2dup  2drop  2swap  2over
?dup  pick  1+  1-  2+  2-  2*  2/
abs  negate  min  max  /mod
+!  i  j  >r  r>  r@
```

---

# Format binaire signé EPJT

## Présentation

Le format `EPJT` permet de sauvegarder et charger le cache JIT avec intégrité et authenticité vérifiées.

## Versions

| Version | Format |
|---------|--------|
| v1 | `JH<header>CD<code>` |
| v2 | `JH<header>DT<dict>|JM<meta>CD<code>` |

Tout le contenu est encodé en hexadécimal ASCII.

## En-tête JitHeader (144 octets)

| Offset | Taille | Champ | Description |
|--------|--------|-------|-------------|
| 0 | 4 | `magic` | `"EPJT"` |
| 4 | 2 | `version` | Version 1 |
| 6 | 2 | `flags` | Bit 0 = signé, bit 3 = portable |
| 8 | 8 | `device_id` | 0 = portable, sinon ID machine |
| 16 | 8 | `compiled_at` | Timestamp |
| 24 | 4 | `word_count` | Nombre de mots compilés |
| 28 | 4 | `code_size` | Taille du code en octets |
| 32 | 2 | `permissions` | Bitmap de permissions |
| 34 | 1 | `sandbox_level` | 0, 1 ou 2 |
| 35 | 3 | `reserved` | Réservé (v2 = `[2, 0, 0]`) |
| 38 | 32 | `code_hash` | SHA-256 du code |
| 70 | 32 | `signature` | HMAC-SHA256 |

## Modes de signature

### Machine

La signature est :

```text
HMAC-SHA256(key=LocalKeyPair.key, payload=dict_bin + code + device_id)
```

Le fichier n'est exécutable que sur la machine ayant généré la clé.

### Portable

La signature est :

```text
HMAC-SHA256(key=EPONA_PORTABLE_KEY, payload=dict_bin + code)
```

Le fichier est exécutable sur tout Epona OS.

## Erreurs de sécurité

| Erreur | Signification |
|--------|---------------|
| `InvalidHeader` | En-tête corrompu |
| `InvalidMagic` | Pas un fichier JIT |
| `UnsupportedVersion` | Version non supportée |
| `WrongDevice` | Mauvaise machine |
| `CodeSizeMismatch` | Taille incorrecte |
| `CodeTampered` | Hash invalide |
| `InvalidSignature` | HMAC invalide |
| `NoKeyPair` | Clé locale absente |
| `PermissionDenied` | USB non disponible |

## Sauvegarder le JIT

### Format machine

```forth
jit-sign
```

### Format portable (depuis Forth)

Depuis Rust :

```rust
jit.save_portable_to("BOOT.JIT", Some(&dict))
```

### Vérifier l'intégrité

```forth
jit-verify ( addr len -- flag )
```

### Afficher l'état

```forth
jit-mode ( -- )
```

Exemple de sortie :

```text
JIT: signé
```

### Charger le JIT depuis le disque

Le chargement et la vérification sont effectués automatiquement lors du démarrage si `BOOT.JIT` est présent sur le périphérique USB.

---

# Guide de création de drivers Forth

## Structure d'un driver

Un driver EponaForth est un fichier `.FTH` qui suit la convention suivante :

```forth
\ ── DRIVER_MON_COMPOSANT.FTH ───────────────────────────────────────

\ Enregistrement du driver auprès du noyau
sys:register mon-composant

\ Variables d'état du driver
variable mon-composant-base
variable mon-composant-ok

\ Initialisation
: mon-composant-init ( -- ok? )
    \ Détecter le matériel
    pci-scan
    \ Chercher le composant par classe PCI...
    1
    mon-composant-ok !
;

\ Lecture
: mon-composant-read ( reg -- val )
    mon-composant-base @ + mmio@
;

\ Écriture
: mon-composant-write ( val reg -- )
    mon-composant-base @ + mmio!
;

\ Informations
: mon-composant-info ( -- )
    ." Mon composant : "
    mon-composant-ok @ if
        ." initialisé"
    else
        ." non initialisé"
    then
    cr
;
```

## Chargement automatique

```forth
sys:load DRIVERS\MON_COMPOSANT.FTH
```

Le driver est compilé et ses mots deviennent disponibles immédiatement.

## Exemple — driver timer PIT

```forth
sys:register pit

variable pit-freq

: pit-init ( freq -- )
    dup pit-freq !
    1193182 swap /
    0xB6 0x43 outb
    dup 0xFF and 0x42 outb
    8 rshift 0x42 outb
    0x61 inb 3 or 0x61 outb
;

: pit-stop ( -- )
    0x61 inb 0xFC and 0x61 outb
;

: pit-beep ( freq ms -- )
    over pit-init
    attendre
    pit-stop
    drop
;
```

Utilisation :

```forth
sys:load DRIVERS\PIT.FTH
440 200 pit-beep
```

## Exemple — driver MMIO générique

```forth
sys:register mmio-dev

variable mmio-base

: mmio-dev-init ( base -- )
    mmio-base !
;

: mmio-dev-read32 ( offset -- val )
    mmio-base @ + l@
;

: mmio-dev-write32 ( val offset -- )
    mmio-base @ + l!
;

: mmio-dev-info
    ." MMIO base : " mmio-base @ hex . decimal cr
;
```

## Log système

```forth
sys:log "Driver initialisé avec succès"
```

## Enregistrement et déchargement

```forth
sys:register mon-driver
sys:unregister          \ no-op, réservé
```

---

# Guide de création d'applications graphiques

## Structure minimale

```forth
: principal
    fb-size canvas-resize
    begin
        \ rendu
        dessiner
        fb-swap
        \ entrées
        touche? drop
    again
;
```

## Exemple — fenêtre avec titre

```forth
0x1E1E2E constant couleur-fond
0x89B4FA constant couleur-titre
0xCDD6F4 constant couleur-texte

: dessiner-fenetre ( x y w h -- )
    \ fond
    4 pick 4 pick 4 pick 4 pick couleur-fond rect
    \ barre de titre
    4 pick 4 pick 4 pick 24 couleur-titre rect
    \ texte titre
    2 + swap 4 + swap
    s" Mon Application" couleur-texte 1 fb-text drop drop
    \ nettoyage pile
    2drop 2drop
;

: dessiner
    0 effacer
    50 50 400 300 dessiner-fenetre
;

: principal
    fb-size canvas-resize
    begin
        dessiner
        fb-swap
        10 attendre
    again
;
```

## Exemple — animation

```forth
variable frame

: dessiner-balle ( -- )
    frame @ 400 mod
    frame @ 2 rshift 200 mod
    20 20
    0xFF6B6B rect
;

: animation
    0x1A1A2E effacer
    dessiner-balle
    fb-swap
    frame @ 1+ frame !
;

: principal
    fb-size canvas-resize
    0 frame !
    begin
        animation
        16 attendre
    again
;
```

## Exemple — application avec widgets

```forth
variable bouton-clique

: action-quitter
    1 bouton-clique !
;

: interface
    widgets-clear
    \ bouton centré
    180 130 120 40 button-push "Quitter" action-quitter
;

: dessiner
    0xF5F5F5 effacer
    0 0 480 300 widgets-draw
;

: principal
    fb-size canvas-resize
    interface
    0 bouton-clique !
    begin
        dessiner
        fb-swap
        10 attendre
        bouton-clique @ if exit then
    again
;
```

## Exemple — bureau multi-fenêtres

```forth
variable nb-fenetres
3 nb-fenetres !

: dessiner-fenetre-n ( idx -- )
    dup 100 * 10 +    \ x
    swap 80 * 10 +    \ y
    200 150           \ w h
    0x2D3561 rect
;

: bureau
    0x1A1A2E effacer
    nb-fenetres @ 0 do
        i dessiner-fenetre-n
    loop
    0 0 480 20 0x333355 rect
    4 5 s" EPONA OS 2.0" 0xFFFFFF 1 fb-text drop drop
    fb-swap
;

: principal
    fb-size canvas-resize
    begin
        bureau
        16 attendre
    again
;
```

## Exemple — application GPU accélérée

```forth
: principal-gpu
    gpu:init 0= if
        ." GPU non disponible, retour canvas" cr
        \ basculer sur le mode canvas
        exit
    then

    gpu:resolution . . cr

    begin
        0 0 1920 1080 0x000022 gpu:fill
        100 100 400 50 0x334488 gpu:fill
        110 110 s" EponaForth GPU" 0xFFFFFF 2 gpu:text
        gpu:flip
        16 attendre
    again
;
```

## Exemple — application réseau avec interface

```forth
variable etat-connexion

: afficher-etat
    0x1A1A2E effacer
    10 10 460 280 0x2D3561 rect
    14 14 s" État réseau" 0x89B4FA 1 fb-text drop drop
    etat-connexion @ if
        14 30 s" Connecté" 0xA6E3A1 1 fb-text drop drop
        net:ip@
        14 46
        s" IP : " fb-text drop drop
    else
        14 30 s" Déconnecté" 0xF38BA8 1 fb-text drop drop
    then
    fb-swap
;

: principal
    fb-size canvas-resize
    0 etat-connexion !
    net:init etat-connexion !
    begin
        afficher-etat
        500 attendre
        net:status etat-connexion !
    again
;
```

---

# Mots compilateur avancés

## Structure `struct` et `field`

```forth
struct
    field .x
    field .y
    field .color
end-struct

create point-1
42 point-1 .x !
100 point-1 .y !
0xFF0000 point-1 .color !
```

## Énumérations

```forth
0 enum ETAT_INIT
  enum ETAT_RUN
  enum ETAT_STOP
drop

variable etat
ETAT_RUN etat !
etat @ ETAT_RUN = if ." En cours" cr then
```

## Synonym

```forth
synonym succ 1+
synonym pred 1-

5 succ .   \ 6
5 pred .   \ 4
```

## Compilation conditionnelle

```forth
[defined] GPU [if]
    ." GPU disponible" cr
[else]
    ." GPU non disponible" cr
[then]
```

## `postpone`

```forth
: mon-if postpone if ; immediate
```

## `>body`

```forth
create mon-buffer
10 allot

' mon-buffer >body .   \ adresse des données
```

---

# Mots ANS étendus

## `fm/mod` — Division plancher

```forth
fm/mod ( d_lo d_hi n -- rem quot )
```

## `sm/rem` — Division symétrique

```forth
sm/rem ( d_lo d_hi n -- rem quot )
```

## `um*` — Multiplication non signée double

```forth
um* ( u1 u2 -- ud_lo ud_hi )
```

## `um/mod` — Division non signée double

```forth
um/mod ( ud_lo ud_hi u1 -- rem quot )
```

## `source`

```forth
source ( -- addr u )
```

Dépose l'adresse et la longueur du buffer d'entrée courant.

## `parse-name`

```forth
parse-name ( "name" -- c-addr u )
```

Extrait le prochain token du buffer d'entrée.

## `parse`

```forth
parse ( char "ccc<char>" -- c-addr u )
```

Extrait du texte jusqu'au délimiteur donné.

## `refill`

```forth
refill ( -- flag )
```

Lit une ligne depuis le clavier dans le buffer d'entrée. Renvoie `-1` si une ligne a été lue, `0` si annulé.

## `>in`

```forth
>in ( -- a-addr )
```

Renvoie l'adresse de la position de parsing dans le buffer d'entrée.

---

*Guide EponaForth — Epona OS 2.0*
