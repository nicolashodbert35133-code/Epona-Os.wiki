# 🐎 EPONA FORTH — Référence exhaustive des Primitives

Ce document décrit l'intégralité des primitives natives Epona Forth enregistrées dans le noyau bare-metal Rust (`interpreter.rs`). Chaque primitive est identifiée par son index numérique unique, son identifiant Forth, sa signature de pile `( avant -- après )` et sa fonction.

---

## 📑 Sommaire
1. [Groupe 0 : Arithmétique, Pile, I/O & Canvas (0..99)](#1-groupe-0--arithmétique-pile-io--canvas-099)
2. [Groupe 1 : Compilateur & Exécution (100..104, 119)](#2-groupe-1--compilateur--exécution-100104-119)
3. [Groupe 2 : Accès Mémoire & Pile de retour (105..118)](#3-groupe-2--accès-mémoire--pile-de-retour-105118)
4. [Groupe 3 : Système, ACPI, APIC, Variables & Utilitaires (120..159)](#4-groupe-3--système-acpi-apic-variables--utilitaires-120159)
5. [Groupe 4 : Multitâche préemptif v1 & Débogage (160..165)](#5-groupe-4--multitâche-préemptif-v1--débogage-160165)
6. [Groupe 5 : Widgets GUI, Dialogue & Presse-papiers (166..170, 1110..1152)](#6-groupe-5--widgets-gui-dialogue--presse-papiers-166170-11101152)
7. [Groupe 6 : Stockage (AHCI, NVMe, USB MSD, FAT32) & USB xHCI (171..199, 208..209, 250..265, 271..273)](#7-groupe-6--stockage-ahci-nvme-usb-msd-fat32--usb-xhci)
8. [Groupe 7 : Réseau (Ethernet, TCP/IP, UDP, DNS, HTTP) (200..226, 269..270, 284)](#8-groupe-7--réseau-ethernet-tcpip-udp-dns-http)
9. [Groupe 8 : Graphismes GPU & Multi-écran (230..249, 280..283)](#9-groupe-8--graphismes-gpu--multi-écran-230249-280283)
10. [Groupe 9 : Sécurité, Sandbox, JIT & Mémoire u8 (266..268, 339..364)](#10-groupe-9--sécurité-sandbox-jit--mémoire-u8)
11. [Groupe 10 : I2C, Touchscreen, Clavier & Souris HID (274..279, 365..376, 878)](#11-groupe-10--i2c-touchscreen-clavier--souris-hid)
12. [Groupe 11 : Mots ANS étendus, Chaînes & Vocabulaires (290..338)](#12-groupe-11--mots-ans-étendus-chaînes--vocabulaires-290338)
13. [Groupe 12 : Allocation de pages & Ordonnanceur v2 (377..387, 410..418)](#13-groupe-12--allocation-de-pages--ordonnanceur-v2-377387-410418)
14. [Groupe 13 : Système de fichiers VFS v2 (POSIX) (420..434)](#14-groupe-13--système-de-fichiers-vfs-v2-posix-420434)
15. [Groupe 14 : Gestionnaire de fenêtres (Window Manager) (500..520)](#15-groupe-14--gestionnaire-de-fenêtres-window-manager-500520)
16. [Groupe 15 : Graphismes 2D avancés, Sprites & Images (530..554)](#16-groupe-15--graphismes-2d-avancés-sprites--images-530554)
17. [Groupe 16 : Initialisation du système & Fichiers de haut niveau (555..575, 862..864)](#17-groupe-16--initialisation-du-système--fichiers-de-haut-niveau-555575-862864)
18. [Groupe 17 : Horloge haute résolution (RTC/TSC) & Timers (600..604)](#18-groupe-17--horloge-haute-résolution-rtctsc--timers-600604)
19. [Groupe 18 : Mémoire virtuelle & Pagination VMM (700..717, 770..775)](#19-groupe-18--mémoire-virtuelle--pagination-vmm-700717-770775)
20. [Groupe 19 : Pilotes Phase 2 (MMIO, Port I/O, PCI, IRQ, GOP, CMOS) (720..854)](#20-groupe-19--pilotes-phase-2-mmio-port-io-pci-irq-gop-cmos-720854)
21. [Groupe 20 : Unicode UTF-8 & Polices PSF (865..877)](#21-groupe-20--unicode-utf-8--polices-psf-865877)
22. [Groupe 21 : Flottants IEEE 754 (SSE2) & Algèbre (900..979)](#22-groupe-21--flottants-ieee-754-sse2--algèbre-900979)
23. [Groupe 22 : Audio HDA & Streaming PCM (189..195, 1000..1022)](#23-groupe-22--audio-hda--streaming-pcm-189195-10001022)
24. [Groupe 23 : IPC (Sémaphores & Atomiques) (1800..1823)](#24-groupe-23--ipc-sémaphores--atomiques-18001823)
25. [Exemples d'utilisation](#25-exemples-dutilisation)

---

## 1. Groupe 0 : Arithmétique, Pile, I/O & Canvas (0..99)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **0** | `+` | `( n1 n2 -- n3 )` | Addition entière 64 bits (`n1 + n2`). |
| **1** | `-` | `( n1 n2 -- n3 )` | Soustraction entière 64 bits (`n1 - n2`). |
| **2** | `*` | `( n1 n2 -- n3 )` | Multiplication entière 64 bits (`n1 * n2`). |
| **3** | `/` | `( n1 n2 -- n3 )` | Division entière 64 bits (`n1 / n2`). Retourne 0 si `n2 = 0`. |
| **4** | `mod` | `( n1 n2 -- n3 )` | Reste de la division (`n1 % n2`). |
| **5** | `dup` | `( n -- n n )` | Duplique le sommet de la pile. |
| **6** | `drop` | `( n -- )` | Supprime le sommet de la pile. |
| **7** | `swap` | `( n1 n2 -- n2 n1 )` | Échange les deux éléments au sommet. |
| **8** | `over` | `( n1 n2 -- n1 n2 n1 )` | Copie le deuxième élément au sommet. |
| **9** | `rot` | `( n1 n2 n3 -- n2 n3 n1 )` | Effectue une rotation des trois éléments au sommet. |
| **10** | `@` | `( addr -- val )` | Lit une cellule 64 bits à l'adresse mémoire (soumis à la sandbox). |
| **11** | `!` | `( val addr -- )` | Écrit une cellule 64 bits à l'adresse mémoire (soumis à la sandbox). |
| **12** | `pixel` | `( x y color -- )` | Dessine un pixel sur le canvas Forth. |
| **13** | `rect` | `( x y w h color -- )` | Dessine un rectangle plein sur le canvas Forth. |
| **14** | `ligne` | `( x1 y1 x2 y2 color -- )` | Dessine un segment de droite (algorithme de Bresenham). |
| **15** | `effacer` | `( color -- )` | Efface le canvas Forth avec la couleur spécifiée. |
| **16** | `couleur` | `( r g b -- u32 )` | Combine des composantes R, G, B en entier 24 bits 0xRRGGBB. |
| **17** | `touche` | `( -- char )` | Attend une touche au clavier (bloquant avec préemption). |
| **18** | `touche?` | `( -- char\|0 )` | Vérifie si une touche est disponible dans la file (non bloquant). |
| **19** | `souris` | `( -- x y btn )` | Pousse les coordonnées et l'état des boutons de la souris. |
| **20** | `attendre` / `ms` | `( ms -- )` | Pause l'exécution pendant un nombre de millisecondes. |
| **21** | `hasard` | `( max -- n )` | Génère un nombre entier pseudo-aléatoire dans `[0, max)`. |
| **22** | `.` | `( n -- )` | Affiche un entier selon la base courante (`base`). |
| **23** | `mmio@` | `( addr -- u32 )` | Lecture MMIO 32 bits brute. |
| **24** | `mmio!` | `( val addr -- )` | Écriture MMIO 32 bits brute. |
| **25** | `i2c.probe` | `( base -- )` | Probe un contrôleur I2C DesignWare sur les adresses HID connues. |
| **26** | `sys:drivers` | `( -- )` | Affiche l'état des pilotes Rust enregistrés. |
| **27** | `sys:probe` | `( -- )` | Exécute les mots d'initialisation `<driver>-init` pour chaque pilote. |
| **28** | `fb:pixel` | `( x y color -- )` | Alias de dessin d'un pixel sur le canvas. |
| **29** | `fb:rect` | `( x y w h color -- )` | Alias de dessin d'un rectangle sur le canvas. |
| **30** | `fb:line` | `( x1 y1 x2 y2 color -- )` | Alias de dessin de ligne sur le canvas. |
| **31** | `fb:text` | `( x y ch color -- )` | Dessine un caractère ASCII individuel sur le canvas. |
| **32** | `souris?` | `( -- flag )` | Vérifie si un pointeur matériel est détecté. |
| **33** | `dw-i2c-init` | `( base -- ok? )` | Initialise un contrôleur I2C DesignWare. |
| **34** | `dw-i2c-probe` | `( base addr -- ok? )` | Teste la présence d'un périphérique I2C à l'adresse spécifiée. |
| **35** | `cr` | `( -- )` | Affiche un retour à la ligne. |
| **36** | `pile` | `( -- )` | Affiche le contenu complet de la pile de données. |
| **37** | `=` | `( n1 n2 -- flag )` | Teste l'égalité (`n1 == n2` → `-1`, sinon `0`). |
| **38** | `-rot` | `( n1 n2 n3 -- n3 n1 n2 )` | Rotation inverse des trois éléments au sommet. |
| **39** | `nip` | `( n1 n2 -- n2 )` | Supprime le deuxième élément sous le sommet. |
| **40** | `tuck` | `( n1 n2 -- n2 n1 n2 )` | Copie le sommet sous le deuxième élément. |
| **41** | `2dup` | `( d -- d d )` | Duplique les deux éléments au sommet. |
| **42** | `2drop` | `( d -- )` | Supprime les deux éléments au sommet. |
| **43** | `2swap` | `( d1 d2 -- d2 d1 )` | Échange les deux paires d'éléments au sommet. |
| **44** | `2over` | `( d1 d2 -- d1 d2 d1 )` | Copie la deuxième paire au sommet. |
| **45** | `?dup` | `( n -- 0 \| n n )` | Duplique le sommet s'il est différent de zéro. |
| **46** | `pick` | `( n -- val )` | Copie le n-ième élément de la pile au sommet. |
| **47** | `1+` | `( n -- n+1 )` | Incrémente de 1. |
| **48** | `1-` | `( n -- n-1 )` | Décrémente de 1. |
| **49** | `2+` | `( n -- n+2 )` | Incrémente de 2. |
| **50** | `2-` | `( n -- n-2 )` | Décrémente de 2. |
| **51** | `2*` | `( n -- n*2 )` | Multiplie par 2. |
| **52** | `2/` | `( n -- n/2 )` | Divise par 2. |
| **53** | `abs` | `( n -- \|n\| )` | Valeur absolue d'un entier signé. |
| **54** | `negate` | `( n -- -n )` | Oposé d'un entier (`0 - n`). |
| **55** | `min` | `( n1 n2 -- min )` | Retourne le plus petit des deux entiers. |
| **56** | `max` | `( n1 n2 -- max )` | Retourne le plus grand des deux entiers. |
| **57** | `/mod` | `( n1 n2 -- rem quot )` | Division entière : retourne le reste et le quotient. |
| **58** | `<>` | `( n1 n2 -- flag )` | Différence (`n1 != n2`). |
| **59** | `<` | `( n1 n2 -- flag )` | Strictement inférieur (`n1 < n2`). |
| **60** | `>` | `( n1 n2 -- flag )` | Strictement supérieur (`n1 > n2`). |
| **61** | `<=` | `( n1 n2 -- flag )` | Inférieur ou égal (`n1 <= n2`). |
| **62** | `>=` | `( n1 n2 -- flag )` | Supérieur ou égal (`n1 >= n2`). |
| **63** | `0=` | `( n -- flag )` | Vrai si nul (`n == 0`). |
| **64** | `0<>` | `( n -- flag )` | Vrai si non nul (`n != 0`). |
| **65** | `0<` | `( n -- flag )` | Vrai si strictement négatif (`n < 0`). |
| **66** | `0>` | `( n -- flag )` | Vrai si strictement positif (`n > 0`). |
| **67** | `and` | `( n1 n2 -- n3 )` | ET logique/binaire bit à bit. |
| **68** | `or` | `( n1 n2 -- n3 )` | OU logique/binaire bit à bit. |
| **69** | `xor` | `( n1 n2 -- n3 )` | OU exclusif binaire bit à bit. |
| **70** | `invert` | `( n1 -- n2 )` | Complément à un bit à bit. |
| **71** | `lshift` | `( val n -- res )` | Décalage logique de bits vers la gauche. |
| **72** | `rshift` | `( val n -- res )` | Décalage logique de bits vers la droite. |
| **73** | `c@` | `( addr -- u8 )` | Lecture MMIO 8 bits. |
| **74** | `c!` | `( u8 addr -- )` | Écriture MMIO 8 bits. |
| **75** | `w@` | `( addr -- u16 )` | Lecture MMIO 16 bits. |
| **76** | `w!` | `( u16 addr -- )` | Écriture MMIO 16 bits. |
| **77** | `l@` | `( addr -- u32 )` | Lecture MMIO 32 bits. |
| **78** | `l!` | `( u32 addr -- )` | Écriture MMIO 32 bits. |
| **79** | `fill` | `( addr n byte -- )` | Remplit `n` octets en mémoire MMIO avec `byte`. |
| **80** | `cmove` | `( src dest n -- )` | Copie `n` octets en mémoire MMIO (gère le recouvrement). |
| **81** | `space` | `( -- )` | Affiche un caractère espace. |
| **82** | `spaces` | `( n -- )` | Affiche `n` espaces. |
| **83** | `emit` | `( char -- )` | Affiche le caractère ASCII dont le code est `char`. |
| **84** | `u.` | `( u -- )` | Affiche un entier non signé selon la base active. |
| **85** | `hex` | `( -- )` | Bascule l'affichage et l'analyse numérique en base 16. |
| **86** | `decimal` | `( -- )` | Bascule l'affichage et l'analyse numérique en base 10. |
| **87** | `inb` | `( port -- u8 )` | Lecture sur port d'entrée/sortie 8 bits. |
| **88** | `outb` | `( u8 port -- )` | Écriture sur port d'entrée/sortie 8 bits. |
| **89** | `inw` | `( port -- u16 )` | Lecture sur port d'entrée/sortie 16 bits. |
| **90** | `outw` | `( u16 port -- )` | Écriture sur port d'entrée/sortie 16 bits. |
| **91** | `inl` | `( port -- u32 )` | Lecture sur port d'entrée/sortie 32 bits. |
| **92** | `outl` | `( u32 port -- )` | Écriture sur port d'entrée/sortie 32 bits. |
| **93** | `pci@` | `( bus dev fn off -- val )` | Lecture d'un registre de configuration PCI 32 bits (via les ports CF8/CFC). |
| **94** | `pci!` | `( val bus dev fn off -- )` | Écriture dans un registre de configuration PCI 32 bits. |
| **95** | `alloc` | `( size -- addr )` | Alloue un bloc sur le tas `memory[]` de la VM et retourne son index. |
| **96** | `reboot` | `( -- )` | Redémarre la machine via l'API système. |
| **97** | `poweroff` | `( -- )` | Éteint la machine via l'API système. |
| **98** | `cpuid` | `( eax -- edx ecx ebx eax )` | Exécute l'instruction x86_64 `CPUID` et retourne les registres. |
| **99** | `ticks` | `( -- ms )` | Lit le compteur d'horloge du bureau en millisecondes. |

---

## 2. Groupe 1 : Compilateur & Exécution (100..104, 119)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **100** | `state` | `( -- state )` | Retourne l'état du compilateur (`0` = interpréteur, `1` = compilation). |
| **101** | `]` | `( -- )` | Active le mode compilation (`state = 1`). |
| **102** | `execute` | `( xt -- )` | Exécute le mot dont l'index dictionnaire est `xt`. |
| **103** | `find` | `( addr len -- xt\|-1 )` | Cherche un mot dans le dictionnaire et renvoie son index ou `-1`. |
| **104** | `literal` | `( val -- )` *(immédiat)* | Compile un littéral entier dans la définition courante. |
| **119** | `type` | `( addr len -- )` | Affiche une chaîne ASCII stockée dans `memory[]`. |

---

## 3. Groupe 2 : Accès Mémoire & Pile de retour (105..118)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **105** | `alloc-phys` | `( pages -- addr )` | Alloue `pages` de 4 Ko en mémoire physique (boot allocator). |
| **106** | `free-phys` | `( addr pages -- ok? )` | Libère une plage de mémoire physique allouée. |
| **107** | `stall` | `( us -- )` | Attente microseconde active via le pilote système. |
| **108** | `stall-us` | `( us -- )` | Attente microseconde via boucle RDTSC. |
| **109** | `irq-handler`| `( xt vector -- )` | Enregistre un mot comme handler d'interruption PIC. |
| **110** | `phys@` | `( addr -- val )` | Lecture volatile brute 64 bits en mémoire physique. |
| **111** | `phys!` | `( val addr -- )` | Écriture volatile brute 64 bits en mémoire physique. |
| **112** | `init-idt` | `( -- )` | Initialise la table des descripteurs d'interruption (IDT) x86_64. |
| **113** | `+!` | `( n addr -- )` | Additionne `n` à la cellule située à l'adresse mémoire (soumis à la sandbox). |
| **114** | `i` | `( -- index )` | Lit l'index courant de la boucle depuis `loop_rstack`. |
| **115** | `j` | `( -- index )` | Lit l'index de la boucle externe depuis `loop_rstack`. |
| **116** | `>r` | `( n -- )` (R: `-- n`)| Pousse une valeur de la pile de données vers `rstack`. |
| **117** | `r>` | `( -- n )` (R: `n --`)| Dépile la valeur de `rstack` vers la pile de données. |
| **118** | `r@` | `( -- n )` | Copie le sommet de `rstack` sur la pile de données. |

---

## 4. Groupe 3 : Système, ACPI, APIC, Variables & Utilitaires (120..159)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **120** | `mem-map` | `( -- total free )` | Retourne la mémoire totale et libre (dummy 0/0 dans cette implémentation). |
| **121** | `fb-size` | `( -- w h )` | Dimensions du framebuffer en pixels. |
| **122** | `fb-swap` | `( -- )` | Copie le canvas Forth vers le framebuffer vidéo principal (gestion BGR/RGB). |
| **123** | `rdtsc` | `( -- tsc )` | Lit le compteur de cycles CPU x86_64 sur 64 bits. |
| **124** | `get-time` | `( -- s m h d m y )` | Lit l'heure et la date civiles depuis l'horloge UEFI RT. |
| **125** | `set-time` | `( y m d h m s -- )`| Définit l'heure et la date dans l'horloge UEFI RT. |
| **126** | `pci-scan` | `( -- count )` | Scan les bus PCI et renvoie le nombre de périphériques trouvés. |
| **127** | `pci-dev` | `( idx -- b d f v id c s )` | Extrait bus, device, function, vendor, device_id, classe, sous-classe. |
| **128** | `pci-name` | `( cls sub -- addr len )` | Pointeur et longueur du nom d'une classe PCI dans la table interne. |
| **129** | `msr@` | `( ecx -- edx eax )` | Lecture d'un Model-Specific Register (MSR) x86_64. |
| **130** | `msr!` | `( eax edx ecx -- )` | Écriture d'un MSR x86_64. |
| **131** | `i2c-read` | `( base dev reg -- val\|-1 )` | Lecture d'un registre d'un périphérique sur contrôleur I2C DesignWare. |
| **132** | `usb-scan` | `( -- 0 )` | Stub de détection USB au boot (renvoie 0). |
| **133** | `smbios-entry`| `( -- addr )` | Pointeur de la table SMBIOS en mémoire. |
| **134** | `smbios-info`| `( addr -- l tb_a c maj min )`| Informations sur la version et les tables SMBIOS. |
| **135** | `acpi-rsdp` | `( -- addr )` | Adresse du Root System Description Pointer (RSDP) ACPI. |
| **136** | `acpi-find` | `( sig -- addr )` | Trouve l'adresse d'une table ACPI par signature 4 octets. |
| **137** | `acpi-hdr` | `( addr -- sig len )` | Lit la signature et la longueur de l'en-tête d'une table ACPI. |
| **138** | `acpi-tables`| `( -- n [addr]*n )`| Empile toutes les adresses des tables ACPI détectées. |
| **139** | `pci-bar` | `( b d f barn -- a s f [t p] )`| Inspecte un BAR PCI (renvoie adresse, taille, et drapeaux mémoire/IO). |
| **140** | `cfg-tables` | `( -- n [lo hi addr]*n )`| Affiche les tables de configuration UEFI (GUID + adresses). |
| **141** | `apic-base` | `( -- addr )` | Lit l'adresse physique de base du Local APIC via le MSR `0x1B`. |
| **142** | `ioapic-read`| `( base reg -- val )` | Lecture d'un registre du contrôleur d'interruptions I/O APIC. |
| **143** | `ioapic-write`| `( base reg val -- )` | Écriture d'un registre I/O APIC. |
| **144** | `get-var` | `( name_a name_l -- l\|-1 )` | Lit une variable d'environnement globale UEFI dans `memory[]`. |
| **145** | `set-var` | `( name_a name_l d_a d_l -- )`| Écrit une variable globale UEFI depuis `memory[]`. |
| **146** | `newedit` | `( -- )` | Ouvre une nouvelle fenêtre de l'éditeur de texte système. |
| **147** | `sys:unregister`| `( -- )` | Supprime l'enregistrement d'un pilote système. |
| **148** | `heap-used` | `( -- bytes )` | Retourne la quantité de mémoire consommée sur le tas (bump alloc). |
| **149** | `depth` | `( -- n )` | Retourne le nombre d'éléments sur la pile de données. |
| **150** | `.s` | `( -- )` | Affiche le contenu complet de la pile sans la modifier. |
| **151** | `forget` | `( idx -- )` | Oublie les mots du dictionnaire à partir d'un index (0 = reset complet). |
| **152** | `cell+` | `( addr -- addr+8 )` | Ajoute 8 (taille d'une cellule 64 bits) à une adresse. |
| **153** | `cells` | `( n -- n*8 )` | Multiplie un nombre de cellules par 8 pour obtenir la taille en octets. |
| **154** | `aligned` | `( addr -- a_addr )` | Aligne une adresse sur un multiple de 8 octets. |
| **155** | `char+` | `( addr -- addr+1 )` | Ajoute 1 octet à une adresse. |
| **156** | `chars` | `( n -- n )` | Conversion caractères -> octets (identité sur x86_64). |
| **157** | `beep` | `( freq ms -- )` | Émet un son de synthèse basique via le PC Speaker / PIT x86. |
| **158** | `move` | `( src dest u -- )` | Copie `u` octets en mémoire physique. |
| **159** | `erase` | `( addr u -- )` | Efface `u` octets en mémoire à 0. |

---

## 5. Groupe 4 : Multitâche préemptif v1 & Débogage (160..165)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **160** | `task` | `( idx -- tid )` | Crée un slot de tâche Forth à partir d'un mot et l'enregistre dans l'ordonnanceur. |
| **161** | `stop` | `( -- )` | Demande l'arrêt immédiat de la tâche Forth courante. |
| **162** | `tasks` | `( -- )` | Affiche la liste des tâches Forth et leur état (Ready/Dead/New). |
| **163** | `step` | `( -- )` | Bascule en mode d'exécution pas à pas (step-by-step debugger). |
| **164** | `trace` | `( -- )` | Bascule le mode de traçage de l'exécution (affiche les instructions exécutées). |
| **165** | `.ops` | `( -- )` | Affiche les opérations en cours de compilation (`compiling_ops`). |

---

## 6. Groupe 5 : Widgets GUI, Dialogue & Presse-papiers (166..170, 1110..1152)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **166** | `widgets-draw` | `( wx wy ww wh -- )` | Gère les clics souris et dessine tous les widgets enregistrés dans la fenêtre. |
| **167** | `textfield:` | `( x y w h -- )` | Crée un widget de champ de texte à la position (x, y). |
| **168** | `list:` | `( x y w h -- )` | Crée un widget de liste sélectionnable. |
| **169** | `list-add` | `( addr len -- )` | Ajoute un élément à la dernière liste créée. |
| **170** | `widgets-clear`| `( -- )` | Supprime tous les widgets du conteneur de la VM. |
| **1110**| `dlg:msg` | `( ta tl ma ml -- wid )`| Ouvre une boîte de dialogue d'information ("OK") et attend l'utilisateur. |
| **1111**| `dlg:yesno` | `( ta tl ma ml -- choice )`| Ouvre une boîte de dialogue de confirmation ("Oui"=`1`, "Non"=`0`). |
| **1112**| `dlg:file-open`| `( pa pl -- addr len )` | Ouvre un sélecteur de fichiers interactif sur le disque VFS. |
| **1130**| `scrollbar:` | `( x y w h orient -- wid )`| Crée une barre de défilement (0=horiz, 1=vert) et renvoie son ID. |
| **1131**| `scrollbar:pos`| `( wid -- pos max )` | Lit la position de la barre de défilement et sa valeur maximale. |
| **1132**| `checkbox:` | `( x y w h l_a l_l st -- wid )`| Crée une case à cocher avec un libellé et un état initial (`st`). |
| **1133**| `checkbox?` | `( wid -- state )` | Lit l'état d'une case à cocher (`-1` = cochée, `0` = vide). |
| **1135**| `label:` | `( x y color a l -- )` | Crée une étiquette statique avec une couleur ASCII `0xRRGGBB`. |
| **1150**| `clipboard:set`| `( addr len -- )` | Écrit des octets dans le presse-papiers du Window Manager. |
| **1151**| `clipboard:get`| `( -- addr len )` | Récupère le contenu du presse-papiers en mémoire. |
| **1152**| `clipboard:has`| `( -- flag )` | Vérifie si le presse-papiers contient des données. |

---

## 7. Groupe 6 : Stockage (AHCI, NVMe, USB MSD, FAT32) & USB xHCI

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **171** | `nvme:init` | `( -- ok? )` | Initialise le pilote NVMe. |
| **172** | `nvme:read` | `( idx lba cnt buf -- bytes )`| Lit des secteurs sur le disque NVMe spécifié. |
| **173** | `nvme:write` | `( idx lba cnt buf -- bytes )`| Écrit des secteurs sur le disque NVMe. |
| **174** | `nvme:lba-size`| `( -- size )` | Taille logique d'un bloc NVMe (généralement 512 ou 4096 octets). |
| **175** | `nvme:total-lbas`| `( -- total )` | Nombre total de secteurs sur le disque NVMe. |
| **176** | `nvme:capacity`| `( -- lo hi )` | Capacité du disque NVMe sur un entier 128 bits représenté en deux 64 bits. |
| **177** | `nvme:info` | `( -- )` | Affiche le modèle, le numéro de série et le statut des disques NVMe. |
| **178** | `ahci:init` | `( -- ok? )` | Initialise le contrôleur SATA AHCI. |
| **179** | `ahci:drives` | `( -- n )` | Nombre de lecteurs SATA détectés. |
| **180** | `xhci-init` | `( -- ok? )` | Initialisation basique du contrôleur USB xHCI. |
| **181** | `xhci-souris` | `( -- dx dy btn )` | Lit le rapport d'état de la souris USB (déplacement et boutons). |
| **182** | `xhci-souris?`| `( -- flag )` | Vérifie si une souris USB est connectée au contrôleur xHCI. |
| **183** | `usb:init` | `( -- ok? )` | Initialisation complète de la pile USB xHCI. |
| **184** | `usb:devices` | `( -- n [info]*n )` | Empile la liste complète des périphériques USB détectés. |
| **185** | `usb:control` | `( s t r v i a l -- act\|0 )`| Envoie une transaction USB Control Setup sur le slot spécifié. |
| **186** | `usb:read` | `( slot addr len -- act\|0 )`| Lit sur l'endpoint d'interruption USB d'un slot. |
| **187** | `usb:write` | `( slot addr len -- act\|0 )`| Écrit via transfert de contrôle sortant USB. |
| **188** | `fb:blit` | `( sx sy w h dx dy -- )` | Copie un bloc de pixels depuis le canvas vers une position à l'écran. |
| **196** | `ahci:read` | `( idx lba cnt buf -- ok? )` | Lit `cnt` secteurs SATA à l'adresse de destination. |
| **197** | `ahci:write` | `( idx lba cnt buf -- ok? )` | Écrit `cnt` secteurs SATA depuis le tampon. |
| **198** | `ahci:info` | `( -- )` | Affiche la liste et les informations sur les disques SATA AHCI. |
| **199** | `throw` | `( err -- )` | Lève une exception (rattrapée par un bloc `try`/`catch`). |
| **208** | `usb:bulk-read`| `( slot ep addr len -- act )` | Transfert de masse entrant USB (USB Bulk IN). |
| **209** | `usb:bulk-write`| `( slot ep addr len -- act )`| Transfert de masse sortant USB (USB Bulk OUT). |
| **250** | `usb:msd-probe`| `( -- n )` | Probe tous les disques de stockage USB Mass Storage (MSD). |
| **251** | `usb:msd-info` | `( idx -- info )` | Lit les caractéristiques d'un disque USB MSD (LBA, capacité). |
| **252** | `usb:msd-read` | `( slot lba cnt buf -- ok? )`| Lit des secteurs depuis un disque de stockage USB MSD. |
| **253** | `usb:msd-write`| `( slot lba cnt buf -- ok? )`| Écrit des secteurs sur un disque de stockage USB MSD. |
| **254** | `fat:info` | `( -- infos... )` | Pousse les paramètres du volume FAT32 : `bps`, `spc`, `fat_lba`, etc. |
| **255** | `fat:root-clus`| `( -- cluster )` | Retourne le numéro du cluster du répertoire racine FAT32. |
| **256** | `fat:cluster-lba`| `( clus -- lba )`| Convertit un index de cluster FAT32 en adresse logique LBA. |
| **257** | `fat:read-entry`| `( clus -- val\|0 )` | Lit l'entrée suivante dans la table FAT pour un cluster. |
| **258** | `fat:write-entry`| `( clus val -- ok? )` | Modifie la chaîne FAT32. |
| **259** | `fat:read-cluster`| `( clus buf -- ok? )`| Lit le contenu d'un cluster FAT32 en mémoire. |
| **260** | `fat:write-cluster`| `( clus buf -- ok? )`| Écrit un cluster FAT32 sur le disque. |
| **261** | `fat:alloc-cluster`| `( -- clus\|0 )` | Alloue un cluster libre dans la FAT. |
| **262** | `fat:alloc-chain`| `( count -- clus\|0 )`| Alloue une chaîne contiguë de clusters dans la FAT. |
| **263** | `fat:free-chain`| `( clus -- )` | Libère une chaîne de clusters dans la FAT. |
| **264** | `fat:dir-entries`| `( clus buf -- n [infos]*n )`| Lit toutes les entrées de répertoire d'un cluster et renvoie leurs métadonnées. |
| **265** | `fat:eoc?` | `( val -- flag )` | Vérifie si la valeur correspond à une fin de cluster (`0x0FFFFFF8`). |
| **271** | `usb:config-ep`| `( slot ep attr mps int -- ok? )`| Configure un endpoint USB supplémentaire. |
| **272** | `usb:stop-ep` | `( slot ep -- ok? )` | Arrête un endpoint USB. |
| **273** | `usb:reset-ep` | `( slot ep -- ok? )` | Réinitialise un endpoint USB après une erreur de stall. |

---

## 8. Groupe 7 : Réseau (Ethernet, TCP/IP, UDP, DNS, HTTP)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **200** | `net:init` | `( -- ok? )` | Initialise la carte réseau (e1000/Realtek) si le réseau est autorisé (`net-allow`). |
| **201** | `net:send` | `( addr len -- ok? )` | Envoie une trame Ethernet brute sur le réseau. |
| **202** | `net:recv` | `( addr maxlen -- len )`| Reçoit une trame Ethernet dans le tampon spécifié. |
| **203** | `net:mac` | `( -- hi lo )` | Retourne l'adresse MAC de la carte réseau sur deux mots entiers. |
| **204** | `net:status` | `( -- link_up? )` | Vérifie si le lien Ethernet physique est actif (`1`) ou débranché (`0`). |
| **205** | `net:info` | `( -- )` | Affiche l'adresse MAC, l'adresse IP et l'état de la carte réseau. |
| **206** | `net:cards` | `( -- n )` | Nombre de cartes réseau physiques détectées dans le système. |
| **207** | `net:firmware` | `( addr len -- ok? )` | Charge un microcode de firmware dans un contrôleur réseau. |
| **210** | `net:ip!` | `( a b c d -- )` | Fixe manuellement l'adresse IPv4 de la machine (ex : `192 168 1 50 net:ip!`). |
| **211** | `net:ip@` | `( -- a b c d )` | Empile les quatre octets constituant l'adresse IPv4 actuelle de la machine. |
| **212** | `net:mask!` | `( a b c d -- )` | Fixe le masque de sous-réseau IPv4 (ex : `255 255 255 0 net:mask!`). |
| **213** | `net:gw!` | `( a b c d -- )` | Fixe l'adresse de la passerelle par défaut IPv4. |
| **214** | `net:ping` | `( a b c d -- ms\|-1 )` | Envoie une requête ICMP Echo et renvoie le délai de réponse en ms ou `-1`. |
| **215** | `net:udp-send` | `( d_a d_b d_c d_d d_p s_p a l -- ok? )`| Envoie un datagramme UDP vers l'adresse et le port de destination. |
| **216** | `net:udp-recv` | `( addr max -- len ip_p s_p )`| Reçoit un paquet UDP et retourne sa longueur, l'IP d'origine et le port source. |
| **217** | `net:arp` | `( a b c d -- ok? )` | Tente de résoudre l'adresse MAC associée à une adresse IPv4 via ARP. |
| **218** | `net:dhcp` | `( -- ok? )` | Initialise une requête DHCP pour acquérir automatiquement une configuration réseau. |
| **219** | `net:poll` | `( -- )` | Interroge la carte réseau et traite les trames entrantes dans la pile. |
| **220** | `net:tcp-connect`| `( a b c d port -- sock\|-1 )`| Initialise une connexion TCP (`SYN`) vers l'adresse IP et le port donnés. |
| **221** | `net:tcp-send` | `( sock addr len -- ok? )`| Envoie un flux de données sur une socket TCP connectée. |
| **222** | `net:tcp-recv` | `( sock addr max -- len )`| Lit des données reçues sur une socket TCP. |
| **223** | `net:tcp-close`| `( sock -- )` | Ferme proprement une connexion TCP en envoyant une trame `FIN`. |
| **224** | `net:dns` | `( name_a name_l -- a b c d )`| Résout un nom de domaine via le serveur DNS configuré. |
| **225** | `net:dns!` | `( a b c d -- )` | Définit l'adresse IPv4 du serveur DNS principal. |
| **226** | `net:stack-info`| `( -- )` | Affiche l'état complet des tables ARP, DNS et sockets TCP/UDP actives. |
| **269** | `net-allow` | `( -- )` | Autorise l'exécution de toutes les primitives réseau (`net_enabled = true`). |
| **270** | `net-revoke` | `( -- )` | Réevoque et bloque l'accès aux commandes réseau par mesure de sécurité. |
| **284** | `net:http-get` | `( h_a h_l p_a p_l -- a l st )`| Télécharge une page HTTP GET et retourne l'adresse mémoire du corps et le code HTTP. |

---

## 9. Groupe 8 : Graphismes GPU & Multi-écran (230..249, 280..283)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **230** | `gpu:init` | `( -- ok? )` | Initialise le pilote graphique matériel (accélération matérielle ou fallback GOP). |
| **231** | `gpu:info` | `( -- )` | Affiche le modèle du GPU, la résolution en cours et la mémoire vidéo. |
| **232** | `gpu:modeset` | `( w h -- ok? )` | Tente de changer la résolution vidéo matérielle vers `w x h`. |
| **233** | `gpu:fill` | `( x y w h color -- )` | Remplit une zone rectangulaire avec accélération matérielle. |
| **234** | `gpu:blit` | `( sx sy w h dx dy -- )`| Transfert de blocs vidéo matériel depuis une zone source vers destination. |
| **235** | `gpu:flip` | `( -- )` | Bascule le buffer arrière (backbuffer) vers l'écran en mode double-buffering. |
| **236** | `gpu:vsync` | `( -- )` | Attend le prochain balayage vertical (VSync) du moniteur. |
| **237** | `gpu:fb-addr` | `( -- addr )` | Adresse physique du framebuffer en mémoire vidéo. |
| **238** | `gpu:fb-stride`| `( -- stride )` | Nombre de pixels par ligne (stride) du framebuffer. |
| **239** | `gpu:cursor` | `( x y -- )` | Positionne le curseur matériel à l'écran. |
| **240** | `gpu:accel?` | `( -- flag )` | Vérifie si le GPU prend en charge l'accélération matérielle (`-1`) ou software (`0`). |
| **241** | `gpu:resolution`| `( -- w h )` | Retourne la résolution courante de l'affichage en pixels. |
| **242** | `gpu:outputs` | `( -- n )` | Nombre de sorties vidéo / connecteurs détectés (HDMI, DisplayPort, eDP). |
| **243** | `gpu:select-output`| `( idx -- ok? )` | Sélectionne l'écran actif pour les opérations de dessin courantes. |
| **244** | `gpu:output-enable`| `( idx w h -- ok? )`| Active une sortie vidéo à une résolution donnée en multi-écran. |
| **245** | `gpu:output-flip`| `( idx -- )` | Effectue un flip du buffer sur un connecteur vidéo secondaire spécifique. |
| **246** | `gpu:output-fb` | `( idx -- addr stride )`| Adresse mémoire et stride d'un écran spécifique. |
| **247** | `gpu:output-info`| `( idx -- w h enabled )`| Dimensions et état d'activation d'un moniteur spécifique. |
| **248** | `gpu:output-edid`| `( idx -- valid )` | Vérifie si l'EDID du moniteur raccordé à la sortie a pu être lu. |
| **249** | `gpu:output-disable`| `( idx -- )` | Désactive une sortie vidéo / moniteur. |
| **280** | `gpu:line` | `( x1 y1 x2 y2 col -- )`| Trace une ligne avec accélération 2D native du GPU. |
| **281** | `gpu:blend` | `( x y w h col alpha -- )`| Rendu de rectangle transparent semi-transparent (alpha 0..255). |
| **282** | `gpu:text` | `( x y a l col scale -- )`| Dessine du texte directement avec le moteur graphique 2D du GPU. |
| **283** | `gpu:cursor-set`| `( a w h hx hy -- )` | Configure l'image RGBA personnalisée du curseur matériel et son point chaud (`hx`, `hy`). |

---

## 10. Groupe 9 : Sécurité, Sandbox, JIT & Mémoire u8

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **266** | `mem-bounds` | `( low high -- )` | Configure les bornes valides en mémoire accessibles au code Forth standard. |
| **267** | `file-allow` | `( addr len -- )` | Ajoute un chemin ou un préfixe de dossier à la liste blanche d'accès disque. |
| **268** | `file-revoke-all`| `( -- )` | Vvide la liste blanche des fichiers : interdit l'accès à tous les fichiers extérieurs. |
| **339** | `jit-prof` | `( -- )` | Affiche le rapport de profilage d'exécution des mots JIT natifs et interprétés. |
| **340** | `jit-prof-reset`| `( -- )` | Réinitialise les compteurs statistiques du profilage JIT. |
| **341** | `jit-prof-on` | `( -- )` | Active l'enregistrement des statistiques de profilage de performance. |
| **342** | `jit-prof-off`| `( -- )` | Désactive la collecte des métriques JIT. |
| **343** | `jit-off` | `( -- )` | Désactive l'exécution JIT native et bascule vers l'interpréteur Forth pur. |
| **344** | `jit-on` | `( -- )` | Réactive la compilation à la volée des mots Forth en code natif x86_64. |
| **345** | `bt` | `( -- )` | Affiche l'arborescence des appels (Backtrace) suite à une erreur ou un tracé. |
| **346** | `bt-on` | `( -- )` | Active l'enregistrement de l'historique d'appel dans la pile `backtrace`. |
| **347** | `bt-off` | `( -- )` | Désactive et vide la capture du backtrace. |
| **348** | `b@` | `( addr -- byte )` | Lecture d'un octet brut dans l'espace mémoire spécialisé `byte_mem`. |
| **349** | `b!` | `( byte addr -- )` | Écriture d'un octet dans la zone mémoire spécialisée `byte_mem`. |
| **350** | `bbase` | `( -- addr )` | Adresse de base de l'espace mémoire `byte_mem` (habituellement 0). |
| **351** | `bsize` | `( -- size )` | Taille totale disponible en octets dans l'espace `byte_mem` (ex: 256 Ko). |
| **352** | `balloc` | `( size -- addr )` | Alloue séquentiellement un bloc de `size` octets dans `byte_mem`. |
| **353** | `breset` | `( -- )` | Réinitialise l'index d'allocation de `byte_mem` à zéro. |
| **354** | `bfill` | `( addr n val -- )` | Remplit `n` octets dans `byte_mem` avec la valeur `val`. |
| **355** | `bmove` | `( src dst len -- )`| Copie un bloc d'octets au sein de `byte_mem`. |
| **356** | `b>c` | `( baddr caddr len -- )`| Transfère des octets depuis `byte_mem` vers des cellules 64 bits dans `memory[]`. |
| **357** | `max-instr` | `( -- n )` | Lit le nombre maximal d'instructions autorisées par quantum d'exécution. |
| **358** | `set-max-instr`| `( n -- )` | Fixe le nombre maximal d'instructions par tâche (`0` = infini). |
| **359** | `jit-reset` | `( -- )` | Efface le cache de compilation native JIT pour forcer une recompilation. |
| **360** | `device-id` | `( -- lo hi )` | Génère un identifiant cryptographique unique de 64 bits pour la machine. |
| **361** | `jit-verify` | `( addr len -- flag )` | Vérifie l'intégrité et la signature d'un binaire JIT mis en cache sur disque. |
| **362** | `jit-sign` | `( -- )` | Calcule l'empreinte et signe le cache JIT dans le fichier de sécurité `BOOT.SIG`. |
| **363** | `jit-mode` | `( -- )` | Affiche l'état de sécurité du JIT (Signé ou Non signé). |
| **364** | `security-info`| `( -- )` | Affiche l'état de l'authentification JIT et l'identifiant machine. |

---

## 11. Groupe 10 : I2C, Touchscreen, Clavier & Souris HID

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **274** | `i2c:status` | `( -- found init )`| Vérifie si le contrôleur tactile I2C-HID a été trouvé et initialisé. |
| **275** | `i2c:read` | `( -- x y left right )`| Lit l'état du pavé tactile ou de l'écran tactile I2C-HID. |
| **276** | `i2c:gesture` | `( -- type dx dy )`| Récupère le dernier geste multipoint tactile détecté (Tap, Scroll, Pinch, etc.). |
| **277** | `i2c:cal-set` | `( mx my dz sm -- )`| Configure les marges, la zone morte et le lissage du pavé tactile. |
| **278** | `i2c:cal-get` | `( -- mx my dz sm )`| Lit la configuration de calibration actuelle de l'écran tactile. |
| **279** | `i2c:contacts` | `( -- n )` | Nombre de doigts actuellement en contact avec le pavé/écran tactile. |
| **365** | `kb-found` | `( -- flag )` | Indique si un clavier USB HID est identifié dans le système. |
| **366** | `kb-poll` | `( -- flag )` | Force une scrutation USB pour vérifier l'arrivée d'une nouvelle touche. |
| **367** | `kb-mods` | `( -- mods )` | Lit le masque des touches modificatrices (Shift, Ctrl, Alt, Meta). |
| **368** | `kb-keys` | `( -- k1 k2 k3 k4 k5 k6 )`| Retourne les codes HID bruts des 6 touches simultanément pressées. |
| **369** | `kb-read` | `( -- n k1..k6 )` | Lit et résout sur la pile le nombre et les codes de caractères disponibles. |
| **370** | `hid>azerty` | `( hid mods -- char )` | Convertit un code de touche HID et ses modificateurs en caractère AZERTY. |
| **371** | `kb-readchar` | `( -- char\|0 )` | Lit directement un caractère typé selon la disposition configurée ou `0`. |
| **372** | `set-cursor` | `( x y -- )` | Déplace le curseur de la souris à une position absolue à l'écran. |
| **373** | `mouse-auto` | `( flag -- )` | Active ou désactive le pilote automatique de la souris dans le bureau Rust. |
| **374** | `set-buttons` | `( btn -- )` | Modifie manuellement l'état des boutons cliqués de la souris (`1` = G, `2` = D). |
| **375** | `usb:list` | `( -- )` | Affiche l'arborescence des concentrateurs et périphériques USB connectés. |
| **376** | `usb:save` | `( -- )` | Exporte un rapport de diagnostic complet des périphériques USB sur `USB_REPORT.TXT`. |
| **878** | `kbd:map` | `( lang -- )` | Sélectionne la disposition du clavier (`0` = QWERTY, `1` = AZERTY). |

---

## 12. Groupe 11 : Mots ANS étendus, Chaînes & Vocabulaires (290..338)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **290** | `count` | `( addr -- addr+1 len )` | Transforme une chaîne à longueur fixée en préfixe en couple adresse/longueur. |
| **291** | `compare` | `( a1 l1 a2 l2 -- n )`| Compare deux chaînes en mémoire (`0` = égales, `-1` = inférieure, `1` = supérieure). |
| **292** | `search` | `( a1 l1 a2 l2 -- a3 l3 f )`| Cherche une sous-chaîne `a2 l2` dans `a1 l1`. Renvoie le reste, sa longueur et un drapeau. |
| **300** | `restore-marker`| `( sp sd sh sv -- )` | Restaure l'état dictionnaire, pile de chaînes et variables sauvegardé par `marker`. |
| **310** | `critical-begin`| `( -- )` | Entrée en section critique : désactive temporairement la préemption d'ordonnanceur. |
| **311** | `critical-end` | `( -- )` | Sortie de section critique : réautorise le préemption d'instructions. |
| **312** | `*/` | `( n1 n2 n3 -- res )` | Calcule `(n1 * n2) / n3` en précision intermédiaire 128 bits sans dépassement. |
| **313** | `cell` | `( -- 8 )` | Retourne la taille en octets d'une cellule Forth natif 64 bits (`8`). |
| **314** | `blank` | `( addr len -- )` | Remplit une région mémoire avec des caractères espace ASCII (`32`). |
| **315** | `c,` | `( char -- )` | Compile un octet individuel à l'adresse de compilation courante `here`. |
| **316** | `,` | `( val -- )` | Compile un mot entier 64 bits à l'adresse de compilation courante `here`. |
| **317** | `>body` | `( xt -- data_addr )`| Convertit l'index d'un mot créateur vers l'adresse mémoire de son corps (`create_data`). |
| **318** | `evaluate` | `( addr len -- )` | Exécute et compile à la volée une chaîne Forth contenue en mémoire. |
| **319** | `fm/mod` | `( d_lo d_hi n -- rem quot )`| Division double floored (arrondie vers l'infini négatif). |
| **320** | `sm/rem` | `( d_lo d_hi n -- rem quot )`| Division double symétrique (arrondie vers zéro). |
| **321** | `um*` | `( u1 u2 -- lo hi )` | Multiplication non signée de deux 64 bits donnant un résultat 128 bits. |
| **322** | `um/mod` | `( lo hi u1 -- rem quot )`| Division non signée d'un 128 bits par un 64 bits. |
| **323** | `fullscreen-mode`| `( addr len -- )` | Active le mode plein écran Forth : exécute le mot indiqué à chaque frame vidéo. |
| **324** | `fullscreen-off`| `( -- )` | Désactive le plein écran Forth et restitue l'affichage au bureau Rust principal. |
| **325** | `canvas-resize`| `( w h -- )` | Redimensionne le canvas off-screen Forth à une nouvelle taille maximale (`4096x4096`). |
| **326** | `fb-text` | `( x y a l col scale -- )`| Dessine du texte mis à l'échelle sur le canvas Forth. |
| **327** | `rect-outline` | `( x y w h color -- )` | Dessine uniquement le contour vide d'un rectangle sur le canvas Forth. |
| **328** | `source` | `( -- addr u )` | Copie le tampon source courant d'entrée dans `memory[]` et renvoie ses coordonnées. |
| **329** | `parse-name` | `( -- addr u )` | Extrait le prochain mot délimité par des espaces depuis le tampon d'entrée. |
| **330** | `parse` | `( char -- addr u )` | Parse une chaîne depuis le tampon d'entrée jusqu'au caractère délimiteur. |
| **331** | `refill` | `( -- flag )` | Lit une ligne depuis l'entrée clavier stdin et met à jour `source_buffer`. |
| **332** | `>in` | `( -- addr )` | Pousse l'adresse mémoire contenant l'offset de lecture dans le tampon d'entrée. |
| **333** | `vocabulary` | `( "name" -- )` | Définit et crée un nouveau vocabulaire dictionnaire isolé. |
| **334** | `also` | `( -- )` | Duplique le vocabulaire courant au sommet de l'ordre de recherche (`search_order`). |
| **335** | `only` | `( -- )` | Réinitialise l'ordre de recherche au seul vocabulaire de base `FORTH`. |
| **336** | `forth` | `( -- )` | Ajoute le vocabulaire principal `FORTH` (index 0) dans l'ordre de recherche. |
| **337** | `definitions`| `( -- )` | Assigne le vocabulaire courant pour la création des prochaines définitions. |
| **338** | `set-search-order`| `( vocab_idx -- )`| Pousse manuellement l'index d'un vocabulaire dans `search_order`. |

---

## 13. Groupe 12 : Allocation de pages & Ordonnanceur v2 (377..387, 410..418)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **377** | `²` | `( n -- n*n )` | Calcule directement le carré de la valeur au sommet de la pile. |
| **378** | `2>r` | `( n1 n2 -- )` (R: `-- n1 n2`)| Déplace deux éléments vers la pile de retour `rstack`. |
| **379** | `2r>` | `( -- n1 n2 )` (R: `n1 n2 --`)| Rapatrie deux éléments depuis `rstack` vers la pile de données. |
| **380** | `unloop` | `( -- )` (R: `lim idx --`)| Retire les paramètres de la boucle courante depuis `loop_rstack`. |
| **381** | `mem-info` | `( -- tot free used )` | Pousse les statistiques globales de la mémoire en nombre de pages physiques. |
| **382** | `page-alloc` | `( -- phys_addr )` | Alloue une page physique individuelle de 4 Ko. |
| **383** | `page-free` | `( phys_addr -- )` | Libère une page physique de 4 Ko. |
| **384** | `page-allocn`| `( count -- phys_addr )`| Alloue une plage contiguë de `count` pages physiques. |
| **385** | `page-freen` | `( phys_addr count -- )`| Libère un bloc de `count` pages physiques. |
| **386** | `mem-dump` | `( addr count -- )` | Affiche un dump hexadécimal et ASCII d'une zone mémoire sur 16 colonnes. |
| **387** | `mem-used` | `( -- bytes )` | Affiche la mémoire consommée dans le tas de l'allocateur Rust. |
| **410** | `proc-create`| `( addr len -- pid )` | Crée un nouveau processus indépendant dans l'ordonnanceur préemptif v2. |
| **411** | `proc-kill` | `( pid -- )` | Envoie un signal de terminaison et arrête immédiatement le processus identifié. |
| **412** | `proc-list` | `( -- )` | Affiche la liste des processus actifs, leur état, priorité et cycles consommés. |
| **413** | `proc-info` | `( pid -- )` | Affiche un diagnostic détaillé pour le processus `pid`. |
| **414** | `proc-wait` | `( pid -- )` | Met en sommeil le processus appelant en attendant qu'une tâche se termine. |
| **415** | `getpid` | `( -- pid )` | Retourne l'identifiant (PID) du processus Forth en cours d'exécution. |
| **416** | `yield` | `( -- )` | Abandonne le reste de la tranche de temps CPU en cours pour passer à une autre tâche. |
| **417** | `sleep` | `( ms -- )` | Suspend l'exécution du processus courant pendant `ms` millisecondes. |
| **418** | `nice` | `( priority -- )` | Modifie le niveau de priorité d'ordonnancement du processus courant. |

---

## 14. Groupe 13 : Système de fichiers VFS v2 (POSIX) (420..434)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **420** | `open` | `( a l flags -- fd\|-1 )` | Ouvre ou crée un fichier dans l'arborescence VFS selon les drapeaux spécifiés. |
| **421** | `close` | `( fd -- )` | Ferme un descripteur de fichier VFS ouvert. |
| **422** | `read` | `( fd buf count -- n\|-1 )`| Lit un flux d'octets depuis le fichier vers l'adresse mémoire fournie. |
| **423** | `write` | `( fd buf count -- n\|-1 )`| Écrit des octets depuis la mémoire vers un descripteur de fichier ouvert. |
| **424** | `seek` | `( fd pos whence -- new_p )`| Déplace le curseur de position de lecture/écriture dans le fichier (`whence` : 0=SET, 1=CUR, 2=END). |
| **425** | `stat` | `( a l -- size mtime type )`| Inspecte un fichier et renvoie sa taille, sa date de modification et son type. |
| **426** | `readdir` | `( a l -- )` | Liste sur la console tous les fichiers et sous-dossiers présents dans le répertoire. |
| **427** | `mkdir` | `( a l -- ok? )` | Crée un nouveau répertoire dans l'arborescence VFS. |
| **428** | `unlink` | `( a l -- ok? )` | Supprime un fichier du système de fichiers VFS. |
| **429** | `mount` | `( a l fstype -- ok? )` | Monte un système de fichiers virtuel (0=RamFs, 1=DevFs, 2=ProcFs) sur un chemin. |
| **430** | `umount` | `( a l -- ok? )` | Démonte un point de montage virtuel du VFS. |
| **431** | `sync` | `( -- )` | Force l'écriture des mémoires tampons du VFS sur le support de stockage. |
| **432** | `dup-fd` | `( fd -- new_fd\|-1 )` | Duplique un descripteur de fichier VFS existant. |
| **433** | `pipe` | `( -- r_fd w_fd )` | Crée un canal de communication inter-processus (tube POSIX) en mémoire. |
| **434** | `fcntl` | `( fd cmd arg -- res\|-1 )`| Exécute une commande de contrôle avancée sur un descripteur de fichier. |

---

## 15. Groupe 14 : Gestionnaire de fenêtres (Window Manager) (500..520)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **500** | `win:create` | `( x y w h a l f -- wid )`| Crée une nouvelle fenêtre avec titre et drapeaux et renvoie son ID. |
| **501** | `win:destroy` | `( wid -- )` | Ferme et détruit la fenêtre sélectionnée. |
| **502** | `win:move` | `( wid x y -- )` | Déplace la fenêtre vers une position `(x, y)` sur le bureau. |
| **503** | `win:resize` | `( wid w h -- )` | Redimensionne la fenêtre à une nouvelle largeur et hauteur. |
| **504** | `win:show` | `( wid -- )` | Rend une fenêtre visible sur le bureau. |
| **505** | `win:hide` | `( wid -- )` | Masque une fenêtre sans la détruire. |
| **506** | `win:focus` | `( wid -- )` | Place la fenêtre au premier plan et lui donne le focus clavier. |
| **507** | `win:title!` | `( wid a l -- )` | Modifie le libellé affiché dans la barre de titre de la fenêtre. |
| **508** | `win:fb` | `( wid -- a s w h )` | Récupère le pointeur de buffer, le stride, la largeur et hauteur d'une fenêtre. |
| **509** | `win:flip` | `( wid -- )` | Signale que le buffer est prêt (inutile, géré par le compositeur). |
| **510** | `win:event` | `( wid -- type x y key )`| Dépile un événement reçu par la fenêtre (MouseDown, KeyDown, Close, etc.). |
| **511** | `win:list` | `( -- n [wid]*n )` | Empile l'ordre Z actuel de toutes les fenêtres affichées. |
| **512** | `win:raise` | `( wid -- )` | Monte la fenêtre au-dessus de toutes les autres dans l'ordre Z. |
| **513** | `win:lower` | `( wid -- )` | Place la fenêtre sous toutes les autres dans l'ordre Z. |
| **514** | `win:maximize` | `( wid -- )` | Agrandit la fenêtre pour occuper toute la surface du bureau. |
| **515** | `win:minimize` | `( wid -- )` | Réduit la fenêtre dans la barre des tâches. |
| **516** | `win:restore` | `( wid -- )` | Restaure une fenêtre maximisée ou minimisée à sa position d'origine. |
| **517** | `win:flags` | `( wid -- flags )` | Lit le masque de bits des attributs (bordure, redimensionnable, etc.). |
| **518** | `win:flags!` | `( wid flags -- )` | Applique un nouveau masque de drapeaux à la fenêtre. |
| **519** | `win:drag-start`| `( wid x y -- )` | Initie le déplacement d'une fenêtre par la souris. |
| **520** | `win:drag-end` | `( wid -- )` | Termine le déplacement de la fenêtre par la souris. |

---

## 16. Groupe 15 : Graphismes 2D avancés, Sprites & Images (530..554)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **530** | `gfx:circle` | `( cx cy r col -- )` | Trace le contour d'un cercle à la position centrale (`cx`, `cy`). |
| **531** | `gfx:fill-circle`| `( cx cy r col -- )` | Dessine un cercle plein de rayon `r`. |
| **532** | `gfx:ellipse` | `( cx cy rx ry col -- )` | Trace une ellipse avec demi-axes horizontal (`rx`) et vertical (`ry`). |
| **533** | `gfx:arc` | `( cx cy r s e col -- )`| Trace un arc de cercle entre deux angles (en degrés). |
| **534** | `gfx:polygon` | `( addr n col -- )` | Dessine un polygone défini par un tableau de `n` points `(x, y)` en mémoire. |
| **535** | `gfx:bezier` | `( x1 y1 cx cy x2 y2 col -- )`| Trace une courbe de Bézier quadratique passant par le point de contrôle. |
| **536** | `gfx:gradient` | `( x y w h c1 c2 dir -- )`| Rendu d'un dégradé linéaire (`dir`: 0=horiz, 1=vert). |
| **537** | `gfx:alpha-blend`| `( x y w h a alpha -- )` | Dessine un tampon image avec application de transparence alpha (`0..255`). |
| **538** | `gfx:clip-set` | `( x y w h -- )` | Restreint toutes les opérations graphiques suivantes à ce rectangle (clipping). |
| **539** | `gfx:clip-clear` | `( -- )` | Supprime la zone de rognage et permet le dessin sur l'ensemble du buffer. |
| **540** | `gfx:sprite-load`| `( addr w h -- sid )` | Charge un bitmap RGBA en mémoire vers le gestionnaire de sprites et renvoie son ID. |
| **541** | `gfx:sprite-draw`| `( sid x y -- )` | Affiche le sprite sélectionné aux coordonnées à l'écran. |
| **542** | `gfx:sprite-free`| `( sid -- )` | Libère la mémoire associée à un sprite. |
| **543** | `gfx:font-load`| `( size -- fid )` | Sélectionne une taille de police bitmap et renvoie son ID de police. |
| **544** | `gfx:font-text`| `( fid x y a l col sz -- )`| Affiche une chaîne ASCII avec la police configurée. |
| **545** | `gfx:image-decode`| `( addr len -- iid w h )`| Décode une image en mémoire et retourne son identifiant, largeur et hauteur. |
| **546** | `gfx:image-draw`| `( iid x y -- )` | Affiche une image décodée à l'écran. |
| **547** | `gfx:image-scale`| `( iid x y w h -- )` | Affiche une image redimensionnée aux nouvelles dimensions. |
| **548** | `gfx:image-free`| `( iid -- )` | Supprime une image décodée de la mémoire. |
| **549** | `gfx:rounded-rect`| `( x y w h r col -- )` | Trace un rectangle plein avec des coins arrondis de rayon `r`. |
| **550** | `gfx:shadow` | `( x y w h blur col -- )`| Dessine une ombre portée adoucie avec flou (`blur`). |
| **551** | `gfx:image-load-file`| `( a l -- iid w h\|-1 0 0 )`| Lit un fichier image sur le disque et le décode. |
| **552** | `gfx:image-info`| `( iid -- w h )` | Récupère les dimensions d'une image chargée. |
| **553** | `gfx:image-pixel`| `( iid x y -- color )` | Extrait la valeur d'un pixel dans une image en mémoire. |
| **554** | `gfx:set-target-canvas`| `( -- )` | Redirige toutes les primitives GFX pour dessiner sur le canvas Forth off-screen. |

---

## 17. Groupe 16 : Initialisation du système & Fichiers de haut niveau (555..575, 862..864)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **555** | `exit-uefi` | `( -- )` | Signale l'arrêt du bootloader UEFI et la bascule vers le mode exécution natif. |
| **556** | `init-gop` | `( -- )` | Initialise et affiche le statut du framebuffer graphique UEFI GOP. |
| **557** | `init-acpi` | `( -- )` | Analyse et consigne les tables ACPI et SMBIOS de la carte mère. |
| **558** | `init-pit` | `( -- )` | Active l'horloge programmable x86 (PIT) à ~100 Hz et charge la table IDT. |
| **559** | `init-usb` | `( -- )` | Lance la découverte et l'initialisation du contrôleur USB xHCI. |
| **560** | `init-drivers` | `( -- )` | Exécute la détection globale de tous les périphériques PCI enregistrés. |
| **561** | `init-fs` | `( -- )` | Monte le volume USB FAT32 racine, vérifie le disque et compile `BOOT.FTH`. |
| **562** | `init-scheduler`| `( -- )` | Démarre l'ordonnanceur préemptif multitâche v2. |
| **563** | `init-gfx` | `( -- )` | Initialise la mémoire du moteur de dessin 2D et assigne la cible vidéo. |
| **564** | `init-window` | `( -- )` | Active le gestionnaire de fenêtres du bureau Epona OS. |
| **565** | `file-read` | `( b bl p_a p_l -- read )`| Lit des octets depuis un fichier vers un tampon (utilise le disque `DISK_FS`). |
| **566** | `file-write` | `( a l p_a p_l -- written )`| Écrit ou écrase le contenu d'un fichier sur le support de stockage. |
| **567** | `file-exists` | `( p_a p_l -- flag )` | Vérifie si un fichier est accessible (`1` = oui, `0` = non). |
| **568** | `file-size` | `( p_a p_l -- size\|-1 )`| Retourne la taille en octets d'un fichier ou `-1` s'il est introuvable. |
| **569** | `file-list` | `( p_a p_l -- )` | Affiche sur la sortie standard les fichiers et dossiers du répertoire. |
| **570** | `irq-register` | `( irq xt -- ok? )` | Enregistre un mot Forth comme handler d'une interruption IRQ. |
| **571** | `irq-unregister`| `( irq -- )` | Détache le handler associé à un numéro d'interruption. |
| **572** | `irq-enable` | `( irq -- )` | Démasque et active une interruption matérielle sur le contrôleur PIC. |
| **573** | `irq-disable` | `( irq -- )` | Masque une interruption sur le contrôleur PIC. |
| **574** | `driver-register`| `( a l typ -- ok? )` | Enregistre un pilote dans le gestionnaire de pilotes système. |
| **575** | `driver-find` | `( a l -- ok? )` | Recherche par nom si un pilote spécifique est actif (`-1` = oui, `0` = non). |
| **862** | `included` | `( addr len -- )` | Charge en mémoire et compile directement le script Forth indiqué. |
| **863** | `read-file` | `( a l b m -- n )` | Lit jusqu'à `m` octets depuis le fichier vers un tampon et retourne le nombre lu. |
| **864** | `list-dir` | `( addr len -- count )`| Met en cache l'arborescence du dossier dans `dir_table` et renvoie le nombre d'entrées. |

---

## 18. Groupe 17 : Horloge haute résolution (RTC/TSC) & Timers (600..604)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **600** | `time:now` | `( -- s ns )` | Lit le compteur monotone TSC et retourne le temps écoulé en secondes et nanosecondes. |
| **601** | `time:unix` | `( -- s )` | Convertit la date et l'heure de la RTC en timestamp UNIX (secondes depuis 1970). |
| **602** | `time:set-unix`| `( s -- )` | Reçoit un timestamp UNIX et ajuste en conséquence l'horloge matérielle CMOS RTC. |
| **603** | `alarm:new` | `( ms xt -- aid )` | Enregistre une minuterie qui exécutera le mot `xt` après un délai de `ms` millisecondes. |
| **604** | `alarm:cancel` | `( aid -- )` | Annule une alarme ou minuterie en cours par son identifiant (`aid`). |

---

## 19. Groupe 18 : Mémoire virtuelle & Pagination VMM (700..717, 770..775)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **700** | `vm:init` | `( -- ok? )` | Initialise l'espace d'adressage virtuel (mappage 1:1 pour 0..2 Mo) et active le registre `CR3`. |
| **701** | `vm:map` | `( va pa flags -- )` | Applique un mappage d'une page de 4 Ko entre une adresse virtuelle et physique. |
| **702** | `vm:unmap` | `( va -- )` | Supprime le mappage d'une page virtuelle de 4 Ko. |
| **703** | `vm:virt->phys`| `( va -- pa )` | Interroge la table PML4 active pour obtenir l'adresse physique (`0` si non mappée). |
| **704** | `vm:alloc` | `( pages -- va )` | Alloue `pages` de 4 Ko de mémoire physique et retourne l'adresse virtuelle contiguë. |
| **705** | `vm:free` | `( va pages -- )` | Supprime le mappage et libère un bloc de pages virtuelles allouées par `vm:alloc`. |
| **706** | `mmap` | `( a l pr fl fd off -- a )`| Alloue une région virtuelle anonyme en mémoire (émulation de `mmap`). |
| **707** | `munmap` | `( addr len -- ok? )` | Libère la plage mémoire allouée par `mmap`. |
| **708** | `mprotect` | `( addr len prot -- ok? )`| Modifie les autorisations (lecture, écriture, exécution) sur une plage de mémoire. |
| **709** | `brk` | `( addr -- newbrk )` | Déplace la limite supérieure (program break) du segment de tas. |
| **710** | `sbrk` | `( n -- oldbrk )` | Augmente ou réduit la taille du tas de `n` octets et retourne l'ancienne limite. |
| **714** | `tlb:flush` | `( addr -- )` | Invalide une entrée de la table TLB du processeur (`INVLPG`) pour une adresse. |
| **715** | `tlb:flush-all`| `( -- )` | Purge complètement la table TLB en rechargent le contenu du registre `CR3`. |
| **716** | `cr3@` | `( -- pml4 )` | Lit l'adresse physique de base de la table des pages (registre CPU `CR3`). |
| **717** | `cr3!` | `( pml4 -- )` | Bascule l'espace de pagination active en modifiant le registre `CR3`. |
| **770** | `mem:alloc-pages`| `( n -- va )` | Alloue un bloc contigu de `n` pages physiques et renvoie son adresse (max 4096). |
| **771** | `mem:free-pages`| `( va n -- )` | Restitue à l'allocateur `n` pages contiguës. |
| **772** | `mem:map-mmio` | `( pa sz fl -- va )` | Mappe une région de registres matériels (MMIO) dans l'espace virtuel. |
| **773** | `mem:unmap` | `( va sz -- )` | Démappe une région mémoire allouée ou MMIO. |
| **774** | `mem:virt->phys`| `( va -- pa )` | Convertit une adresse virtuelle en adresse physique (mode mappage 1:1 par défaut). |
| **775** | `mem:total` | `( -- tot_kb free_kb )`| Retourne la quantité totale et libre de mémoire vive du système en Ko. |

---

## 20. Groupe 19 : Pilotes Phase 2 (MMIO, Port I/O, PCI, IRQ, GOP, CMOS) (720..854)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **720** | `mmio@` | `( addr -- u32 )` | Alias Phase 2 de lecture MMIO 32 bits. |
| **721** | `mmio!` | `( val addr -- )` | Alias Phase 2 d'écriture MMIO 32 bits. |
| **722** | `mmio-w@` | `( addr -- u16 )` | Lecture MMIO 16 bits sur une adresse. |
| **723** | `mmio-w!` | `( val addr -- )` | Écriture MMIO 16 bits sur une adresse. |
| **724** | `mmio-b@` | `( addr -- u8 )` | Lecture MMIO 8 bits. |
| **725** | `mmio-b!` | `( val addr -- )` | Écriture MMIO 8 bits. |
| **740..745** | `inb`..`outl` | *Divers* | Alias 32 bits stricts des instructions x86 I/O `inb`, `outb`, `inw`, `outw`, `inl`, `outl`. |
| **750..752** | `pci:read-cfg*`| `( b d f off -- val )` | Lecture 8, 16 ou 32 bits dans le registre de configuration d'un périphérique PCI. |
| **753..755** | `pci:write-cfg*`| `( val b d f off -- )`| Écriture 8, 16 ou 32 bits dans un registre de configuration PCI. |
| **756** | `pci:bar` | `( b d f barn -- a s )`| Inspecte et renvoie l'adresse de base et la taille d'un BAR PCI. |
| **757** | `pci:list` | `( -- count )` | Lance un scan complet du bus PCI, met le résultat en cache et retourne le nombre de périphériques. |
| **758** | `pci:dev` | `( idx -- b d f v id c s )`| Extrait les attributs d'un périphérique du cache PCI par son index. |
| **790** | `irq:attach` | `( irq xt -- ok? )` | Enregistre un mot comme handler d'une interruption PIC. |
| **791** | `irq:detach` | `( irq -- )` | Supprime un mot du traitement d'une interruption PIC. |
| **792** | `irq:mask` | `( irq -- )` | Masque et désactive une interruption IRQ (0..15). |
| **793** | `irq:unmask` | `( irq -- )` | Réactive une interruption IRQ masquée sur le PIC. |
| **794** | `irq:ack` | `( irq -- )` | Envoie manuellement le signal End-Of-Interrupt (EOI) au contrôleur d'interruption. |
| **795** | `irq:wait` | `( -- 0 )` | Rend le CPU en attendant le réveil d'une routine d'interruption. |
| **800** | `gfb-addr` | `( -- addr )` | Pointeur de base de la mémoire vidéo GOP. |
| **801** | `gfb-width` | `( -- w )` | Largeur du framebuffer GOP en pixels. |
| **802** | `gfb-height` | `( -- h )` | Hauteur du framebuffer GOP en pixels. |
| **803** | `gfb-stride` | `( -- s )` | Nombre de pixels par ligne (stride) en mémoire vidéo. |
| **804** | `gfb-bpp` | `( -- 32 )` | Profondeur de couleur de l'écran en bits par pixel (`32`). |
| **805** | `gfb-pixel-format`| `( -- 0 )` | Code du format de couleur utilisé par défaut (`0` = BGR). |
| **810..812** | `xhci:*` | *Divers* | Wrappers pour initialiser, arrêter ou compter les ports d'un contrôleur USB xHCI. |
| **813..818** | `ahci:*` | *Divers* | Wrappers pour initialiser, inspecter et piloter un lecteur SATA AHCI. |
| **819..821** | `nvme:*` | *Divers* | Wrappers pour initialiser, éteindre et compter les disques SSD NVMe. |
| **822..825** | `hda:*` | *Divers* | Wrappers pour interroger un contrôleur audio Intel HDA. |
| **826** | `net:e1000:init`| `( bar -- ok? )` | Initialise un adaptateur réseau Intel e1000 Gigabit Ethernet. |
| **840** | `drv:log` | `( addr len -- )` | Affiche un message de journalisation système préfixé par `[DRV]`. |
| **841** | `drv:loaded?` | `( addr len -- idx )` | Retourne l'index d'un pilote en cours d'exécution par nom (`-1` si introuvable). |
| **842** | `ms-delay` | `( ms -- )` | Pause l'exécution pendant `ms` millisecondes (limité à 60s max). |
| **843** | `us-delay` | `( us -- )` | Pause l'exécution pendant `us` microsecondes. |
| **844** | `tsc` | `( -- tsc )` | Lecture en temps réel du compteur de cycles TSC (identique à `rdtsc`). |
| **846** | `msr@` | `( msr -- hi lo )` | Alias de lecture MSR compatible (retourne poids fort puis faible). |
| **847** | `msr!` | `( lo hi msr -- )` | Alias d'écriture MSR compatible. |
| **848** | `dev:register` | `( a l typ priv -- id )`| Enregistre un périphérique personnalisé dans le gestionnaire système. |
| **850** | `cmos:read` | `( reg -- u8 )` | Lit la valeur d'un registre de l'horloge temps réel CMOS (`0..0x7F`). |
| **851** | `cmos:write` | `( val reg -- )` | Écrit un octet de paramétrage dans l'horloge temps réel CMOS. |
| **852** | `cmos:time` | `( -- s m h )` | Lit directement l'heure courante (secondes, minutes, heures) dans le CMOS. |
| **853** | `cmos:date` | `( -- d m y )` | Lit le jour, le mois et l'année en cours depuis le CMOS. |
| **854** | `tsc:freq` | `( -- khz )` | Retourne la fréquence de fonctionnement calibrée de l'horloge TSC en kHz. |

---

## 21. Groupe 20 : Unicode UTF-8 & Polices PSF (865..877)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **865** | `utf8:decode` | `( a l -- cp size )` | Extrait et décode le premier point de code Unicode UTF-8 (1 à 4 octets). |
| **866** | `utf8:encode` | `( cp buf -- size )` | Encode un point de code Unicode au format UTF-8 en mémoire et retourne sa taille. |
| **867** | `utf8:len` | `( addr len -- n )` | Compte le nombre de caractères (points de code) dans une chaîne UTF-8. |
| **868** | `font:load-psf`| `( a l -- fid\|-1 )` | Parse une police PSF1/PSF2 stockée dans `byte_mem` et renvoie son identifiant. |
| **869** | `font:select` | `( fid -- )` | Active une police comme police par défaut pour le rendu texte. |
| **870** | `font:size` | `( -- w h )` | Pousse la hauteur (`h`) et la largeur (`w`) des glyphes de la police active. |
| **871** | `font:measure` | `( a l -- h w )` | Calcule les dimensions en pixels nécessaires pour dessiner une chaîne UTF-8. |
| **872** | `gfx:glyph` | `( cp -- h w addr )` | Copie le bitmap d'un glyphe dans `byte_mem` et renvoie hauteur, largeur et adresse. |
| **873** | `up:case` | `( cp -- cp' )` | Convertit un point de code Unicode en majuscule. |
| **874** | `down:case` | `( cp -- cp' )` | Convertit un point de code Unicode en minuscule. |
| **875** | `is:alpha?` | `( cp -- flag )` | Vérifie si le point de code correspond à une lettre de l'alphabet (`-1` si vrai). |
| **876** | `is:digit?` | `( cp -- flag )` | Vérifie si le point de code correspond à un chiffre numérique (`-1` si vrai). |
| **877** | `unicode:combining?`| `( cp -- flag )` | Détecte si le caractère est un accent/diacritique combinant (`-1` si vrai). |

---

## 22. Groupe 21 : Flottants IEEE 754 (SSE2) & Algèbre (900..979)

> **Note :** Les flottants sont encodés sur la pile d'entiers sous forme de bits 64 bits (`f64::to_bits`).

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **900** | `f+` | `( f1 f2 -- f3 )` | Addition flottante IEEE 754 double précision (`f1 + f2`). |
| **901** | `f-` | `( f1 f2 -- f3 )` | Soustraction flottante double précision (`f1 - f2`). |
| **902** | `f*` | `( f1 f2 -- f3 )` | Multiplication flottante double précision (`f1 * f2`). |
| **903** | `f/` | `( f1 f2 -- f3 )` | Division flottante double précision (`f1 / f2`). |
| **904** | `f.` | `( f -- )` | Affiche un flottant avec 6 chiffres par défaut après la virgule. |
| **905** | `f<` | `( f1 f2 -- flag )` | Strictement inférieur flottant (`f1 < f2`). |
| **906** | `f>` | `( f1 f2 -- flag )` | Strictement supérieur flottant (`f1 > f2`). |
| **907** | `f=` | `( f1 f2 -- flag )` | Égalité flottante (`f1 == f2`). |
| **908** | `f<=` | `( f1 f2 -- flag )` | Inférieur ou égal flottant (`f1 <= f2`). |
| **909** | `f>=` | `( f1 f2 -- flag )` | Supérieur ou égal flottant (`f1 >= f2`). |
| **910** | `f0=` | `( f -- flag )` | Vrai si le flottant est égal à `0.0`. |
| **911** | `f0<` | `( f -- flag )` | Vrai si le flottant est strictement négatif. |
| **912** | `fnegate` | `( f -- -f )` | Inverse le signe d'un flottant (`-f`). |
| **913** | `fabs` | `( f -- \|f\| )` | Valeur absolue d'un flottant (`|f|`). |
| **914** | `fmin` | `( f1 f2 -- f )` | Retourne le plus petit des deux flottants. |
| **915** | `fmax` | `( f1 f2 -- f )` | Retourne le plus grand des deux flottants. |
| **916** | `fsqrt` | `( f -- sqrt(f) )` | Racine carrée d'un flottant. |
| **917** | `fsin` | `( f -- sin(f) )` | Sinus d'un angle exprimé en radians (via `libm`). |
| **918** | `fcos` | `( f -- cos(f) )` | Cosinus d'un angle en radians. |
| **919** | `ftan` | `( f -- tan(f) )` | Tangente d'un angle en radians. |
| **920** | `fatan2` | `( fy fx -- angle )` | Arc-tangente de `fy / fx` retournant l'angle dans les quatre quadrants. |
| **921** | `fexp` | `( f -- e^f )` | Exponentielle naturelle (`e^f`). |
| **922** | `fln` | `( f -- ln(f) )` | Logarithme népérien/naturel en base `e`. |
| **923** | `flog2` | `( f -- log2(f) )` | Logarithme en base 2. |
| **924** | `fpow` | `( base exp -- res )` | Éléve un nombre à une puissance flottante (`base^exp`). |
| **925** | `ffloor` | `( f -- f' )` | Arrondi vers l'entier inférieur (plancher). |
| **926** | `fceil` | `( f -- f' )` | Arrondi vers l'entier supérieur (plafond). |
| **927** | `fround` | `( f -- f' )` | Arrondi bancaire vers l'entier le plus proche (ties-to-even). |
| **928** | `f>i` | `( f -- entier )` | Tronque un flottant et retourne un entier 64 bits. |
| **929** | `i>f` | `( entier -- f )` | Convertit un entier 64 bits en flottant `f64`. |
| **930** | `f>s` | `( f addr -- len )` | Formate un flottant en ASCII décimal dans `byte_mem` et retourne sa longueur. |
| **931** | `s>f` | `( addr len -- f )` | Parse une chaîne ASCII dans `byte_mem` en un nombre flottant `f64`. |
| **932** | `fpi` | `( -- pi )` | Constante mathématique Pi (`3.1415926535...`). |
| **933** | `fe` | `( -- e )` | Constante d'Euler (`2.7182818284...`). |
| **934** | `f.prec` | `( f prec -- )` | Affiche un flottant avec un nombre exact `prec` de décimales (0..15). |
| **935** | `fdup` | `( f -- f f )` | Alias de `dup` pour dupliquer un flottant sur la pile. |
| **936** | `fdrop` | `( f -- )` | Alias de `drop` pour supprimer le flottant au sommet. |
| **937** | `fswap` | `( f1 f2 -- f2 f1 )` | Alias de `swap` pour les flottants. |
| **938** | `fover` | `( f1 f2 -- f1 f2 f1 )`| Alias de `over` pour les flottants. |
| **939** | `frot` | `( f1 f2 f3 -- f2 f3 f1 )`| Alias de `rot` pour les flottants. |
| **940** | `f!` | `( f addr -- )` | Stocke les bits d'un `f64` à l'adresse mémoire spécifiée. |
| **941** | `f@` | `( addr -- f )` | Lit un flottant `f64` depuis la mémoire. |
| **942** | `fhypot` | `( fx fy -- hyp )` | Calcule l'hypoténuse `sqrt(fx² + fy²)`. |
| **943** | `fasin` | `( f -- f' )` | Arc-sinus d'un nombre (en radians). |
| **944** | `facos` | `( f -- f' )` | Arc-cosinus d'un nombre (en radians). |
| **950** | `f2*` | `( f -- 2f )` | Multiplie un flottant par `2.0`. |
| **951** | `f2/` | `( f -- f/2 )` | Divise un flottant par `2.0`. |
| **952** | `f**2` | `( f -- f² )` | Élève un flottant au carré (`f * f`). |
| **953** | `fsinπ` | `( f -- sin(f*π) )` | Sinus normalisé par rapport à Pi (très utile pour l'audio numérique). |
| **954** | `fcosπ` | `( f -- cos(f*π) )` | Cosinus normalisé par rapport à Pi. |
| **955** | `fsincos` | `( f -- sin cos )` | Calcule simultanément le sinus et le cosinus d'un angle. |
| **956** | `fatan` | `( f -- f' )` | Arc-tangente simple en radians. |
| **957** | `fpow10` | `( f -- 10^f )` | Puissance en base 10 (`10^f`). |
| **958** | `flog10` | `( f -- log10(f) )` | Logarithme décimal (base 10). |
| **959** | `ffract` | `( f -- fract )` | Extrait la partie fractionnaire d'un nombre flottant. |
| **960** | `fmod` | `( a b -- a%b )` | Modulo flottant IEEE 754. |
| **961** | `fnan?` | `( f -- flag )` | Vérifie si le nombre correspond à l'état `NaN` (`-1` si vrai). |
| **962** | `finf?` | `( f -- flag )` | Vérifie si la valeur est infinie positive ou négative (`-1` si vrai). |
| **963** | `fz?` | `( f -- flag )` | Alias explicite de `f0=`. |
| **964** | `fmin+` | `( f -- f' )` | Remplace `-0.0` et les très petits nombres dénormaux par `0.0`. |
| **965** | `f>bits` | `( f -- bits )` | Extrait la représentation binaire brute 64 bits (`f64::to_bits`). |
| **966** | `bits>f` | `( bits -- f )` | Convertit un entier 64 bits brut en nombre flottant `f64`. |
| **967** | `vec2+` | `( ax ay bx by -- cx cy )`| Additionne deux vecteurs 2D flottants `(ax+bx, ay+by)`. |
| **968** | `vec2.` | `( x y -- len )` | Calcule la norme (longueur) d'un vecteur 2D via l'hypoténuse. |
| **969** | `vec2*` | `( x y s -- x' y' )` | Multiplie un vecteur 2D par un scalaire flottant `s`. |
| **971** | `mat2:identity`| `( addr -- )` | Écrit une matrice de transformation 2x2 identité à l'adresse spécifiée. |
| **972** | `fclamp` | `( f lo hi -- f' )` | Restreint un nombre flottant à l'intervalle `[lo, hi]`. |
| **973** | `flerp` | `( a b t -- res )` | Interpolation linéaire flottante `a + (b - a) * t`. |
| **974** | `fsmooth` | `( t -- res )` | Courbe de lissage cubique Smoothstep (`3t² - 2t³`). |
| **975** | `fdeg>rad`| `( deg -- rad )` | Convertit un angle de degrés vers les radians. |
| **976** | `frad>deg`| `( rad -- deg )` | Convertit un angle de radians vers les degrés. |
| **977** | `frand` | `( -- f )` | Génère un flottant aléatoire uniformément distribué dans `[0.0, 1.0)`. |
| **978** | `frand2` | `( lo hi -- f )` | Génère un flottant aléatoire dans l'intervalle donné `[lo, hi)`. |
| **979** | `fpi2` | `( -- pi/2 )` | Constante mathématique Pi/2 (`1.5707963267...`). |

---

## 23. Groupe 22 : Audio HDA & Streaming PCM (189..195, 1000..1022)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **189** | `hda-init` | `( -- ok? )` | Initialise le contrôleur Intel HD Audio et ses codecs associés. |
| **190** | `hda-play` | `( addr len rate -- ok? )`| Charge et lit un flux audio PCM en mémoire au taux d'échantillonnage spécifié. |
| **191** | `hda-stop` | `( -- )` | Stoppe immédiatement la lecture audio HDA en cours. |
| **192** | `hda-volume` | `( vol -- )` | Change le volume global de la sortie HDA (valeur entière 0 à 100). |
| **193** | `hda-info` | `( -- )` | Affiche sur le terminal le modèle et l'état des codecs HDA identifiés. |
| **194** | `hda-beep` | `( freq ms -- )` | Génère et joue un son via le générateur de tonalités HDA. |
| **195** | `hda-status` | `( -- playing? )`| Vérifie si un flux audio est en cours de lecture sur la carte son HDA. |
| **1000**| `audio:format` | `( rate ch bits -- ok? )`| Configure le format du tampon PCM (ex: 44100 Hz, 2 canaux, 16 bits). |
| **1001**| `audio:write` | `( addr len -- n )` | Envoie un bloc d'octets PCM dans la mémoire tampon (ring buffer) de lecture. |
| **1002**| `audio:read` | `( addr max -- 0 )` | Lecture micro/entrée (indisponible sur ce contrôleur, renvoie 0). |
| **1003**| `audio:avail` | `( -- space )` | Nombre d'octets libres disponibles dans le ring buffer audio PCM. |
| **1004**| `audio:queued` | `( -- n )` | Nombre d'octets en attente de lecture par le contrôleur DMA. |
| **1005**| `audio:pause` | `( flag -- )` | Met en pause (`-1`) ou reprend (`0`) la lecture de la mémoire tampon audio. |
| **1006**| `audio:gain` | `( db -- )` | Ajuste le volume sonore en décibels (`db` = flottant IEEE 754). |
| **1010**| `wav:info` | `( a l -- ch rate bits d_a d_l )`| Analyse un en-tête WAV et renvoie canaux, fréquence, bits et emplacement des données. |
| **1011**| `wav:play` | `( addr len -- ok? )` | Parse un fichier WAV complet en mémoire et le joue en streaming de blocs. |
| **1020**| `beep:hz` | `( freq ms -- )` | Génère un signal triangulaire de synthèse et le streame pendant `ms` millisecondes. |
| **1021**| `audio:mix` | `( dst src len vol -- )`| Effectue un mixage additif avec échelle de volume de deux flux PCM 16 bits. |
| **1022**| `audio:channels`| `( n -- )` | Modifie la configuration des canaux audio (1 = mono, 2 = stéréo). |

---

## 24. Groupe 23 : IPC (Sémaphores & Atomiques) (1800..1823)

| Index | Mot | Pile `( avant -- après )` | Description |
| :---: | :--- | :--- | :--- |
| **1800**| `sem:create` | `( count -- sid )` | Crée un sémaphore de synchronisation initialisé à `count` et renvoie son identifiant. |
| **1801**| `sem:wait` | `( sid -- ok )` | Attend et acquiert un sémaphore (bloquant avec timeout et préemption, `-1` si ok). |
| **1802**| `sem:post` | `( sid -- ok )` | Libère un sémaphore et réveille d'éventuels processus en attente. |
| **1803**| `sem:destroy`| `( sid -- ok )` | Supprime un sémaphore du système d'exploitation. |
| **1822**| `atomic:add` | `( addr n -- old )` | Exécute une opération atomique `fetch_add` 8 bits en mémoire (soumis à la sandbox). |
| **1823**| `atomic:cas` | `( addr old new -- ok )`| Compare-And-Swap atomique 8 bits sur une adresse mémoire (`-1` si succès). |

---

## 25. Exemples d'utilisation

### 🔹 1. Déclaration de variables locales `{ ... }` et calcul de la distance 2D
```forth
: distance-euclidienne { x1 y1 x2 y2 -- dist }
  x2 x1 - dup *
  y2 y1 - dup * +
  s>f fsqrt f>s
;
```

### 🔹 2. Application GUI avec le Window Manager
```forth
: au-clic-bouton ( -- )
  ." Bouton cliqué !" cr
  1000 200 beep:hz
;

: application-demo ( -- )
  init-gfx init-window
  50 50 300 200 s" Ma Fenêtre" 0 win:create value ma-fen
  ma-fen win:show
  
  \ Création d'un bouton interactif qui appelle 'au-clic-bouton'
  20 80 120 36 button: "Cliquer ici" au-clic-bouton
;
```

### 🔹 3. Scanner et afficher la liste des périphériques PCI
```forth
: lister-pci ( -- )
  pci:list value count
  ." Périphériques PCI détectés : " count . cr
  count 0 ?do
    i pci:dev { bus dev fn vend dev_id cls sub }
    ."  [" i . ." ] Bus " bus . ." Dev " dev . 
    ."  -> VID: 0x" vend hex . decimal
    ."  PID: 0x" dev_id hex . decimal cr
  loop
;
```

### 🔹 4. Tâche de fond préemptive avec sémaphore IPC
```forth
1 sem:create value mon-sem

: tache-fond ( -- )
  begin
    mon-sem sem:wait drop
    ." [Tâche de fond] Section critique..." cr
    100 sleep
    mon-sem sem:post drop
    500 sleep
  again
;

: demarrer-worker ( -- )
  s" tache-fond" proc-create ." Worker lancé, PID = " . cr
;
```

### 🔹 5. Lecture d'une page Web via HTTP et la pile réseau
```forth
: tester-internet ( -- )
  net:init if
    ." Réseau connecté. IP = "
    net:ip@ { a b c d } a . ." ." b . ." ." c . ." ." d . cr
    
    ." Requête HTTP vers example.com..." cr
    s" example.com" s" /index.html" net:http-get { addr len status }
    status 200 = if
      ." Succès (200 OK) ! Contenu reçu : " len . ." octets" cr
    else
      ." Échec HTTP code : " status . cr
    then
  else
    ." Impossible d'initialiser le réseau." cr
  then
;
```

---
*Développé pour Epona OS — Le système d'exploitation bare-metal piloté en Forth et Rust.*
```