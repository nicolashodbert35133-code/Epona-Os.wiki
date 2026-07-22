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
