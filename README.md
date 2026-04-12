# 🖼️ Deep Convolutional GAN & WGAN-GP

## 📝 Description
Ce projet est dédié à l'exploration et à l'implémentation des Réseaux Antagonistes Génératifs (GANs). Il retrace la progression depuis un DCGAN (Deep Convolutional GAN) classique sur des images en niveaux de gris (64x64), jusqu'à des architectures plus avancées et stables comme le WGAN-GP (Wasserstein GAN avec pénalité de gradient), et sa version conditionnelle permettant de contrôler ce qui est généré.

## 📂 Structure du Projet

* **`Gan grey 64x64.ipynb`** : Implémentation d'un Deep Convolutional GAN (DCGAN) de base pour générer des images en niveaux de gris avec une résolution de 64x64 pixels.
* **`WGAN-GP.ipynb`** : Évolution vers un Wasserstein GAN avec Gradient Penalty (WGAN-GP), une architecture réputée pour stabiliser l'entraînement des GANs et éviter l'effondrement de mode (mode collapse).
* **`Conditional_WGAN-GP.ipynb`** : Implémentation d'un WGAN-GP conditionnel. Le modèle utilise des labels/classes pour guider le générateur, permettant de choisir précisément la catégorie de l'image à générer.

## ⚙️ Prérequis et Installation

1. **Cloner le dépôt :**

    git clone https://github.com/Tytyaz2/Deep_Convolutional_GAN.git
    cd Deep_Convolutional_GAN

2. **Installer les dépendances :**

    pip install numpy torch torchvision matplotlib jupyter

## 🚀 Utilisation

1. **Lancez l'environnement Jupyter :**

    jupyter notebook

2. **Génération basique :** Ouvrez `Gan grey 64x64.ipynb` pour vous familiariser avec la boucle d'entraînement antagoniste classique (Générateur vs Discriminateur).
3. **Amélioration de la stabilité :** Consultez `WGAN-GP.ipynb` pour comprendre comment la distance de Wasserstein modifie la fonction de perte.
4. **Génération contrôlée :** Utilisez `Conditional_WGAN-GP.ipynb` pour entraîner un modèle capable de générer des classes spécifiques à la demande.

## 👨‍💻 Auteurs
* [@Tytyaz2](https://github.com/Tytyaz2)
* [@LoloLeRigaulO](https://github.com/LoloLeRigaulO)
