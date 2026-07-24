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
