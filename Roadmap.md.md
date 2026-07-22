# 🗺️ Roadmap — Epona OS

Ce document présente la feuille de route d’Epona OS : les versions planifiées, les objectifs techniques, les évolutions du noyau, les nouveaux agents, les modules industriels, et les capacités IA/multimédia à venir.

La roadmap est vivante : elle évolue avec les besoins éducatifs, industriels et scientifiques du projet.

---

# 🚀 1. Version actuelle : **Epona OS 2.0**

### Inclus dans 2.0
- Noyau Rust agentique (propriétaire)
- Forth système (MIT)
- Pipeline graphique vectoriel GPU
- Dashboards éducatifs (CPU, mémoire, PCIe, NVMe, réseau)
- Dashboards industriels (CAN, Modbus, IO embarqué)
- Drivers industriels : UART, SPI, GPIO, ADC, PWM
- IA locale GGUF multimodale
- Codecs vidéo/audio (H.264 / H.265 / VP9 / Opus / AAC / FLAC)
- Boot EFI signé
- Sandbox mémoire/IO/CPU
- Support NVMe / USB 3.0 / TCP/IP

---

# 🎯 2. Roadmap **2.1** — “Stabilité & Industrie”

### Objectifs
- Renforcer la stabilité du noyau Rust
- Améliorer les drivers industriels
- Étendre les dashboards industriels
- Optimiser le pipeline vectoriel GPU

### Fonctionnalités prévues
- CAN FD (haute vitesse)
- Modbus avancé (mapping automatique)
- SPI haute fréquence
- GPIO + interruptions matérielles
- Dashboard CNC (axes XYZ, moteurs, encodeurs)
- Dashboard robotique (cinématique, servos)
- Profiling GPU avancé
- Optimisation du JIT Forth

### Documentation
- Guides industriels (CAN, Modbus, CNC)
- Documentation pipeline GPU

---

# 🧠 3. Roadmap **2.2** — “IA locale avancée”

### Objectifs
- Étendre les capacités IA locales
- Ajouter des agents multimodaux
- Intégrer vision industrielle avancée

### Fonctionnalités prévues
- Agents IA multimodaux (audio + vidéo + texte)
- Détection d’objets temps réel
- OCR industriel optimisé
- Analyse vidéo GPU
- Dashboards IA (heatmaps, bounding boxes)
- Modèles GGUF spécialisés industrie

### Documentation
- Guide IA locale
- Exemples IA + dashboards

---

# 🎨 4. Roadmap **2.3** — “Bureau vectoriel complet”

### Objectifs
- Finaliser le bureau vectoriel d’Epona OS
- Ajouter gestion fenêtres avancée
- Améliorer l’expérience utilisateur

### Fonctionnalités prévues
- Fenêtres vectorielles GPU redimensionnables
- Animations GPU fluides
- Gestion multi‑agents
- Workspace multi‑dashboards
- Thèmes vectoriels (clair/sombre)
- Éditeur Forth vectoriel

### Documentation
- Guide du bureau Epona
- Tutoriels dashboards

---

# 🏭 5. Roadmap **2.4** — “Industrie lourde”

### Objectifs
- Support machines industrielles complexes
- Intégration automates
- Vision industrielle + robotique

### Fonctionnalités prévues
- Protocole EtherCAT (étude)
- Protocole Profinet (étude)
- Drivers moteurs industriels
- Dashboard automates
- Dashboard robotique avancé
- Agents de supervision usine

### Documentation
- Guides machines CNC
- Guides robotique

---

# 🧬 6. Roadmap **3.0** — “Hyper‑agenticité”

### Objectifs
- Faire d’Epona OS un système entièrement agentique
- Agents autonomes, communicants, supervisés
- IA locale intégrée au système

### Fonctionnalités prévues
- Agents système auto‑supervisés
- Agents IA pour optimisation CPU/GPU
- Agents IA pour supervision industrielle
- Agents IA pour vision industrielle
- Agents IA pour dashboards intelligents
- Agents IA pour analyse mémoire/IRQ

### Documentation
- Architecture agentique 3.0
- Guide agents IA

---

# 🧭 7. Philosophie de la roadmap

La roadmap d’Epona OS suit trois axes :

1. **Éducation x86**  
   Comprendre le CPU, la mémoire, les interruptions, le PCIe, le NVMe.

2. **Industrie & embarqué**  
   Piloter des machines, robots, CNC, automates, capteurs.

3. **IA locale multimodale**  
   Vision industrielle, analyse vidéo, agents intelligents.

Epona OS avance vers un OS **agentique, vectoriel, industriel et éducatif**, capable de toucher le métal tout en restant sûr, minimaliste et cohérent.

---

# 🔗 Pages liées

- [Architecture du système](System-Architecture.md)  
- [Cours interactif x86](Cours-x86.md)  
- [Dashboards éducatifs](Dashboards.md)  
- [Industrie & embarqué](Industrie.md)

---

Fin de la page **Roadmap.md**.
