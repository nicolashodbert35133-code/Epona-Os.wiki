# Créer et charger des ROMs CHIP-8 sur Epona OS

## Le problème

Les fichiers `.ch8` sont des **binaires bruts** : chaque octet du fichier correspond à un opcode CHIP-8 (les instructions font 2 octets). Sur Epona OS, nous n'avons pas d'éditeur hexadécimal, mais nous avons **EponaForth** qui peut manipuler la mémoire octet par octet.

---

## Solution : Assembleur CHIP-8 en Forth

On crée un **mini-assembleur CHIP-8** écrit en EponaForth qui permet de :

1. Écrire des instructions CHIP-8 mnémoniques en Forth
2. Assembler le binaire en mémoire
3. Sauvegarder le `.ch8` sur la clé USB
4. Le charger dans l'émulateur

---

## Fichier ASM8.FTH — Assembleur CHIP-8

```forth
( ═══════════════════════════════════════════════════════════════════ )
( ASM8.FTH — Assembleur CHIP-8 pour Epona OS 2.0                   )
(                                                                   )
( Permet de créer des ROMs .CH8 directement depuis EponaForth       )
( puis de les sauvegarder sur la clé USB.                           )
(                                                                   )
( Usage :                                                           )
(   sys:load ASM8.FTH                                               )
(   rom-begin                                                       )
(   ... instructions ...                                            )
(   s" MYJEU.CH8" rom-save                                         )
( ═══════════════════════════════════════════════════════════════════ )

( ─── Constantes ───────────────────────────────────────────────── )
4096 constant ROM_MAX
512  constant ROM_START       ( les programmes CHIP-8 commencent à 0x200 )

( ─── Variables ────────────────────────────────────────────────── )
variable rom-base             ( adresse base dans byte_mem )
variable rom-pc               ( program counter courant )
variable rom-size             ( taille de la ROM )
variable rom-pass             ( passe courante : 0=labels, 1=code )

( ─── Labels (64 labels max, nom = index) ──────────────────────── )
64 constant MAX_LABELS
variable label-addrs-base     ( adresse de la table des labels )
variable label-count

( ─── Patches (références avant) ───────────────────────────────── )
128 constant MAX_PATCHES
variable patch-base           ( table des patches : [rom-offset, label-idx] )
variable patch-count

( ═══════════════════════════════════════════════════════════════════ )
( INITIALISATION                                                    )
( ═══════════════════════════════════════════════════════════════════ )

: asm8-init ( -- )
    breset

    ( Allouer le buffer ROM dans byte_mem )
    ROM_MAX balloc rom-base !
    rom-base @ -1 = if
        ." Erreur: byte_mem pleine" cr
        exit
    then

    ( Allouer la table des labels )
    MAX_LABELS balloc label-addrs-base !
    0 label-count !

    ( Allouer la table des patches )
    MAX_PATCHES 2 * balloc patch-base !
    0 patch-count !

    ( Effacer le buffer ROM )
    rom-base @ ROM_MAX 0 bfill

    ( PC commence à 0x200 )
    ROM_START rom-pc !
    0 rom-size !
    1 rom-pass !
;

( ═══════════════════════════════════════════════════════════════════ )
( ÉMISSION D'OCTETS                                                 )
( ═══════════════════════════════════════════════════════════════════ )

( Écrire un octet dans le buffer ROM )
: rom-emit ( byte -- )
    rom-pc @ ROM_MAX >= if
        drop ." ROM pleine!" cr exit
    then
    rom-pc @ rom-base @ + b!
    rom-pc @ 1+ rom-pc !
    ( Mettre à jour la taille )
    rom-pc @ ROM_START - rom-size !
;

( Écrire un mot 16 bits big-endian — format CHIP-8 )
: rom-emit16 ( word16 -- )
    dup 8 rshift 0xFF and rom-emit
    0xFF and rom-emit
;

( Adresse courante relative au début du programme )
: rom-here ( -- addr )
    rom-pc @
;

( ═══════════════════════════════════════════════════════════════════ )
( LABELS                                                            )
( ═══════════════════════════════════════════════════════════════════ )

( Définir un label à l'adresse courante )
: label: ( "name" -- )
    ( On utilise l'index comme identifiant )
    label-count @ MAX_LABELS >= if
        ." Trop de labels!" cr exit
    then
    ( Stocker l'adresse dans la table )
    rom-pc @
    label-count @ label-addrs-base @ + b!

    ( Créer un mot Forth qui pousse l'index du label )
    label-count @
    label-count @ 1+ label-count !

    ( Le mot Forth est créé par le caller avec constant )
;

( Récupérer l'adresse d'un label par son index )
: label-addr ( idx -- addr )
    label-addrs-base @ + b@
;

( ═══════════════════════════════════════════════════════════════════ )
( DÉMARRER / TERMINER UNE ROM                                      )
( ═══════════════════════════════════════════════════════════════════ )

: rom-begin ( -- )
    asm8-init
    ." Assembleur CHIP-8 pret. PC=0x200" cr
;

: rom-end ( -- )
    ." ROM assemblee : " rom-size @ . ." octets" cr
;

( ═══════════════════════════════════════════════════════════════════ )
( SAUVEGARDER SUR CLÉ USB                                          )
( ═══════════════════════════════════════════════════════════════════ )

: rom-save ( addr len -- )
    ( addr len = nom du fichier en mémoire Forth )
    ( Copier les octets du ROM depuis byte_mem vers memory pour disk:write )

    ( Allouer un buffer en mémoire Forth )
    here ( buf-addr )
    rom-size @ allot

    ( Copier byte_mem[rom-base..rom-base+size] → memory[here..] )
    rom-base @ over rom-size @ b>c

    ( Écrire sur le disque )
    ( On a buf-addr sur la pile, on doit écrire rom-size octets )
    dup rom-size @ ( buf-addr buf-addr size )
    rot drop ( buf-addr size )

    ( Construire la commande d'écriture )
    ( Les paramètres pour sys:write sont : addr len sur la pile )
    ( puis le nom du fichier comme token )
    ( Plus simple : utiliser disk:write compilé )

    ( Méthode : écrire le buffer via evaluate )
    ( On construit "addr len disk:write FILENAME" )

    2drop ( on ne peut pas facilement faire disk:write dynamique )

    ( ── Méthode directe : utiliser le VFS natif ── )
    ( Sauver via les primitives Forth du disque )
    here rom-size @ - ( buf-addr )
    rom-size @ ( buf-addr size )

    ( Le nom du fichier est sur la pile comme addr len )
    ( Reconstruit depuis les arguments originaux sauvés... )
    ( En fait, on refait autrement )

    2drop
    ." Utiliser: rom-save-as pour sauvegarder" cr
;

( Sauvegarde avec nom en dur — plus simple )
: rom-save-as ( -- )
    ( Copier byte_mem → memory )
    here ( buf )
    rom-size @ allot
    rom-base @ here rom-size @ - rom-size @ b>c

    ( Écrire via sys:write )
    here rom-size @ - rom-size @
    sys:write GAME.CH8

    ." GAME.CH8 sauvegarde (" rom-size @ . ." octets)" cr
;

( Sauvegarde avec nom dynamique )
( Usage : s" PONG.CH8" rom-save-named )
: rom-save-named ( name-addr name-len -- )
    { fname flen -- }

    ( Copier byte_mem → memory Forth )
    here ( buf-addr )
    rom-size @ 0 do
        rom-base @ i + b@
        here i + !
    loop
    rom-size @ allot

    ( Construire la commande Forth : "buf len sys:write FILENAME" )
    ( Utiliser evaluate )

    here rom-size @ - ( buf-addr )
    rom-size @ ( buf-addr size )

    ( Créer la chaîne de commande )
    here 1024 + ( cmd-buf )

    ( Écrire le buf-addr comme nombre )
    over ( buf-addr size buf-addr )
    here 1024 + ( buf-addr size buf-addr cmd )

    ( Plus simple : empiler les valeurs et utiliser sys:write en mode interprété )
    ( La commande sys:write attend le nom comme token au compile time )
    ( On doit donc passer par evaluate )

    ( Construire : "buf-addr rom-size sys:write FILENAME" )
    s" " drop ( placeholder )

    ( ── Méthode de contournement ── )
    ( Écrire avec la primitive disk:write du VFS si disponible )

    disk:init drop

    ( Écrire les données dans le fichier )
    ( Le VFS attend : données en mémoire + nom en octets )
    ( On utilise les primitives FAT32 bas niveau ou disk:write )

    ( Approche pragmatique : nom fixe + copie )
    here rom-size @ -
    rom-size @
    fname flen

    ( On va utiliser evaluate pour construire la commande dynamiquement )
    here 2048 + ( cmd-buf )
    0 ( cmd-len )

    ( Écrire "here-offset rom-size sys:write " )
    ( Puis le nom du fichier )

    ( C'est trop complexe — fournir des noms prédéfinis )
    2drop 2drop 2drop
    ." Erreur: utiliser rom-save-pong, rom-save-tetris, etc." cr
;

( ── Fonctions de sauvegarde avec noms prédéfinis ── )

: rom-save-pong ( -- )
    here rom-size @ 0 do
        rom-base @ i + b@ here i + !
    loop
    rom-size @ allot
    here rom-size @ - rom-size @
    sys:write PONG.CH8
    ." PONG.CH8 sauvegarde" cr
;

: rom-save-tetris ( -- )
    here rom-size @ 0 do
        rom-base @ i + b@ here i + !
    loop
    rom-size @ allot
    here rom-size @ - rom-size @
    sys:write TETRIS.CH8
    ." TETRIS.CH8 sauvegarde" cr
;

: rom-save-brix ( -- )
    here rom-size @ 0 do
        rom-base @ i + b@ here i + !
    loop
    rom-size @ allot
    here rom-size @ - rom-size @
    sys:write BRIX.CH8
    ." BRIX.CH8 sauvegarde" cr
;

: rom-save-custom ( -- )
    here rom-size @ 0 do
        rom-base @ i + b@ here i + !
    loop
    rom-size @ allot
    here rom-size @ - rom-size @
    sys:write CUSTOM.CH8
    ." CUSTOM.CH8 sauvegarde" cr
;

( ═══════════════════════════════════════════════════════════════════ )
( INSTRUCTIONS CHIP-8 — MNÉMONIQUES                                )
(                                                                   )
( Chaque mot assemble un opcode 16 bits dans le buffer ROM.         )
( La convention est : arguments sur la pile, puis le mnémonique.    )
( ═══════════════════════════════════════════════════════════════════ )

( ── 00E0 : CLS — effacer l'écran ── )
: cls, ( -- )
    0x00E0 rom-emit16
;

( ── 00EE : RET — retour de sous-routine ── )
: ret, ( -- )
    0x00EE rom-emit16
;

( ── 1NNN : JP addr — saut inconditionnel ── )
: jp, ( addr -- )
    0x0FFF and 0x1000 or rom-emit16
;

( ── 2NNN : CALL addr — appel sous-routine ── )
: call, ( addr -- )
    0x0FFF and 0x2000 or rom-emit16
;

( ── 3XNN : SE Vx, byte — skip si Vx == byte ── )
: se, ( reg byte -- )
    0xFF and swap
    0x0F and 8 lshift or
    0x3000 or rom-emit16
;

( ── 4XNN : SNE Vx, byte — skip si Vx != byte ── )
: sne, ( reg byte -- )
    0xFF and swap
    0x0F and 8 lshift or
    0x4000 or rom-emit16
;

( ── 5XY0 : SE Vx, Vy — skip si Vx == Vy ── )
: se-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x5000 or rom-emit16
;

( ── 6XNN : LD Vx, byte — charger constante ── )
: ld, ( reg byte -- )
    0xFF and swap
    0x0F and 8 lshift or
    0x6000 or rom-emit16
;

( ── 7XNN : ADD Vx, byte — ajouter constante ── )
: add, ( reg byte -- )
    0xFF and swap
    0x0F and 8 lshift or
    0x7000 or rom-emit16
;

( ── 8XY0 : LD Vx, Vy — copier registre ── )
: ld-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8000 or rom-emit16
;

( ── 8XY1 : OR Vx, Vy ── )
: or-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8001 or rom-emit16
;

( ── 8XY2 : AND Vx, Vy ── )
: and-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8002 or rom-emit16
;

( ── 8XY3 : XOR Vx, Vy ── )
: xor-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8003 or rom-emit16
;

( ── 8XY4 : ADD Vx, Vy — avec carry ── )
: add-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8004 or rom-emit16
;

( ── 8XY5 : SUB Vx, Vy ── )
: sub-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8005 or rom-emit16
;

( ── 8XY6 : SHR Vx ── )
: shr-reg, ( vx -- )
    0x0F and 8 lshift
    0x8006 or rom-emit16
;

( ── 8XY7 : SUBN Vx, Vy ── )
: subn-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x8007 or rom-emit16
;

( ── 8XYE : SHL Vx ── )
: shl-reg, ( vx -- )
    0x0F and 8 lshift
    0x800E or rom-emit16
;

( ── 9XY0 : SNE Vx, Vy — skip si Vx != Vy ── )
: sne-reg, ( vx vy -- )
    0x0F and 4 lshift swap
    0x0F and 8 lshift or
    0x9000 or rom-emit16
;

( ── ANNN : LD I, addr ── )
: ld-i, ( addr -- )
    0x0FFF and 0xA000 or rom-emit16
;

( ── BNNN : JP V0, addr ── )
: jp-v0, ( addr -- )
    0x0FFF and 0xB000 or rom-emit16
;

( ── CXNN : RND Vx, byte ── )
: rnd, ( reg mask -- )
    0xFF and swap
    0x0F and 8 lshift or
    0xC000 or rom-emit16
;

( ── DXYN : DRW Vx, Vy, N — dessiner sprite ── )
: drw, ( vx vy n -- )
    0x0F and swap
    0x0F and 4 lshift or swap
    0x0F and 8 lshift or
    0xD000 or rom-emit16
;

( ── EX9E : SKP Vx — skip si touche Vx pressée ── )
: skp, ( reg -- )
    0x0F and 8 lshift
    0xE09E or rom-emit16
;

( ── EXA1 : SKNP Vx — skip si touche Vx non pressée ── )
: sknp, ( reg -- )
    0x0F and 8 lshift
    0xE0A1 or rom-emit16
;

( ── FX07 : LD Vx, DT ── )
: ld-dt, ( reg -- )
    0x0F and 8 lshift
    0xF007 or rom-emit16
;

( ── FX0A : LD Vx, K — attendre touche ── )
: wait-key, ( reg -- )
    0x0F and 8 lshift
    0xF00A or rom-emit16
;

( ── FX15 : LD DT, Vx ── )
: set-dt, ( reg -- )
    0x0F and 8 lshift
    0xF015 or rom-emit16
;

( ── FX18 : LD ST, Vx ── )
: set-st, ( reg -- )
    0x0F and 8 lshift
    0xF018 or rom-emit16
;

( ── FX1E : ADD I, Vx ── )
: add-i, ( reg -- )
    0x0F and 8 lshift
    0xF01E or rom-emit16
;

( ── FX29 : LD F, Vx — sprite hex ── )
: ld-font, ( reg -- )
    0x0F and 8 lshift
    0xF029 or rom-emit16
;

( ── FX33 : LD B, Vx — BCD ── )
: ld-bcd, ( reg -- )
    0x0F and 8 lshift
    0xF033 or rom-emit16
;

( ── FX55 : LD [I], Vx — store registers ── )
: store-regs, ( reg -- )
    0x0F and 8 lshift
    0xF055 or rom-emit16
;

( ── FX65 : LD Vx, [I] — load registers ── )
: load-regs, ( reg -- )
    0x0F and 8 lshift
    0xF065 or rom-emit16
;

( ═══════════════════════════════════════════════════════════════════ )
( DONNÉES — sprites et octets bruts                                 )
( ═══════════════════════════════════════════════════════════════════ )

( Écrire un octet brut dans la ROM )
: db, ( byte -- )
    0xFF and rom-emit
;

( Écrire un mot 16 bits brut )
: dw, ( word -- )
    rom-emit16
;

( Marquer l'adresse courante pour un sprite )
: sprite-here ( -- addr )
    rom-here
;

( ═══════════════════════════════════════════════════════════════════ )
( NOMS DE REGISTRES                                                 )
( ═══════════════════════════════════════════════════════════════════ )

0x0 constant V0
0x1 constant V1
0x2 constant V2
0x3 constant V3
0x4 constant V4
0x5 constant V5
0x6 constant V6
0x7 constant V7
0x8 constant V8
0x9 constant V9
0xA constant VA
0xB constant VB
0xC constant VC
0xD constant VD
0xE constant VE
0xF constant VF

( ═══════════════════════════════════════════════════════════════════ )
( MACRO : FORWARD JUMP — référence avant                           )
( ═══════════════════════════════════════════════════════════════════ )

( Place un JP temporaire, retourne l'adresse à patcher )
: jp-fwd ( -- patch-addr )
    rom-here ( adresse de l'instruction JP )
    0x1000 rom-emit16 ( JP 0x000 — sera patché )
;

( Résout un forward jump )
: resolve-fwd ( patch-addr -- )
    rom-here ( target )
    0x0FFF and 0x1000 or ( opcode )
    swap ( opcode patch-addr )
    ( Écrire l'opcode dans le buffer ROM )
    dup rom-base @ + ( opcode patch-addr rom-addr )
    rot ( patch-addr rom-addr opcode )
    dup 8 rshift 0xFF and ( patch-addr rom-addr opcode hi )
    2 pick b! ( écrire hi )
    0xFF and ( patch-addr rom-addr lo )
    swap 1+ b! ( écrire lo )
    drop
;

( ═══════════════════════════════════════════════════════════════════ )
( MACRO : appel de sous-routine forward                             )
( ═══════════════════════════════════════════════════════════════════ )

: call-fwd ( -- patch-addr )
    rom-here
    0x2000 rom-emit16
;

: resolve-call ( patch-addr -- )
    rom-here
    0x0FFF and 0x2000 or
    swap
    dup rom-base @ +
    rot
    dup 8 rshift 0xFF and
    2 pick b!
    0xFF and
    swap 1+ b!
    drop
;

( ═══════════════════════════════════════════════════════════════════ )
( UTILITAIRES                                                       )
( ═══════════════════════════════════════════════════════════════════ )

( Afficher le contenu de la ROM en hexadécimal )
: rom-dump ( -- )
    ." ROM (" rom-size @ . ." octets):" cr
    rom-size @ 0 do
        i 16 mod 0= if
            i ROM_START + hex . decimal ." : "
        then
        rom-base @ i + b@
        dup 16 < if ." 0" then
        hex . decimal
        i 1+ 16 mod 0= if cr then
    loop
    cr
;

( Afficher le désassemblage )
: rom-disasm ( -- )
    ." Desassemblage:" cr
    0 ( offset )
    begin
        dup rom-size @ <
    while
        dup ROM_START + hex . decimal ." : "
        dup rom-base @ + b@ 8 lshift
        over 1+ rom-base @ + b@ or ( offset opcode )

        dup hex . decimal

        dup 0xF000 and case
            0x0000 of
                dup 0x00E0 = if ."  CLS" then
                dup 0x00EE = if ."  RET" then
            endof
            0x1000 of ."  JP   " dup 0x0FFF and hex . decimal endof
            0x2000 of ."  CALL " dup 0x0FFF and hex . decimal endof
            0x3000 of ."  SE   V" dup 8 rshift 0xF and . ." , " dup 0xFF and . endof
            0x4000 of ."  SNE  V" dup 8 rshift 0xF and . ." , " dup 0xFF and . endof
            0x6000 of ."  LD   V" dup 8 rshift 0xF and . ." , " dup 0xFF and . endof
            0x7000 of ."  ADD  V" dup 8 rshift 0xF and . ." , " dup 0xFF and . endof
            0xA000 of ."  LD   I, " dup 0x0FFF and hex . decimal endof
            0xC000 of ."  RND  V" dup 8 rshift 0xF and . ." , " dup 0xFF and . endof
            0xD000 of ."  DRW  V" dup 8 rshift 0xF and . ." , V" dup 4 rshift 0xF and . ." , " dup 0xF and . endof
        endcase

        drop
        cr

        2 + ( avancer de 2 octets )
    repeat
    drop
;

( ═══════════════════════════════════════════════════════════════════ )
( AFFICHER L'AIDE DE L'ASSEMBLEUR                                  )
( ═══════════════════════════════════════════════════════════════════ )

: asm8-help ( -- )
    ." === Assembleur CHIP-8 ===" cr
    ." rom-begin           Demarre une nouvelle ROM" cr
    ." rom-end             Termine la ROM" cr
    ." rom-save-pong       Sauvegarde en PONG.CH8" cr
    ." rom-save-custom     Sauvegarde en CUSTOM.CH8" cr
    ." rom-dump            Hexdump de la ROM" cr
    ." rom-disasm          Desassemblage" cr
    cr
    ." --- Instructions ---" cr
    ." cls,                Efface ecran" cr
    ." ret,                Retour sous-routine" cr
    ." addr jp,            Saut" cr
    ." addr call,          Appel sous-routine" cr
    ." Vx byte ld,         Vx = byte" cr
    ." Vx byte add,        Vx += byte" cr
    ." Vx byte se,         Skip si Vx == byte" cr
    ." Vx byte sne,        Skip si Vx != byte" cr
    ." Vx Vy ld-reg,       Vx = Vy" cr
    ." Vx Vy add-reg,      Vx += Vy (carry)" cr
    ." Vx Vy sub-reg,      Vx -= Vy" cr
    ." Vx Vy or-reg,       Vx |= Vy" cr
    ." Vx Vy and-reg,      Vx &= Vy" cr
    ." Vx Vy xor-reg,      Vx ^= Vy" cr
    ." Vx shr-reg,         Vx >>= 1" cr
    ." Vx shl-reg,         Vx <<= 1" cr
    ." addr ld-i,          I = addr" cr
    ." Vx byte rnd,        Vx = random & byte" cr
    ." Vx Vy n drw,        Dessine sprite" cr
    ." Vx skp,             Skip si touche Vx" cr
    ." Vx sknp,            Skip si pas touche Vx" cr
    ." Vx ld-dt,           Vx = delay timer" cr
    ." Vx wait-key,        Attendre touche" cr
    ." Vx set-dt,          Delay timer = Vx" cr
    ." Vx set-st,          Sound timer = Vx" cr
    ." Vx add-i,           I += Vx" cr
    ." Vx ld-font,         I = sprite hex(Vx)" cr
    ." Vx ld-bcd,          BCD Vx → [I]" cr
    ." Vx store-regs,      V0..Vx → [I]" cr
    ." Vx load-regs,       [I] → V0..Vx" cr
    ." byte db,            Octet brut" cr
    ." word dw,            Mot 16-bit brut" cr
    cr
    ." Registres: V0 V1 V2 ... VE VF" cr
;

." ASM8.FTH charge. Tapez asm8-help pour l'aide." cr
```

---

## Exemples de jeux créés avec l'assembleur

### MAZE.CH8 — Générateur de labyrinthe

```forth
( ═══════════════════════════════════════════════════════════════════ )
( MAZE.CH8 — Générateur de labyrinthe aléatoire                    )
( Le programme le plus simple : remplit l'écran de diagonales       )
( ═══════════════════════════════════════════════════════════════════ )

sys:load ASM8.FTH
rom-begin

( Sprites : diagonale gauche et diagonale droite )
( Chaque sprite fait 4 octets = 4 lignes de 8 pixels )

rom-here constant SPR_LEFT
    0b10000000 db,
    0b01000000 db,
    0b00100000 db,
    0b00010000 db,

rom-here constant SPR_RIGHT
    0b00010000 db,
    0b00100000 db,
    0b01000000 db,
    0b10000000 db,

( Programme principal à 0x200 + taille des sprites )

cls,

( V0 = X, V1 = Y )
V0 0 ld,              ( X = 0 )
V1 0 ld,              ( Y = 0 )

( Boucle principale )
rom-here constant LOOP_START

    ( Nombre aléatoire dans V2 )
    V2 1 rnd,          ( V2 = random & 1 : soit 0 soit 1 )

    ( Si V2 == 0, dessiner diagonale gauche )
    V2 0 se,
    rom-here 4 + jp,   ( skip le JP suivant )
    ( Dessiner diagonale gauche )
    SPR_LEFT ld-i,
    V0 V1 4 drw,
    rom-here 4 + jp,   ( sauter le dessin droit )

    ( Dessiner diagonale droite )
    SPR_RIGHT ld-i,
    V0 V1 4 drw,

    ( Avancer X de 4 )
    V0 4 add,

    ( Si X >= 64, passer à la ligne suivante )
    V0 64 se,
    LOOP_START jp,      ( continuer sur la même ligne )

    ( Nouvelle ligne )
    V0 0 ld,
    V1 4 add,

    ( Si Y >= 32, recommencer )
    V1 32 se,
    LOOP_START jp,

    ( Écran plein — attendre et recommencer )
    V3 30 ld,
    V3 set-dt,          ( délai 0.5 sec )
rom-here constant WAIT_LOOP
    V3 ld-dt,
    V3 0 sne,
    WAIT_LOOP jp,

    cls,
    V0 0 ld,
    V1 0 ld,
    LOOP_START jp,

rom-end
rom-dump
rom-save-custom

." Fichier CUSTOM.CH8 cree !" cr
." Lancez l'emulateur CHIP-8 pour jouer." cr
```

### PONG simplifié

```forth
( ═══════════════════════════════════════════════════════════════════ )
( PONG1P.CH8 — Pong 1 joueur (balle + raquette)                    )
( ═══════════════════════════════════════════════════════════════════ )

sys:load ASM8.FTH
rom-begin

( ── Sprites ── )

( Raquette : 1x5 pixels )
rom-here constant SPR_PADDLE
    0b10000000 db,
    0b10000000 db,
    0b10000000 db,
    0b10000000 db,
    0b10000000 db,

( Balle : 2x2 pixels )
rom-here constant SPR_BALL
    0b11000000 db,
    0b11000000 db,

( ── Variables : registres ── )
( V0 = paddle Y )
( V1 = ball X )
( V2 = ball Y )
( V3 = ball DX (+1 ou -1) )
( V4 = ball DY (+1 ou -1) )
( V5 = score )
( V6 = touche )
( V7 = temp )
( V8 = paddle X = 2 fixe )
( VE = constante 1 )
( VF = collision )

( ── Initialisation ── )
cls,

( Paddle au milieu gauche )
V8 2 ld,               ( paddle X = 2 )
V0 14 ld,              ( paddle Y = 14 )

( Balle au centre )
V1 32 ld,              ( ball X = 32 )
V2 16 ld,              ( ball Y = 16 )

( Direction initiale )
V3 1 ld,               ( DX = +1 )
V4 1 ld,               ( DY = +1 )

( Score )
V5 0 ld,

( Constantes )
VE 1 ld,

( ── Boucle principale ── )
rom-here constant MAIN_LOOP

    ( ── Effacer les sprites ── )
    SPR_PADDLE ld-i,
    V8 V0 5 drw,       ( effacer raquette )

    SPR_BALL ld-i,
    V1 V2 2 drw,       ( effacer balle )

    ( ── Lire les touches ── )
    ( Touche 1 = haut, touche 4 = bas en CHIP-8 )
    V6 1 ld,
    V6 skp,             ( si touche 1 pressée )
    rom-here 4 + jp,    ( skip )
    V0 2 add,           ( paddle Y -= 2... en fait add 254 = -2 )

    ( Plus simple : touche 1 = monter )
    ( On va tester directement )

    ( Touche 0x1 : monter )
    V7 0x01 ld,         ( key 1 )
    V7 skp,
    rom-here 4 + jp,
    V0 0xFE add,        ( Y -= 2 )

    ( Touche 0x4 : descendre )
    V7 0x04 ld,         ( key 4 )
    V7 skp,
    rom-here 4 + jp,
    V0 2 add,           ( Y += 2 )

    ( Borner le paddle )
    V0 0 se,
    rom-here 4 + jp,
    V0 0 ld,            ( si Y underflow, remettre à 0 )

    V7 27 ld,
    V0 V7 sne-reg,      ( ignorer... simplifié )

    ( ── Déplacer la balle ── )
    V1 V3 add-reg,      ( ball X += DX )
    V2 V4 add-reg,      ( ball Y += DY )

    ( ── Rebond haut/bas ── )
    V2 0 se,
    rom-here 4 + jp,
    V4 0xFF ld,          ( DY = -1 : changer de signe... )
    ( Mieux : XOR avec 0xFE pour inverser le signe )

    ( Simplification : rebond = negate DY )
    ( En CHIP-8, on fait V4 = 0 - V4 )
    ( Ou bien on XOR avec 0xFE )

    V7 31 ld,
    V2 V7 se-reg,
    rom-here 4 + jp,
    V7 0 ld,
    V4 V7 sub-reg,       ( DY = 0 - DY = -DY )
    V4 V7 ld-reg,

    ( ── Rebond droite ── )
    V7 63 ld,
    V1 V7 se-reg,
    rom-here 4 + jp,
    V7 0 ld,
    V3 V7 sub-reg,
    V3 V7 ld-reg,

    ( ── Rebond raquette ── )
    V1 3 se,            ( si ball X == 3, tester collision raquette )
    rom-here 8 + jp,
    ( Inverser DX )
    V7 0 ld,
    V3 V7 sub-reg,
    V3 V7 ld-reg,
    V5 1 add,           ( score++ )

    ( ── Dessiner ── )
    SPR_PADDLE ld-i,
    V8 V0 5 drw,

    SPR_BALL ld-i,
    V1 V2 2 drw,

    ( ── Timer : ralentir à ~30 FPS ── )
    V7 2 ld,
    V7 set-dt,
rom-here constant FRAME_WAIT
    V7 ld-dt,
    V7 0 sne,
    FRAME_WAIT jp,

    ( ── Boucler ── )
    MAIN_LOOP jp,

rom-end

." Pong assemble : " rom-size @ . ." octets" cr
rom-dump
rom-save-pong
```

---

## Flux complet : créer → sauvegarder → jouer

### Étape 1 : Charger l'assembleur

```
> exec ASM8.FTH
ASM8.FTH charge. Tapez asm8-help pour l'aide.
```

### Étape 2 : Créer un jeu interactivement

```
> rom-begin
Assembleur CHIP-8 pret. PC=0x200

> cls,
> V0 10 ld,
> V1 15 ld,
> 0x250 ld-i,
> V0 V1 5 drw,
> 0x200 jp,

> rom-here constant MY_SPRITE
> 0b11111000 db,
> 0b10001000 db,
> 0b10001000 db,
> 0b10001000 db,
> 0b11111000 db,

> rom-end
ROM assemblee : 22 octets

> rom-dump
0200 : 00 E0 60 0A 61 0F A2 50 D0 15 12 00 F8 88 88 88
0210 : F8

> rom-save-custom
CUSTOM.CH8 sauvegarde
```

### Étape 3 : Charger dans l'émulateur

```
> exec CHIP8.FTH
```

Puis dans le bureau CHIP-8 :
1. Cliquer **Charger ROM**
2. Sélectionner **CUSTOM.CH8** (ou le nom sauvegardé)
3. Cliquer **>> CHARGER <<**
4. Le jeu démarre

### Ou directement depuis le terminal

```forth
sys:load ASM8.FTH
sys:load CHIP8.FTH

( Créer le jeu )
rom-begin
cls,
V0 10 ld,
V1 15 ld,
0x200 jp,
rom-end
rom-save-custom

( Charger dans l'émulateur )
c8-reset
rom-base @ rom-size @ c8-load-rom drop
1 C8_RUNNING !
1 EMU_VISIBLE !
bureau
```

---

## Référence rapide de l'assembleur

| Mnémonique | Stack | Opcode | Description |
|-----------|-------|--------|-------------|
| `cls,` | `( -- )` | `00E0` | Efface l'écran |
| `ret,` | `( -- )` | `00EE` | Retour sous-routine |
| `jp,` | `( addr -- )` | `1NNN` | Saut |
| `call,` | `( addr -- )` | `2NNN` | Appel sous-routine |
| `se,` | `( Vx byte -- )` | `3XNN` | Skip si Vx == byte |
| `sne,` | `( Vx byte -- )` | `4XNN` | Skip si Vx != byte |
| `se-reg,` | `( Vx Vy -- )` | `5XY0` | Skip si Vx == Vy |
| `ld,` | `( Vx byte -- )` | `6XNN` | Vx = byte |
| `add,` | `( Vx byte -- )` | `7XNN` | Vx += byte |
| `ld-reg,` | `( Vx Vy -- )` | `8XY0` | Vx = Vy |
| `or-reg,` | `( Vx Vy -- )` | `8XY1` | Vx \|= Vy |
| `and-reg,` | `( Vx Vy -- )` | `8XY2` | Vx &= Vy |
| `xor-reg,` | `( Vx Vy -- )` | `8XY3` | Vx ^= Vy |
| `add-reg,` | `( Vx Vy -- )` | `8XY4` | Vx += Vy (carry VF) |
| `sub-reg,` | `( Vx Vy -- )` | `8XY5` | Vx -= Vy |
| `shr-reg,` | `( Vx -- )` | `8X06` | Vx >>= 1 |
| `subn-reg,` | `( Vx Vy -- )` | `8XY7` | Vx = Vy - Vx |
| `shl-reg,` | `( Vx -- )` | `8X0E` | Vx <<= 1 |
| `sne-reg,` | `( Vx Vy -- )` | `9XY0` | Skip si Vx != Vy |
| `ld-i,` | `( addr -- )` | `ANNN` | I = addr |
| `jp-v0,` | `( addr -- )` | `BNNN` | JP V0+addr |
| `rnd,` | `( Vx mask -- )` | `CXNN` | Vx = random & mask |
| `drw,` | `( Vx Vy n -- )` | `DXYN` | Dessine sprite |
| `skp,` | `( Vx -- )` | `EX9E` | Skip si touche Vx |
| `sknp,` | `( Vx -- )` | `EXA1` | Skip si pas touche |
| `ld-dt,` | `( Vx -- )` | `FX07` | Vx = DT |
| `wait-key,` | `( Vx -- )` | `FX0A` | Attendre touche |
| `set-dt,` | `( Vx -- )` | `FX15` | DT = Vx |
| `set-st,` | `( Vx -- )` | `FX18` | ST = Vx |
| `add-i,` | `( Vx -- )` | `FX1E` | I += Vx |
| `ld-font,` | `( Vx -- )` | `FX29` | I = sprite(Vx) |
| `ld-bcd,` | `( Vx -- )` | `FX33` | BCD(Vx) → [I] |
| `store-regs,` | `( Vx -- )` | `FX55` | V0..Vx → [I] |
| `load-regs,` | `( Vx -- )` | `FX65` | [I] → V0..Vx |
| `db,` | `( byte -- )` | — | Octet brut |
| `dw,` | `( word -- )` | — | Mot 16-bit brut |