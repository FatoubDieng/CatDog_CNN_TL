# Cat vs Dog Classifier

Ce projet implémente un classifieur d'images **Chats vs Chiens** avec **PyTorch** dans un seul notebook `notebook_CNN_scratch_and_TL.ipynb`.  
Il inclut deux approches :
1. **CNN from scratch**
2. **Transfert learning avec ResNet18 pré-entraîné**

---

## Contenu du Notebook

- Chargement et transformations des données.
- Définition du modèle CNN from scratch.
- Entraînement et évaluation du CNN.
- Transfert learning avec ResNet18.
- Entraînement et évaluation du modèle TL.
- Courbes de perte et matrice de confusion.
- Sauvegarde et rechargement du modèle.

---

## Exécution

1. Charger le notebook `notebook_CNN_scratch_and_TL.ipynb`.
2. Vérifier que le chemin vers les données est correct (variable `data_dir`).
3. Exécuter toutes les cellules pour entraîner les modèles et générer les graphiques.
4. Le modèle TL est sauvegardé dans `models/best_model_tl.pth`.

---

## Environnement / Dépendances

Toutes les librairies nécessaires sont listées dans `requirements.txt`. Il suffit de les installer avant d'exécuter le notebook.

---

## Auteur

- Fatou DIENG DATA SCIENTIST



