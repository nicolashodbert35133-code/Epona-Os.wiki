# 📊 Dashboards éducatifs & industriels — Epona OS

Les dashboards d’Epona OS sont des **interfaces vectorielles GPU**, interactives, temps réel, conçues pour l’éducation x86, l’analyse système, la supervision industrielle et la recherche.  
Ils sont écrits en **Forth système (MIT)** et s’exécutent dans des **agents sandboxés**, garantissant sécurité et isolation.

Chaque dashboard est un module autonome, capable de visualiser le matériel, la mémoire, les interruptions, les bus, le réseau ou les IO embarqués.

---

# 🧩 1. Philosophie des dashboards

Les dashboards d’Epona OS reposent sur trois principes :

1. **Toucher le métal** : les données proviennent directement du CPU, du PCIe, du NVMe, du réseau, etc.  
2. **Visualiser pour comprendre** : pipeline vectoriel GPU, animations fluides, latence < 1 ms.  
3. **Agents isolés** : chaque dashboard est un agent Forth indépendant, sécurisé.

Ils transforment l’architecture x86 et les systèmes industriels en **interfaces pédagogiques vivantes**.

---

# 🎛️ 2. CPU Explorer

Dashboard dédié au CPU x86‑64.

### Fonctionnalités
- Registres généraux (RAX, RBX, RCX…)  
- Registres pointeurs (RSP, RBP)  
- Registres de contrôle (CR0, CR3, CR4)  
- Flags (ZF, CF, OF…)  
- Pipeline CPU (fetch → decode → execute)  
- Fréquence CPU en temps réel

### Primitives utilisées
- `reg:read`  
- `reg:write`  
- `cpu:trace`  
- `draw:graph`  
- `draw:text`

---

# 🧱 3. Memory Map

Dashboard de visualisation de la mémoire physique et virtuelle.

### Fonctionnalités
- Carte des frames physiques  
- Table de pages (PML4 → PDPT → PD → PT)  
- Mappings virtuels → physiques  
- Heatmap RAM  
- Analyse CR3

### Primitives
- `page:alloc`  
- `page:map`  
- `page:dump`  
- `draw:rect`  
- `draw:heatmap`

---

# ⚡ 4. Interrupt Monitor

Dashboard des interruptions x86.

### Fonctionnalités
- Table IDT  
- Compteur IRQ par ligne  
- Timer APIC  
- Latence IRQ  
- Visualisation des handlers

### Primitives
- `idt:set`  
- `apic:timer`  
- `draw:graph`  
- `draw:text`

---

# 🔌 5. PCIe Topology

Dashboard d’exploration du bus PCIe.

### Fonctionnalités
- Arbre PCIe (root → bridges → devices)  
- Vendor ID / Device ID  
- BARs (Base Address Registers)  
- Capabilities PCIe  
- Débit / latence

### Primitives
- `pci:list`  
- `pci:read`  
- `draw:tree`  
- `draw:text`

---

# 📦 6. NVMe Inspector

Dashboard d’analyse NVMe.

### Fonctionnalités
- File d’envoi (SQ)  
- File de complétion (CQ)  
- Latence IO  
- Débit réel  
- Lecture de blocs

### Primitives
- `nvme:read`  
- `draw:graph`  
- `draw:text`

---

# 🎨 7. GPU Pipeline Viewer

Dashboard du pipeline graphique vectoriel.

### Fonctionnalités
- Buffers GPU  
- Primitives vectorielles  
- Compositing  
- Profiling du rendu  
- FPS / latence

### Primitives
- `draw:rect`  
- `draw:bezier`  
- `draw:shadow`  
- `draw:clip`

---

# 🌐 8. Network Analyzer

Dashboard réseau.

### Fonctionnalités
- Connexions TCP  
- Ports ouverts  
- Latence RTT  
- Débit RX/TX  
- IRQ réseau

### Primitives
- `tcp:info`  
- `udp:recv`  
- `draw:graph`

---

# 🔧 9. Embedded IO Panel

Dashboard pour l’électronique embarquée.

### Fonctionnalités
- UART RX/TX  
- SPI MOSI/MISO/CLK  
- GPIO input/output  
- ADC valeurs analogiques  
- PWM duty cycle

### Primitives
- `uart:read`  
- `spi:transfer`  
- `gpio:get`  
- `adc:read`  
- `pwm:set`

---

# 🧭 10. Intégration dans Epona OS

Les dashboards sont intégrés dans le bureau d’Epona OS :

- Fenêtres vectorielles GPU  
- Agents isolés  
- Rafraîchissement temps réel  
- Interaction Forth directe  
- Sécurité garantie par le sandbox

Ils forment un **cockpit système**, idéal pour :

- l’éducation x86  
- la recherche scientifique  
- la supervision industrielle  
- le développement bas niveau  
- l’analyse temps réel du matériel

---

# 🔗 Pages liées

- [Architecture du système](System-Architecture.md)  
- [Cours interactif x86](Cours-x86.md)  
- [Industrie & embarqué](Industrie.md)  
- [Roadmap](Roadmap.md)

---

Fin de la page **Dashboards.md**.
