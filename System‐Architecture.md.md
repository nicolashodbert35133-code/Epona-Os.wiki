# 🏛️ Architecture du système — Epona OS 2.0

Epona OS est un système d’exploitation **agentique**, **bare‑metal**, écrit en **Forth moderne** et reposant sur un **noyau Rust propriétaire**.  
Son architecture est conçue pour offrir un contrôle matériel total, une sécurité maximale, et une simplicité conceptuelle rare dans les OS modernes.

Ce document décrit l’architecture interne d’Epona OS : noyau, agents, mémoire, interruptions, pipeline graphique, drivers, et modèle de sécurité.

---

# 🧩 1. Vue d’ensemble

Epona OS repose sur quatre piliers :

1. **Noyau Rust agentique** (propriétaire)  
2. **Forth système** (MIT)  
3. **Pipeline graphique vectoriel GPU**  
4. **Drivers industriels + IA locale**

L’ensemble forme un OS minimaliste, cohérent, sécurisé, et capable de toucher le métal sans simulateur.

---

# 🧠 2. Noyau Rust (propriétaire)

Le noyau Rust est responsable de :

- Initialisation EFI  
- Gestion mémoire (PML4 → PT)  
- Gestion des interruptions (IDT, APIC, timers)  
- Gestion des agents (sandbox CPU / IO / mémoire)  
- Gestion PCIe / NVMe  
- Gestion réseau (TCP/IP)  
- Sécurité (boot signé, isolation)

### Caractéristiques clés
- **Propriétaire** : non modifiable, non redistribuable  
- **Sécurisé** : vérification stricte des primitives  
- **Agentique** : chaque module est isolé  
- **Minimaliste** : surface d’attaque extrêmement faible  
- **Performant** : accès direct au matériel, pas de surcouche inutile

---

# 🔧 3. Forth système (MIT)

Le Forth d’Epona est un **langage système bare‑metal**, compilé JIT, avec des primitives orthogonales.

### Rôles du Forth système
- Interface directe avec le CPU  
- Manipulation mémoire (alloc, map, dump)  
- Contrôle des interruptions  
- Accès PCIe / NVMe  
- Dessin vectoriel GPU  
- Agents éducatifs et industriels  
- Scripts système

### Primitives typiques
- `reg:read rax`  
- `page:map`  
- `idt:set`  
- `pci:list`  
- `nvme:read`  
- `draw:rect`

### Licence
- **MIT** : libre, modifiable, redistribuable

---

# 🧱 4. Architecture agentique

Epona OS est entièrement basé sur des **agents** :

- CPU Explorer  
- Memory Map  
- Interrupt Monitor  
- PCIe Topology  
- NVMe Inspector  
- Network Analyzer  
- Embedded IO Panel  
- Agents IA locale  
- Agents industriels

### Propriétés des agents
- **Isolés** (sandbox mémoire/IO/CPU)  
- **Communiquent via primitives**  
- **Ne peuvent pas casser le système**  
- **Peuvent être redémarrés individuellement**  
- **Peuvent être écrits en Forth**  

---

# 🧬 5. Gestion mémoire

Epona utilise la pagination x86‑64 standard :

- PML4  
- PDPT  
- PD  
- PT  
- Pages 4K / 2M / 1G

### Fonctionnalités
- Allocation physique (`page:alloc`)  
- Mapping virtuel → physique (`page:map`)  
- Dump mémoire (`page:dump`)  
- Isolation mémoire par agent  
- Visualisation graphique (Memory Map Dashboard)

---

# ⚡ 6. Interruptions & APIC

Epona gère les interruptions via :

- IDT (Interrupt Descriptor Table)  
- APIC local  
- Timer APIC  
- EOI (End Of Interrupt)

### Fonctionnalités
- Installation de handlers (`idt:set`)  
- Timer programmable (`apic:timer`)  
- Dashboard IRQ temps réel  
- Latence IRQ mesurable

---

# 🔌 7. PCIe & NVMe

Epona OS expose le matériel PCIe :

- Détection des périphériques  
- Lecture des BARs  
- Capabilities PCIe  
- NVMe queues (SQ/CQ)  
- Lecture de blocs NVMe

### Primitives
- `pci:list`  
- `pci:read`  
- `nvme:read`

---

# 🎨 8. Pipeline graphique vectoriel GPU

Epona utilise un pipeline vectoriel moderne :

- Rendu GPU  
- Primitives vectorielles (`draw:*`)  
- Compositing minimal  
- Dashboards temps réel  
- Latence < 1 ms

### Avantages
- Interface claire, lisible, pédagogique  
- Parfait pour dashboards CPU/mémoire/PCIe  
- Pas de raster lourd (X11, Wayland, DWM)

---

# 🔌 9. Drivers industriels

Epona OS inclut :

- CAN bus  
- Modbus  
- UART  
- SPI  
- GPIO  
- ADC  
- PWM

### Applications
- Superviseurs industriels  
- Contrôle machines  
- Microcontrôleurs  
- Automates  
- Robots

---

# 🧠 10. IA locale (GGUF)

Epona intègre une IA locale :

- Modèles GGUF  
- Agents IA multimodaux  
- Analyse audio/vidéo  
- Vision industrielle  
- Embeddings locaux

### Avantages
- Pas de cloud  
- Temps réel  
- Sécurité maximale

---

# 🛡️ 11. Sécurité

Epona OS repose sur :

- Boot EFI signé  
- Noyau Rust propriétaire  
- Sandbox agentique  
- Isolation mémoire/IO  
- Surface d’attaque minimale  
- Pas de legacy (pas de POSIX, pas de X11)

---

# 🧭 12. Philosophie de conception

Epona OS est conçu pour :

- **Apprendre** l’architecture x86 sur le métal  
- **Contrôler** le matériel en temps réel  
- **Créer** des agents puissants  
- **Sécuriser** les environnements industriels  
- **Explorer** le CPU, la mémoire, le PCIe, le NVMe  
- **Visualiser** le système comme un cockpit

> *Un OS pour comprendre, pas pour cacher.*

---

# 🔗 Pages liées

- [Langage Forth Epona](Langage-Forth.md)  
- [Cours interactif x86](Cours-x86.md)  
- [Dashboards éducatifs](Dashboards.md)  
- [Industrie & embarqué](Industrie.md)  
- [Roadmap](Roadmap.md)

---

Fin de la page **System-Architecture.md**.
