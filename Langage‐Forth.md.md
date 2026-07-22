Voici **Langage-Forth.md**, la page du wiki dédiée au Forth système d’Epona OS.  


---

```markdown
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

# 🔗 Pages liées

- [Architecture du système](System-Architecture.md)  
- [Cours interactif x86](Cours-x86.md)  
- [Dashboards éducatifs](Dashboards.md)  
- [Industrie & embarqué](Industrie.md)

---

Fin de la page **Langage-Forth.md**.
```

---