# 🖼️ Classification d’images : Enfant / Adulte / Personne âgée

## 📌 Présentation du projet

Ce projet consiste à développer un pipeline complet de Data Science pour la classification d’images. L'objectif est de prédire la catégorie d'âge d'une personne présente dans une image selon trois classes :

- **Enfant**
- **Adulte**
- **Personne âgée**

Le projet utilise des techniques de traitement d'images et des algorithmes classiques de Machine Learning afin d'extraire les caractéristiques visuelles et de comparer les performances de plusieurs modèles.

## 🎯 Objectifs

- Charger et exploiter un dataset annoté au format COCO.
- Lire les annotations et identifier les catégories.
- Prétraiter les images et recadrer les personnes.
- Extraire les caractéristiques visuelles avec HOG et les histogrammes de couleurs.
- Réduire la dimension des données avec l'ACP (PCA).
- Entraîner et comparer trois modèles de Machine Learning.
- Évaluer les performances à l'aide de métriques de classification.

## 📂 Dataset

**Nom :** `Child-Adult-Elderly.v2i.coco`

**Source :** [Child/Adult/Elderly Dataset – Roboflow Universe](https://universe.roboflow.com/kpz2/child-adult-elderly)

**Format utilisé :** COCO JSON

**Classes :**
- Child
- Adult
- Elderly

Le dataset contient des images et des annotations sous forme de boîtes englobantes (*Bounding Boxes*).

Pour télécharger le dataset, accéder à la page Roboflow, sélectionner la version disponible et choisir le format **COCO JSON**.

**Important :** le dataset n'est pas téléchargé automatiquement. Il doit être importé manuellement dans Google Colab.

## ⚙️ Technologies utilisées

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Scikit-image

## 🔬 Méthodologie

Le projet suit les étapes suivantes :

### 1. Chargement des données
Lecture des annotations COCO et récupération des informations relatives aux images et aux catégories.

### 2. Prétraitement des images
- Recadrage des personnes à partir des Bounding Boxes.
- Redimensionnement des images en 128 × 128 pixels.
- Normalisation des valeurs des pixels entre 0 et 1.

### 3. Extraction des caractéristiques
- **HOG (Histogram of Oriented Gradients)** : extraction des informations relatives aux contours et aux orientations des gradients.
- **Histogrammes de couleurs** : représentation de la distribution des couleurs dans les images.

### 4. Séparation des données
Découpage stratifié des données :
- 70 % pour l'entraînement.
- 15 % pour la validation.
- 15 % pour le test.

### 5. Réduction de dimension
Utilisation de la standardisation et de l'Analyse en Composantes Principales (ACP/PCA).

### 6. Modélisation
Trois algorithmes sont étudiés :

- **K-Nearest Neighbors (KNN)**
- **Decision Tree (Arbre de décision)**
- **Gaussian Naive Bayes**

Les hyperparamètres sont sélectionnés à partir des performances obtenues sur le jeu de validation.

### 7. Évaluation et comparaison
Les modèles sont évalués à l'aide de :
- Accuracy (exactitude).
- Precision (précision).
- Recall (rappel).
- F1-score.
- Matrices de confusion.

Une comparaison finale permet d'identifier le modèle présentant les meilleures performances sur le jeu de test.

## 🚀 Exécution du projet

Le projet est réalisé avec **Google Colab**.

1. Ouvrir le notebook `Projet_Classification_Images_VERSION_FINALE.ipynb` dans Google Colab.
2. Télécharger le dataset depuis le lien Roboflow indiqué ci-dessus.
3. Importer manuellement le fichier ZIP du dataset depuis le panneau **Fichiers** de Colab.
4. Vérifier que le nom du dataset est correct.
5. Exécuter les cellules du notebook dans l'ordre, de haut en bas.
6. Consulter les résultats, les matrices de confusion et la comparaison des modèles.





École Supérieure d'Économie Numérique — Université de la Manouba

**Année universitaire : 2026–2027**
