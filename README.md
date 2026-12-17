# Modelisation Multi-Echelles de la Dynamique des Spins : Integration Deterministe, Processus Stochastiques & Analyse Spectrale

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Mathématiques-013243?logo=numpy)
![SciPy](https://img.shields.io/badge/SciPy-Traitement_du_Signal-8CAAE6?logo=scipy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation_3D-11557c)

## 📌 Contexte Académique
Ce dépôt abrite le projet développé dans le cadre du module de **Physique Computationnelle** du Master *Matière et Rayonnement* (Université Mohammed V de Rabat) 

L'objectif de cette étude est de démontrer comment les méthodes numériques fondamentales permettent de relier le comportement microscopique et stochastique de la matière à l'émergence d'un signal macroscopique exploitable (comme en imagerie médicale), les algorithmes sont implémentés manuellement ("from scratch") pour illustrer la maîtrise des concepts mathématiques...,

---

## 🔬 Les 4 Simulations Computationnelles

Le carnet Jupyter central (`dynamiq-Spins.ipynb`) est divisé en 4 parties progressives, illustrant chacune un paradigme spécifique de la modélisation numérique.

### 1. Analyse Numérique : Les Équations de Bloch
Résolution du système différentiel continu décrivant l'évolution macroscopique de l'aimantation via des intégrateurs standards (Euler-Cromer, Euler-Richardson, Runge-Kutta 4).

**Le "Crash Test" de Stabilité :**  
L'application d'un champ radiofréquence oscillant révèle les limites de la méthode d'Euler-Cromer (oscillations instables) face à la stabilité d'Euler-Richardson (Ordre 2) sur la conservation de la norme.
> *Aperçu de la stabilité numérique sous champ RF :*
> 
> ![Crash Test](assets/crash_test.png)

**Trajectoire 3D (Relaxation $T_1$ et $T_2$) :**  
Utilisation de la méthode de Runge-Kutta (Ordre 4) pour simuler la trajectoire tridimensionnelle réaliste d'un spin : basculement sous impulsion et retour en spirale vers l'équilibre thermique.
> *Évolution tridimensionnelle de l'aimantation :*
> 
> ![Trajectoire 3D](assets/trajectoire_3d.png)

### 2. Physique Statistique : Approche Stochastique (Monte Carlo)
Plutôt que d'imposer une équation continue, cette simulation modélise un ensemble de **10 000 particules indépendantes**. L'agitation thermique est introduite sous forme de probabilité de basculement.
La moyenne statistique de ces événements aléatoires reconstitue fidèlement la courbe d'émergence macroscopique.
> *Simulation de Monte Carlo face à la théorie :*
> 
> ![Monte Carlo](assets/monte_carlo.png)

### 3. Dynamique de Phase : Réversibilité Temporelle
Modélisation d'un système à N-corps soumis à un champ magnétique inhomogène. L'intégration est optimisée sur la seule variable de phase $\phi$.
La simulation reproduit l'expérience de la séquence de Hahn : l'application d'une impulsion à $180^\circ$ resynchronise le système entropique pour former un **Écho de Spin**.
> *L'Écho de Spin (Séquence de Hahn) :*
> 
> ![Echo Spin](assets/echo_spin.png)

### 4. Traitement du Signal : Base de l'Imagerie Médicale
Application d'un gradient de champ magnétique corrélant la fréquence de résonance à la position spatiale. Le signal global est une onde d'interférence complexe (Domaine Temporel).
L'algorithme de **Transformée de Fourier Rapide (FFT)** extrait l'information spatiale pour localiser les sources du signal (Domaine Spatial / IRM 1D).
> *Reconstruction Spatiale par FFT :*
> 
> ![Reconstruction FFT](assets/reconstruction_fft.png)

---

## 🚀 Installation et Exécution

Pour explorer ces modèles physiques localement :

1. **Cloner ce dépôt :**
   ```bash
   git clone [https://github.com/QaaS-Tariiq/Quantum-Precession.git](https://github.com/QaaS-Tariiq/Quantum-Precession.git)
   cd Quantum-Precession