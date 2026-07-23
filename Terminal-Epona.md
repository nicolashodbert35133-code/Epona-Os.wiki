# Documentation du Terminal Epona OS 2.0

---

## Présentation du terminal

Le terminal d'Epona OS 2.0 est un shell interactif intégré au bureau. Il accepte à la fois des **commandes système** et du **code Forth direct**. Toute ligne non reconnue comme commande est transmise directement à l'interpréteur EponaForth.

---

## Commandes disponibles

### `aide` ou `help`

Affiche la liste de toutes les commandes disponibles.

```
> aide
```

---

### `effacer` ou `clear`

Efface l'écran du terminal.

```
> effacer
```

---

### `apropos`

Affiche des informations sur le système.

```
> apropos
Epona OS 2.0 — Systeme d'Exploitation UEFI bare-metal
Ecrit en Rust. Terminal Forth plein ecran.
Interprete Forth avec JIT et acces materiel direct.
```

---

### `clavier`

Bascule la disposition du clavier entre **AZERTY** et **QWERTY**.

```
> clavier
Disposition configuree sur : QWERTY.
```

Le terminal affiche la disposition active après chaque bascule.

---

### `reboot`

Redémarre la machine immédiatement.

```
> reboot
Redemarrage...
```

---

### `poweroff`

Éteint la machine immédiatement.

```
> poweroff
Arret...
```

---

## Commandes fichiers (USB)

Toutes les commandes fichiers opèrent sur la clé USB détectée automatiquement au démarrage. Le système de fichiers est au format **FAT32/UEFI**.

---

### `ls` ou `dir`

Liste les fichiers et dossiers du répertoire courant.

```
> ls
5 fichiers:
  [F] PROG.FTH
  [F] BUREAU.FTH
  [J] BUREAU.JIT
  [D] FORTH\
  [F] ACPI.TXT
```

Les fichiers `.JIT` sont affichés avec le marqueur `[J]`.

---

### `cd [dossier]`

Change le répertoire courant.

```
> cd FORTH
\FORTH
```

Revenir à la racine :

```
> cd \
Racine
```

Remonter d'un niveau :

```
> cd ..
\
```

Les chemins peuvent utiliser `\` ou `/` indifféremment.

---

### `cat <fichier>`

Affiche le contenu d'un fichier texte. Limité aux 100 premières lignes.

```
> cat PROG.FTH
: principal
    ." Bonjour EponaForth" cr
;
```

Si le fichier dépasse 100 lignes :

```
... (42 lignes supplémentaires tronquées)
```

Les guillemets autour du nom de fichier sont optionnels :

```
> cat "MON FICHIER.TXT"
```

---

### `mkdir <dossier>`

Crée un dossier sur la clé USB.

```
> mkdir JEUX
Dossier JEUX cree.
```

---

### `touch <fichier>`

Crée un fichier vide sur la clé USB.

```
> touch NOTES.TXT
Fichier NOTES.TXT cree.
```

---

### `rm <fichier>`

Supprime un fichier de la clé USB.

```
> rm NOTES.TXT
Fichier NOTES.TXT supprime.
```

---

### `mv <ancien> <nouveau>`

Renomme un fichier ou un dossier.

```
> mv PROG.FTH BACKUP.FTH
PROG.FTH -> BACKUP.FTH
```

---

## Commandes d'exécution Forth

---

### `exec <fichier>`

Charge, compile et exécute un fichier Forth (`.FTH`) ou JIT (`.JIT`) depuis la clé USB.

```
> exec BUREAU.FTH
Exec BUREAU.FTH (1842 octets)...
```

#### Détection automatique du point d'entrée

Le terminal analyse le fichier pour trouver le **point d'entrée** automatiquement selon les règles suivantes, dans l'ordre :

1. Si le fichier définit un mot nommé `principal` (`: principal ...`), il est utilisé directement.
2. Sinon, la **dernière ligne non vide** du fichier qui est un appel direct (pas une définition, pas un commentaire, pas un nombre) est utilisée comme point d'entrée.
3. Si aucun point d'entrée n'est trouvé, le terminal tente d'utiliser `bureau` puis `main` s'ils existent dans le dictionnaire.

Exemple — si le fichier se termine par :

```forth
: mon-programme ... ;
mon-programme
```

Le terminal extrait `mon-programme`, crée automatiquement `: principal mon-programme ;` et lance l'exécution.

#### Exécution d'un fichier `.JIT`

Si le fichier a l'extension `.JIT`, le terminal :

1. Charge et vérifie le cache JIT (signature HMAC, hash SHA-256).
2. Cherche le fichier `.FTH` correspondant sur la clé USB.
3. Compile le `.FTH` avec le cache JIT actif.
4. Lance l'exécution.

```
> exec BUREAU.JIT
JIT BUREAU.JIT chargé (47 mots)
Exec bureau.fth (1842 octets, JIT actif)...
```

#### Mode plein écran

Lorsqu'un programme est lancé avec `exec`, le terminal passe en **mode plein écran** : l'écran est effacé et le programme Forth prend le contrôle total du rendu.

Pour revenir au terminal depuis un programme Forth :

```forth
fullscreen-off
```

ou depuis la barre des tâches si elle est disponible.

---

### `jit <fichier>`

Compile un fichier `.FTH` avec le moteur JIT puis le lance immédiatement.

```
> jit BUREAU.FTH
JIT BUREAU.FTH (1842 octets)...
JIT: 47 mots, 18432 octets
```

Différence avec `exec` :

- `exec` exécute le fichier en mode interpréteur standard.
- `jit` active le compilateur JIT avant l'exécution, ce qui produit du **code machine x86_64 natif** pour les mots compilables.

---

### `jit compil <fichier>`

Compile un fichier `.FTH` avec le JIT et **sauvegarde le résultat** en fichier `.JIT` signé sur la clé USB. Le programme n'est pas lancé.

```
> jit compil BUREAU.FTH
JIT compil BUREAU.FTH (1842 octets)...
JIT: 47 mots compiles, 18432 octets
BUREAU.JIT sauvegarde (signe machine).
```

Le fichier `.JIT` produit est **lié à la machine courante** via son `device_id`. Il ne peut être chargé que sur le même matériel.

Pour produire un fichier portable (utilisable sur tout Epona OS), utiliser depuis EponaForth :

```forth
' my-word jit-sign
```

---

### `jit info`

Affiche l'état du cache JIT.

```
> jit info
JIT engine: actif
  Code buffer: 18432 octets
  47 mots compiles
```

---

### `jit clear`

Efface le cache JIT et force la recompilation lors du prochain appel.

```
> jit clear
Cache JIT efface.
```

---

## Commandes matériel

---

### `pci`

#### `pci list` ou `pci`

Liste les périphériques PCI détectés (30 maximum affichés).

```
> pci
12 peripheriques PCI:
  00:00.0 Host Bridge [8086]
  00:02.0 VGA Compatible Controller [8086]
  00:14.0 USB Controller [8086]
  00:17.0 SATA Controller [8086]
  00:1F.0 ISA Bridge [8086]
  ...
```

Format : `bus:dev.func nom_classe [vendor_id]`

#### `pci save`

Sauvegarde la liste PCI dans le fichier `PCI.TXT` sur la clé USB.

```
> pci save
PCI.TXT sauvegarde.
```

#### `pci <adresse_hex>`

Lit un registre de configuration PCI à l'adresse indiquée.

```
> pci 0x0200
PCI [0x200] = 0x27A08086
```

L'adresse encode bus, device et fonction :

```
adresse = (bus << 8) | (dev << 3) | func
```

---

### `acpi`

#### `acpi`

Affiche les informations ACPI du système (jusqu'à 80 lignes).

```
> acpi
RSDP @ 0x7FE14014
RSDT @ 0x7FE14040
  FACP @ 0x7FE10000  (len=244)
  APIC @ 0x7FE11000  (len=156)
  HPET @ 0x7FE12000  (len=56)
  ...
```

#### `acpi save`

Sauvegarde les informations ACPI dans le fichier `ACPI.TXT` sur la clé USB.

```
> acpi save
ACPI.TXT sauvegarde sur USB !
```

---

### `mmio <adresse> [valeur]`

Lit ou écrit un registre MMIO 32 bits à l'adresse physique indiquée.

#### Lecture

```
> mmio 0xFED00000
MMIO [0xFED00000] = 0x00000000
```

#### Écriture

```
> mmio 0xFED00000 0xDEADBEEF
MMIO [0xFED00000] <- 0xDEADBEEF
```

> **Attention** : l'accès MMIO est direct et non protégé. Une adresse invalide peut provoquer un crash système.

---

### `i2c probe <base_hex>`

Détecte les périphériques I2C HID sur le contrôleur dont l'adresse de base est indiquée.

```
> i2c probe 0x38010000
I2C [0x38010000] COMP=0x44570140
  dw_i2c_init OK
  dev 0x10 -> OK
  dev 0x2C -> --
  dev 0x40 -> --
  dev 0x2D -> OK
```

---

### `i2c read <base> <device> <registre>`

Lit un registre d'un périphérique I2C.

```
> i2c read 0x38010000 0x10 0x00
I2C base=940638208 dev=16 reg=0 -> 40 00 FF 01
```

Les valeurs retournées sont les 4 premiers octets du registre en hexadécimal.

---

## Commandes système

---

### `tutor` ou `forth`

Affiche un aide-mémoire des mots Forth disponibles dans le terminal.

```
> tutor
--- Aide Forth complete ---
PILE: dup drop swap over rot -rot nip tuck
      2dup 2drop 2swap 2over ?dup pick
MATH: + - * / mod /mod 1+ 1- 2+ 2- 2* 2/
      min max abs negate hasard
COMP: = <> < > <= >= 0= 0<> 0< 0>
BITS: and or xor invert lshift rshift
MEM:  @ ! +! c@ c! w@ w! l@ l! fill cmove
MMIO: mmio@ mmio!  PORT: inb outb inw outw inl outl
PCI:  pci@ pci!
AFF:  . ." text" cr pile space spaces emit u.
BASE: hex decimal
CTRL: if then else begin until exit do loop +loop
VAR:  variable <n>  const: constant <n>
FB:   fb:pixel fb:rect fb:line fb:text fb-size fb-swap
ENTR: touche touche? souris souris? attendre
TIME: get-time ( -- s m h d mo y )  rdtsc ticks
```

---

### `words`

Affiche tous les mots définis dans le dictionnaire Forth courant.

```
> words
+ - * / mod dup drop swap over rot @ ! pixel rect ligne effacer
couleur touche touche? souris attendre hasard . mmio@ mmio! ...
```

---

### `drivers`

Affiche la liste des drivers enregistrés via `sys:register`.

```
> drivers
-- driver_mgr --
  mon-driver
  audio-hda
-- sys_kernel --
  mon-driver
  audio-hda
```

---

### `devices [save]`

Affiche la liste des périphériques détectés et des drivers enregistrés.

```
> devices
Epona OS - Peripheriques
Drivers:
  mon-driver
  audio-hda
```

#### `devices save`

Sauvegarde les informations dans `DEVICES.TXT` sur la clé USB.

```
> devices save
DEVICES.TXT sauvegarde.
```

---

### `scheduler`

Affiche l'état des tâches du planificateur.

```
> scheduler
Taches: 3 total
  main [prio=0] RUN
  audio [prio=1] SLP
  bureau [prio=2] RDY
Forth tasks: 1
Forth running: true
```

États possibles :

| État | Signification |
|------|--------------|
| `RUN` | En cours d'exécution |
| `RDY` | Prête à être exécutée |
| `SLP` | En attente (sleep) |
| `DIE` | Terminée |

---

### `log`

Affiche le journal système (50 dernières entrées).

```
> log
Driver 'mon-driver' enregistre
ROM PONG.CH8 chargee OK
JIT: 47 mots compiles, 18432 octets
```

---

### `secure on|off`

Commande réservée pour le mode sécurisé. Non opérationnel dans Epona OS 2.0.

```
> secure on
Mode securite: non supporte dans OS 2.0
```

---

## Forth direct dans le terminal

Toute ligne qui n'est pas une commande reconnue est **transmise directement à l'interpréteur EponaForth**.

Exemples :

```
> 3 4 + .
7
```

```
> : double dup + ;
```

```
> 21 double .
42
```

```
> get-time
> .s
<6> 2024 5 15 10 30 0
```

```
> hex
> FF .
0xFF
> decimal
```

```
> variable compteur
> 0 compteur !
> 42 compteur +!
> compteur @ .
42
```

La sortie de l'interpréteur est affichée immédiatement dans le terminal.

En cas d'erreur :

```
> mot-inexistant
Erreur: ligne 1: Mot inconnu en mode immediat : mot-inexistant
```

---

## Résolution des chemins

Le terminal maintient un **répertoire courant** qui est utilisé par toutes les commandes fichiers.

Exemples de résolution :

| Répertoire courant | Nom saisi | Chemin résolu |
|-------------------|-----------|---------------|
| *(racine)* | `PROG.FTH` | `PROG.FTH` |
| `FORTH\` | `PROG.FTH` | `FORTH\PROG.FTH` |
| *(racine)* | `\FORTH\PROG.FTH` | `\FORTH\PROG.FTH` |
| `FORTH\` | `..\PROG.FTH` | `PROG.FTH` |

Les séparateurs `/` et `\` sont interchangeables.

---

## Comportement des fichiers `.JIT`

Lorsque `ls` liste les fichiers, les fichiers `.JIT` sont affichés avec le marqueur `[J]` à la place de `[F]`.

Le format de fichier `.JIT` est décrit dans la section [Format binaire signé EPJT](./GUIDE.md#format-binaire-signé-epjt).

La commande `exec` peut charger directement un `.JIT` :

```
> exec BUREAU.JIT
```

Le terminal cherche automatiquement le fichier `BUREAU.FTH` correspondant sur la même clé USB.

---

## Historique des commandes

Le terminal conserve un **historique** des commandes saisies. La navigation dans l'historique est disponible via les touches **Haut** et **Bas** lorsque le terminal est actif dans le bureau graphique.

Particularités :

- Les commandes identiques consécutives ne sont pas dupliquées dans l'historique.
- La longueur maximale d'une commande est de **128 caractères**.
- L'historique est conservé pendant toute la session, jusqu'au redémarrage.

---

## Limites et capacités

| Paramètre | Valeur |
|-----------|--------|
| Longueur max d'une commande | 128 caractères |
| Lignes max affichées dans le terminal | 500 |
| Lignes affichées par `cat` | 100 max |
| Périphériques PCI affichés par `pci list` | 30 max |
| Lignes affichées par `acpi` | 80 max |
| Lignes affichées par `log` | 50 max |
| Taille max d'un nom de fichier | 255 caractères |

Quand le terminal atteint 500 lignes, les 50 lignes les plus anciennes sont supprimées automatiquement.

---

## Flux d'exécution d'un programme Forth

```
exec BUREAU.FTH
       │
       ▼
  Lecture USB
       │
       ▼
  Détection point d'entrée
  (principal / bureau / main / dernière ligne)
       │
       ▼
  Compilation Forth
  (forth_vm.compile)
       │
       ▼
  Création : principal <mot> ;
  (si nécessaire)
       │
       ▼
  forth_running = true
  forth_fullscreen = Some(nom)
       │
       ▼
  Écran noir (transition)
       │
       ▼
  Exécution préemptive
  (run_slice par le scheduler)
       │
       ▼
  Programme Forth contrôle l'écran
```

---

## Exemples complets

### Créer et exécuter un programme

```
> touch MON_PROG.FTH
Fichier MON_PROG.FTH cree.

> ( Utiliser l'éditeur IDE pour éditer le fichier )

> exec MON_PROG.FTH
Exec MON_PROG.FTH (234 octets)...
```

### Compiler en JIT et sauvegarder

```
> jit compil BUREAU.FTH
JIT compil BUREAU.FTH (1842 octets)...
JIT: 47 mots compiles, 18432 octets
BUREAU.JIT sauvegarde (signe machine).

> ls
  [F] BUREAU.FTH
  [J] BUREAU.JIT
```

### Charger le cache JIT puis exécuter

```
> exec BUREAU.JIT
JIT BUREAU.JIT chargé (47 mots)
Exec bureau.fth (1842 octets, JIT actif)...
```

### Diagnostiquer le matériel

```
> pci
12 peripheriques PCI:
  00:02.0 VGA Compatible Controller [8086]

> mmio 0xFED00000
MMIO [0xFED00000] = 0x00000000

> acpi save
ACPI.TXT sauvegarde sur USB !

> pci save
PCI.TXT sauvegarde.
```

### Forth interactif

```
> hex
> 0xFF 0xAA and .
0xAA
> decimal
> 10 0 do i . loop
0 1 2 3 4 5 6 7 8 9
> : fib dup 2 < if exit then dup 1- fib swap 2- fib + ;
> 10 fib .
55
```