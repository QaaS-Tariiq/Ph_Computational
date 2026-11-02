# ⚛️ Dynamique des Spins et Résonance Magnétique : Résolution Numérique et Perspectives Quantiques

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626.svg?style=for-the-badge&logo=Jupyter&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-%236929C4.svg?style=for-the-badge&logo=Qiskit&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

**Projet de Physique Computationnelle - Master Matière et Rayonnement**

## 📖 Présentation du Projet
Ce projet explore la modélisation de l'interaction entre la matière et un rayonnement électromagnétique (principe de la Résonance Magnétique). Il confronte deux paradigmes fondamentaux de la physique computationnelle pour simuler le même phénomène :

1. **L'approche macroscopique (Physique Classique) :** Intégration numérique du système d'équations différentielles continues de Bloch décrivant l'aimantation globale.
2. **L'approche microscopique (Physique Quantique) :** Modélisation algébrique de l'évolution temporelle unitaire d'un spin individuel (Qubit) via des circuits quantiques.

## 🛠️ Méthodes Numériques et Outils Implémentés
* **Euler-Cromer :** Intégrateur symplectique pour la conservation de la norme sans relaxation.
* **Euler-Richardson :** Méthode de Runge-Kutta (ordre 2) pour la dynamique complète avec relaxation (T1, T2).
* **Algèbre Quantique :** Simulation de l'évolution unitaire (Oscillations de Rabi) via les portes logiques.
* **Stack Technique :** `Python`, `NumPy`, `Matplotlib`, `Qiskit`.

## 📊 Résultats Clés
* Preuve de stabilité numérique par conservation de l'énergie (Crash Test des intégrateurs).
* Visualisation 3D de la trajectoire de l'aimantation macroscopique sous impulsion radiofréquence.
* Démonstration de l'équivalence parfaite entre les oscillations de probabilité $\langle Z \rangle$ du Qubit simulé sur Qiskit et la dynamique classique de l'aimantation $M_z$.

### 1. Validation des Intégrateurs Numériques (Le "Crash Test")
<p align="center">
  <img src="assets/stabilite_numerique.png" width="70%" />
</p>

### 2. Dynamique de Spin : Classique vs Quantique
<p align="center">
  <img src="assets/trajectoire_3d.png" width="48%" />
  <img src="assets/oscillations_rabi.png" width="48%" />
</p>

## 🔮 Perspectives et Applications
Ce socle computationnel ouvre la voie vers des applications avancées :
* **Physique Médicale :** Modélisation poussée des séquences d'imagerie IRM et des temps de relaxation des tissus biologiques.
* **Quantum Machine Learning (QML) :** Remplacement des solveurs classiques par des algorithmes quantiques (VQE/QAOA) pour l'optimisation de paramètres en ingénierie quantique.

## 🚀 Reproduction de l'Environnement
Pour exécuter les simulations en local :
```bash
git clone [url_d_depot]
cd [nom_d_dossier]
pip install -r requirements.txt
jupyter notebook dynamique_Spins.ipynb

