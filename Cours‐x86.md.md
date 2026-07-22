# 🎓 Cours interactif x86 — Epona OS

Ce cours interactif permet d’apprendre **l’architecture x86‑64 directement sur le métal**, grâce au langage **Forth système** d’Epona OS et à ses **dashboards vectoriels GPU**.  
Chaque module est conçu pour être exécuté en temps réel, dans un agent sandboxé, sans simulateur.

---

# 🧩 1. Introduction

Epona OS offre un environnement unique pour l’éducation x86 :

- Accès direct aux registres CPU  
- Manipulation de la mémoire physique  
- Visualisation du pipeline d’exécution  
- Contrôle des interruptions (IDT, APIC)  
- Exploration du PCIe et du NVMe  
- Dashboards vectoriels temps réel  
- Agents Forth isolés et sûrs  

Ce cours est structuré en modules progressifs, du CPU aux périphériques.

---

# 🧠 2. Module 1 — Registres x86‑64

## Objectifs
- Comprendre les registres généraux, pointeurs, contrôle, flags.  
- Lire et modifier les registres en Forth.

## Primitives
- `reg:read rax`  
- `reg:write rax 0x1234`  
- `reg:read rip`  
- `reg:read cr3`

## Exercices
- Lire RAX, RBX, RCX  
- Afficher RIP dans un dashboard  
- Modifier RAX dans un agent sandboxé  
- Observer les flags après une opération arithmétique

---

# ⚙️ 3. Module 2 — Pipeline d’exécution

## Objectifs
- Visualiser le pipeline CPU : fetch → decode → execute.  
- Comprendre les micro‑ops et la latence.

## Primitives
- `cpu:step`  
- `cpu:trace`

## Exercices
- Exécuter un mot Forth pas à pas  
- Observer les micro‑ops générées  
- Comparer latence ADD vs MUL vs DIV

---

# 🧱 4. Module 3 — Mémoire physique & pagination

## Objectifs
- Manipuler la mémoire réelle.  
- Comprendre PML4, PDPT, PD, PT.  
- Mapper des pages virtuelles → physiques.

## Primitives
- `page:alloc`  
- `page:map`  
- `page:dump`

## Exercices
- Allouer une page  
- Mapper une page à une adresse virtuelle  
- Visualiser la table de pages  
- Modifier CR3 dans un agent isolé

---

# ⚡ 5. Module 4 — Interruptions, IDT, APIC

## Objectifs
- Comprendre les interruptions x86.  
- Installer des handlers.  
- Observer les IRQ en temps réel.

## Primitives
- `idt:set`  
- `apic:timer`

## Exercices
- Installer un handler IRQ  
- Observer les IRQ dans un dashboard  
- Mesurer la latence d’une interruption  
- Déclencher un timer APIC

---

# 🔌 6. Module 5 — PCIe

## Objectifs
- Explorer le bus PCIe réel de la machine.  
- Lire les BARs, Vendor ID, Device ID.

## Primitives
- `pci:list`  
- `pci:read`

## Exercices
- Lister les périphériques PCIe  
- Lire les BARs d’un GPU  
- Visualiser la topologie PCIe

---

# 📦 7. Module 6 — NVMe

## Objectifs
- Comprendre le fonctionnement d’un SSD NVMe.  
- Lire des blocs directement.

## Primitives
- `nvme:read`

## Exercices
- Lire un bloc NVMe brut  
- Observer la latence IO  
- Visualiser SQ/CQ dans un dashboard

---

# 🎨 8. Module 7 — GPU & pipeline vectoriel

## Objectifs
- Comprendre le pipeline graphique d’Epona.  
- Dessiner des dashboards CPU/mémoire.

## Primitives
- `draw:rect`  
- `draw:text`  
- `draw:graph`

## Exercices
- Dessiner un dashboard CPU  
- Afficher les registres en vectoriel  
- Créer une animation GPU

---

# 🧬 9. Module 8 — Mini‑kernel Forth (Synthèse)

## Objectifs
Assembler tout ce qui a été appris pour créer un mini‑OS pédagogique.

## Contenu
- Initialiser une GDT/IDT  
- Installer un timer APIC  
- Créer un scheduler minimal  
- Afficher un dashboard système complet

## Exercices
- Écrire un mini‑kernel Forth  
- Ajouter un scheduler  
- Ajouter un dashboard CPU/mémoire/IRQ

---

# 🧭 10. Philosophie du cours

Ce cours repose sur trois principes :

1. **Toucher le métal** : aucun simulateur, tout est réel.  
2. **Comprendre par l’action** : chaque concept est manipulé en Forth.  
3. **Visualiser pour apprendre** : dashboards vectoriels GPU.

Epona OS transforme l’apprentissage x86 en une expérience vivante.

---

# 🔗 Pages liées

- [Architecture du système](System-Architecture.md)  
- [Dashboards éducatifs](Dashboards.md)  
- [Industrie & embarqué](Industrie.md)  
- [Roadmap](Roadmap.md)

---

Fin de la page **Cours-x86.md**.
