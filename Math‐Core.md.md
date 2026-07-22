# 📐 Math-Core — Module mathématique complet d’Epona OS

Math‑Core est le module scientifique d’Epona OS.  
Il fournit un ensemble cohérent de **primitives mathématiques**, **structures de calcul**, **agents spécialisés**, et **dashboards vectoriels** pour la recherche, l’ingénierie, la physique, le traitement du signal et l’analyse numérique.

Math‑Core est entièrement **local**, **déterministe**, **sans IA**, et s’exécute dans des **agents sandboxés** pour garantir sécurité et reproductibilité.

---

# 🧩 1. Vision du module Math-Core

Math‑Core vise à offrir :

- un environnement de calcul scientifique minimaliste,  
- un langage Forth étendu pour les mathématiques,  
- des primitives optimisées bare‑metal,  
- des dashboards vectoriels pour visualiser les données,  
- des agents spécialisés pour la physique, les signaux, les matrices, les statistiques.

> *Un module pour calculer, explorer, visualiser — sans cloud, sans IA, sans dépendances externes.*

---

# 🧠 2. Architecture générale

Math‑Core repose sur trois couches :

### 1. **Primitives mathématiques Forth**
Arithmétique, analyse, matrices, statistiques, signaux.

### 2. **Agents scientifiques**
Modules isolés pour :
- calcul numérique  
- traitement du signal  
- physique computationnelle  
- statistiques  
- visualisation scientifique

### 3. **Dashboards vectoriels GPU**
Graphes, surfaces, spectrogrammes, heatmaps, champs vectoriels.

---

# 🔧 3. Primitives mathématiques Forth

## Arithmétique
- `math:add` — addition  
- `math:sub` — soustraction  
- `math:mul` — multiplication  
- `math:div` — division  
- `math:pow` — puissance  
- `math:sqrt` — racine

## Analyse
- `math:derivative` — dérivée numérique  
- `math:integral` — intégrale numérique  
- `math:solve` — résolution d’équations simples  
- `math:limit` — limite numérique

## Statistiques
- `math:mean` — moyenne  
- `math:var` — variance  
- `math:std` — écart‑type  
- `math:cov` — covariance  
- `math:regress` — régression linéaire

## Matrices
- `mat:add` — addition  
- `mat:mul` — multiplication  
- `mat:transpose` — transposition  
- `mat:inv` — inversion (2×2, 3×3, 4×4)  
- `mat:det` — déterminant

## Signaux
- `fft:compute` — FFT  
- `fft:graph` — spectre  
- `signal:filter` — filtre numérique  
- `signal:power` — puissance du signal  
- `signal:peak` — détection de pics

---

# 🎛️ 4. Agents Math-Core

## Agent *Math‑Core*
Agent principal du module mathématique.

Fonctions :
- calcul numérique  
- analyse  
- matrices  
- statistiques  
- visualisation vectorielle

## Agent *Signal‑Lab*
Spécialisé traitement du signal :
- FFT  
- spectrogrammes  
- filtres FIR/IIR  
- analyse vibration CNC

## Agent *Phys‑Sim*
Physique computationnelle :
- dynamique  
- champs scalaires  
- trajectoires  
- modélisation mécanique

## Agent *Graph‑Lab*
Visualisation scientifique :
- graphes paramétriques  
- surfaces  
- heatmaps  
- champs vectoriels

---

# 📊 5. Dashboards scientifiques

Math‑Core fournit des dashboards vectoriels GPU pour :

### Analyse mathématique
- courbes paramétriques  
- surfaces  
- champs vectoriels  
- fractales  
- heatmaps

### Statistiques
- histogrammes  
- distributions  
- régressions  
- nuages de points

### Traitement du signal
- FFT  
- spectrogrammes  
- filtres numériques  
- analyse vibration

### Physique
- trajectoires  
- dynamiques  
- champs scalaires  
- oscillateurs

---

# 🔬 6. Buffers scientifiques

Math‑Core utilise plusieurs buffers :

- **math buffer** — stockage des valeurs numériques  
- **matrix buffer** — matrices et vecteurs  
- **signal buffer** — signaux bruts  
- **fft buffer** — spectres  
- **graph buffer** — primitives vectorielles  
- **heatmap buffer** — données scalaires

---

# 🛡️ 7. Sécurité & reproductibilité

Math‑Core est :

- **sans IA**  
- **déterministe**  
- **reproductible**  
- **sandboxé**  
- **isolé mémoire**  
- **isolé IO**  
- **supervisé par le noyau Rust**

Parfait pour la recherche, les laboratoires, l’industrie.

---

# 📚 8. Exemples Forth

## Dérivée numérique
```
: f(x) x x * ;   \ f(x) = x²
f math:derivative .
```

## Intégrale numérique
```
: g(x) x sin ;   \ g(x) = sin(x)
g 0 3.14 math:integral .
```

## Matrice × vecteur
```
matA vecX mat:mul draw:heatmap
```

## FFT d’un signal
```
signal:read fft:compute draw:graph
```

## Courbe paramétrique
```
: curve t sin t cos ;
curve draw:graph
```

---

# 🔗 Pages liées

- [Agents scientifiques & mathématiques](Agents-Scientifiques.md)  
- [Signal-Lab](Signal-Lab.md)  
- [Phys-Sim](Phys-Sim.md)  
- [Graph-Lab](Graph-Lab.md)

---

Fin de la page **Math-Core.md**.
```