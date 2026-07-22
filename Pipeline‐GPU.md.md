# 🎨 Pipeline graphique GPU — Epona OS

Le pipeline graphique d’Epona OS est un moteur **vectoriel GPU**, minimaliste, ultra‑rapide, conçu pour afficher des dashboards éducatifs, industriels et système avec une latence < 1 ms.  
Il remplace les piles graphiques lourdes (X11, Wayland, OpenGL) par un pipeline moderne, cohérent, et parfaitement intégré au noyau Rust et au langage Forth.

Ce document décrit l’architecture du pipeline, ses primitives, ses buffers, son fonctionnement interne et ses usages.

---

# 🧩 1. Philosophie du pipeline graphique

Le pipeline GPU d’Epona repose sur trois principes :

1. **Vectoriel** : tout est dessiné en primitives géométriques.  
2. **Temps réel** : rafraîchissement constant, latence minimale.  
3. **Agentique** : chaque dashboard est un agent isolé.

> *Le pipeline graphique d’Epona n’est pas un système de fenêtres : c’est un cockpit vectoriel.*

---

# 🎛️ 2. Architecture générale

Le pipeline se compose de :

- **Framebuffer GPU** (mode EFI ou natif)  
- **Compositor vectoriel**  
- **Primitives GPU** (`draw:*`)  
- **Buffers de rendu**  
- **Scheduler graphique**  
- **Agents graphiques** (dashboards)

### Flux général
1. L’agent Forth envoie des primitives (`draw:rect`, `draw:text`, etc.)  
2. Le compositor vectoriel les transforme en commandes GPU  
3. Le GPU dessine dans le framebuffer  
4. Le scheduler rafraîchit l’écran  
5. Le dashboard apparaît instantanément

---

# 🧱 3. Buffers graphiques

Epona utilise plusieurs buffers :

### Framebuffer principal
- Résolution native EFI (ex : 1920×1080)  
- Format : BGRA ou RGBA  
- Accès direct GPU

### Command buffer
- Liste des primitives vectorielles  
- Tri par profondeur (z‑order)  
- Optimisation des batches

### Text buffer
- Glyphes vectoriels  
- Mise en cache des textes  
- Rendu subpixel

### Graph buffer
- Courbes CPU / réseau / NVMe  
- Interpolation vectorielle  
- Anti‑aliasing GPU

---

# 🧬 4. Primitives vectorielles

Les primitives sont écrites en Forth et compilées JIT.

## Rectangles
```
x y w h draw:rect
```

## Texte
```
"Hello" x y draw:text
```

## Graphiques
```
data draw:graph
```

## Ombres
```
x y w h blur draw:shadow
```

## Clipping
```
x y w h draw:clip
```

## Béziers
```
x1 y1 x2 y2 x3 y3 draw:bezier
```

---

# ⚡ 5. Scheduler graphique

Le scheduler graphique :

- rafraîchit les dashboards  
- synchronise les agents  
- optimise les batches GPU  
- garantit une latence < 1 ms  
- évite les surcharges CPU

### Fonctionnement
- Tick graphique (ex : 120 Hz)  
- Collecte des primitives  
- Tri + batching  
- Envoi GPU  
- Flip framebuffer

---

# 🧠 6. Dashboards vectoriels

Le pipeline GPU est utilisé pour :

### Dashboards éducatifs
- CPU Explorer  
- Memory Map  
- Interrupt Monitor  
- PCIe Topology  
- NVMe Inspector  
- Network Analyzer

### Dashboards industriels
- CAN bus  
- Modbus  
- IO embarqué  
- CNC / robotique  
- Vision industrielle

### Dashboards IA
- bounding boxes  
- heatmaps  
- trajectoires  
- analyse vidéo

---

# 🖥️ 7. Mode bureau vectoriel

Le bureau d’Epona OS est entièrement vectoriel :

- fenêtres vectorielles  
- ombres GPU  
- animations fluides  
- workspace multi‑dashboards  
- typographie monospaced vectorielle  
- design cockpit industriel

---

# 🛡️ 8. Sécurité du pipeline

Le pipeline graphique est :

- **sandboxé**  
- **isolé par agent**  
- **sans accès direct au GPU brut**  
- **contrôlé par le noyau Rust**  
- **sans API dangereuse** (pas d’OpenGL, pas de Vulkan)

Impossible pour un dashboard de casser le système.

---

# 🧭 9. Bonnes pratiques Forth

- Minimiser les primitives par frame  
- Grouper les dessins dans un agent  
- Utiliser `draw:clip` pour limiter le rendu  
- Préférer les graphes vectoriels aux images raster  
- Utiliser le cache de texte pour les labels fréquents  
- Éviter les boucles Forth dans le tick graphique

---

# 📚 10. Exemples complets

## Dashboard CPU minimal
```
"CPU" 20 20 draw:text
reg:read rax 40 60 draw:text
cpu:freq draw:graph
```

## Dashboard mémoire
```
page:dump draw:heatmap
```

## Dashboard NVMe
```
nvme:read-latency draw:graph
```

## Dashboard industriel
```
gpio:get 10 10 draw:text
adc:read draw:graph
```

---

# 🔗 Pages liées

- [Architecture du système](System-Architecture.md)  
- [Langage Forth](Langage-Forth.md)  
- [Dashboards éducatifs](Dashboards.md)  
- [Industrie & embarqué](Industrie.md)

---

Fin de la page **Pipeline-GPU.md**.
```
