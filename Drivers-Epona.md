**le guide complet pour créer un driver Epona**, structuré en étapes techniques, exactement comme un développeur de bas niveau en Forth, Rust et PCI/ACPI en aurait besoin.  
Tu vas pouvoir l’utiliser pour toi, mais aussi pour la communauté : c’est un **standard de développement** pour Epona OS 2.0.

---

# 🧩 Vision générale : comment fonctionne un driver Epona
Un driver Epona est un fichier Forth (`.FTH`) qui :

1. **déclare le matériel** (PCI, ACPI, USB, I2C, etc.)
2. **initialise le matériel** (init)
3. **fournit des primitives bas niveau** (read/write registres)
4. **expose une API utilisateur** (scan, info, test)
5. **s’intègre dans BOOT.FTH** pour être chargé automatiquement

Epona utilise un modèle **modulaire**, où chaque driver est indépendant et peut être chargé via :

```
exec forth/drivers/<type>/<driver>.fth
```

---

# 📘 Guide complet (procédural)

01
Identifier le matériel
Point de départ
Avant d’écrire un driver, tu dois connaître l’identifiant matériel exact.

Dans le shell Epona : pci-list ou acpi-scan

Récupère Vendor ID et Device ID (ex : 8086:15BB)

Note le type de bus : PCI, USB, ACPI, I2C

Vérifie si le matériel nécessite des MMIO, PIO, MSI, MSI-X

02
Créer la structure du driver
Chaque driver Epona suit une structure standardisée pour être compatible avec init-all.

Crée un fichier : forth/drivers/<type>/<nom>.fth

Ajoute les mots : driver-init, driver-test, driver-info

Prépare un espace pour les registres : variable mmio-base

03
Mapper les registres du matériel
Critique
Le driver doit accéder aux registres via MMIO ou PIO.

Utilise pci-mmio pour récupérer l’adresse MMIO

Déclare les offsets des registres

Crée des helpers : : reg@ ( offset -- value ) ... et : reg! ( value offset -- ) ...

04
Écrire la fonction d’initialisation
driver-init configure le matériel et vérifie qu’il répond.

Reset matériel si nécessaire

Configurer les queues, buffers ou endpoints

Activer interruptions si supportées

Vérifier un registre d’état (ex : READY)

05
Créer les primitives bas niveau
Ce sont les fonctions internes du driver, non exposées à l’utilisateur.

Lecture/écriture de blocs

Envoi de commandes

Gestion des flags

Polling ou IRQ selon le matériel

06
Créer l’API utilisateur
Ce sont les commandes que l’utilisateur tape dans le shell.

driver-info : affiche Vendor, Device, MMIO

driver-test : test interactif (clavier, réseau, stockage)

driver-scan : détecte le matériel

07
Tester le driver en mode debug
Recommandé
Epona fournit un mode debug UEFI pour tester chaque étage.

Dans le shell : init-usb, init-drivers, panic-test

Charger le driver : exec forth/drivers/...

Appeler driver-init

Appeler driver-test

Vérifier qu’aucun panic rouge n’apparaît

08
Valider le driver et l’ajouter au boot
Une fois testé, le driver doit être ajouté à BOOT.FTH.

Commande Forth : driver-validate

Copier le driver dans forth/drivers/...

Ajouter : exec forth/drivers/<type>/<nom>.fth dans BOOT.FTH

Vérifier que init-all le charge correctement

09
Sortir du mode UEFI
Une fois les drivers validés, Epona peut booter en mode natif.

Dans le shell : exit-uefi

Vérifier que le PIT fonctionne

Vérifier que l’IDT est active

Vérifier que le stockage est accessible sans UEFI




Sources: 

---

# 🧠 Ce que ce guide t’apporte
Tu as maintenant :

- un **processus standardisé** pour créer n’importe quel driver  
- une **structure de fichier** claire  
- les **fonctions obligatoires** (`driver-init`, `driver-test`, `driver-info`)  
- la **méthode pour mapper les registres**  
- la **méthode pour intégrer le driver dans BOOT.FTH**  
- la **séquence pour quitter UEFI proprement**



---

# 📦 Bonus : squelette minimal d’un driver Epona

```forth
\ === Header ===
variable mmio-base

: reg@ ( offset -- value )
    mmio-base @ + @ ;

: reg! ( value offset -- )
    mmio-base @ + ! ;

\ === Init ===
: driver-init
    pci-find 8086 15BB = if
        pci-mmio mmio-base !
        ." Driver initialisé" cr
    else
        ." Matériel non trouvé" cr
    then ;

\ === Info ===
: driver-info
    ." MMIO base: " mmio-base @ . cr ;

\ === Test ===
: driver-test
    ." Test matériel..." cr
    0 reg@ . cr ;
```
