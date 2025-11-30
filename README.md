# 👕 Fashion MNIST – CNN & DNN Project

Ce mini-projet a été réalisé dans le cadre du **module Apprentissage Automatique (M1 I2L)**. Il présente l'application et la comparaison de deux architectures de **Deep Learning** (CNN et DNN) sur le jeu de données **Fashion MNIST** pour la classification d'images de vêtements.

---

## 📌 Contenu du Projet

L'objectif principal était de développer et d'analyser l'efficacité des réseaux neuronaux profonds sur des données d'images (convolution) et des données tabulaires (densément connectées) issues du même jeu de données.

### 1. Modèles Développés
* **CNN (Convolutional Neural Network) :** Modèle conçu pour la classification directe des images de vêtements (données brutes 2D).
* **DNN (Deep Neural Network) :** Modèle développé à partir des données tabulaires (les pixels de l'image sont d'abord **aplatis** en vecteurs 1D).

### 2. Analyse et Visualisation
* Visualisation claire des courbes **Accuracy** et **Loss** pour l'entraînement et la validation.
* Affichage des images correctement et incorrectement classées pour une **analyse des erreurs de prédiction**.

---

## 🧠 Pourquoi Fashion MNIST ?

Ce jeu de données est idéal pour un projet d'introduction/intermédiaire en Deep Learning, car il permet d'étudier plusieurs concepts clés :

| Concept | Modèle | Objectif Démontré |
| :--- | :--- | :--- |
| **Extraction de Caractéristiques** | CNN | Maîtrise des opérations de **convolution** et de **pooling**. |
| **Préparation de Données** | DNN | Savoir préparer des données images (aplatissement/normalisation) pour les réseaux denses. |
| **Analyse de Performance** | CNN / DNN | Évaluation des métriques clés (accuracy, loss) et **analyse des erreurs** (confusion). |
| **Régularisation** | CNN / DNN | Utilisation de techniques comme **Dropout** et **BatchNorm** pour améliorer la généralisation. |

---

## 🚀 Résultats Principaux et Analyse des Performances

Les résultats confirment la supériorité des réseaux convolutifs pour l'extraction de caractéristiques spatiales, en accord avec la littérature scientifique :

| Modèle | Accuracy sur Test | Performance |
| :--- | :--- | :--- |
| **CNN (Convolutionnel)** | **~91%** | Meilleure capacité à saisir les motifs locaux. |
| **DNN (Dense)** | **[Insérer le résultat de votre DNN ici]** | Performance satisfaisante, mais inférieure aux modèles convolutifs. |

* **Visualisation des Erreurs :** L'analyse des erreurs met en évidence les prédictions difficiles (ex: confusion fréquente entre les classes "T-shirt/Top" et "Pull/Sweater").
* **Généralisation :** Les modèles présentent une bonne généralisation sur l'ensemble de test, un résultat attribué principalement à l'implémentation de couches de **Dropout** et de **Batch Normalization** qui préviennent l'overfitting.
---

