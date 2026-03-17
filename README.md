# Modèles discriminatifs et génératifs

Modèles discriminatifs et génératifs, avec une application au **filtrage de spams** par Naive Bayes.

## Contenu du projet

- **`discriminative-generative-models.ipynb`** - Filtre anti-spam avec Naive Bayes implémenté from scratch
- ** `ling-spam/` ** - Jeu de données d’emails (train-mails, test-mails) |

## Objectifs

- Comprendre la différence entre modèles **discriminatifs** et **génératifs**
- Implémenter un classifieur **Naive Bayes** pour la détection de spams
- Construire un dictionnaire de mots à partir des emails d’entraînement
- Extraire des features (vecteurs de fréquences de mots)
- Évaluer le modèle (accuracy, précision, rappel, F1, matrice de confusion, ROC)

## Prérequis

- Python 3
- Bibliothèques : `numpy`, `matplotlib`, `scikit-learn` (pour le prelab)

```bash
pip install numpy matplotlib scikit-learn
```

## Structure des données

Le dataset **ling-spam** est organisé ainsi :

- **train-mails/** : emails d’entraînement (702 emails : 351 ham, 351 spam)
- **test-mails/** : emails de test (260 emails : 130 ham, 130 spam)

Chaque email est un fichier texte ; le contenu utile commence à partir de la 3ᵉ ligne.

## Utilisation

1. Cloner ou télécharger le dossier du projet.
2. Lancer Jupyter :
   ```bash
   jupyter notebook
   ```
3. Ouvrir `discriminative-generative-models.ipynb` et exécuter les cellules dans l’ordre.

**Important :** adapter les chemins `train_dir` et `test_dir` dans le notebook si la structure du projet ou l’emplacement du dossier `ling-spam` change.

## Méthodes implémentées

- **Dictionnaire** : 3000 mots les plus fréquents (mots alphabétiques uniquement)
- **Features** : comptage des occurrences de chaque mot du dictionnaire dans chaque email
- **Naive Bayes** : lissage de Laplace, probabilités en log pour la stabilité numérique
- **Métriques** : TP, FP, TN, FN, accuracy, precision, recall, F1-score, courbe ROC

## Auteur

Projet réalisé dans le cadre du cours Advanced Machine Learning en ING4.
