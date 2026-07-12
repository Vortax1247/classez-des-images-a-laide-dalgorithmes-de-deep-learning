Classification de races de chiens (Deep Learning)

Algorithme de classification d'images par CNN, comparant un réseau entraîné from scratch et plusieurs approches de Transfer Learning, pour prédire la race d'un chien à partir d'une photo.

🔗 Repo : github.com/Vortax1247/Classez-des-images-deep-learning

Contexte

Une association de protection animale accumule depuis plusieurs années des photos de chiens pensionnaires, sans avoir le temps de les indexer par race. L'objectif est de développer un algorithme capable de reconnaître automatiquement la race d'un chien sur une photo, pour accélérer ce travail d'indexation.

Données


Source : Stanford Dogs Dataset
Cible : classification multi-classe par race de chien


Méthodologie


Prétraitement des images — redimensionnement, techniques de preprocessing spécifiques aux images (whitening, equalization).
Data Augmentation — mirroring, cropping, et autres transformations pour enrichir le jeu d'entraînement et limiter le sur-apprentissage.
Deux approches de modélisation comparées (temps de traitement et performance) :

CNN construit from scratch, en s'inspirant d'architectures existantes, avec optimisation des hyperparamètres (couches, compilation, exécution).
Transfer Learning, en comparant plusieurs réseaux pré-entraînés sur ImageNet : ResNet50, MobileNet, EfficientNetB0 — réentraînement des dernières couches pour prédire les races cibles.



Fine-tuning — sur le modèle EfficientNet retenu : entraînement de toutes les couches avec un RandomSearch sur les hyperparamètres, puis application de la Data Augmentation sur le modèle final.


Résultats

Comparaison des architectures de Transfer Learning (accuracy et loss, train vs validation) :

ModèleComportement observéResNet50Bon accuracy train/validation, mais loss élevée et proche entre train et validationEfficientNetB0Meilleur accuracy des trois, loss train très faible mais nette remontée en validation (signe de sur-apprentissage avant fine-tuning)MobileNetAccuracy proche d'EfficientNet, mais loss en validation la plus élevée des trois

Fine-tuning (réentraînement de toutes les couches d'EfficientNet + RandomSearch) : réduction du sur-apprentissage par rapport au Transfer Learning simple, mais accuracy encore limitée (~0.30 en validation) à ce stade.

Modèle final retenu : EfficientNetB0 + Data Augmentation, qui donne les meilleurs résultats globaux :

MétriqueValeurval_accuracy0.8741val_loss0.4488

La Data Augmentation a permis un gain de performance net par rapport au Transfer Learning simple et au fine-tuning seul, en réduisant l'écart entre les courbes d'entraînement et de validation.

Structure du repo

├── Hummel_Adrien_1_notebook_062023.ipynb        # notebook d'expérimentation (non nettoyé)
├── Hummel_Adrien_2_programme_062023.ipynb        # programme : image en entrée → race prédite en sortie
├── Hummel_Adrien_3_présentation_062023.pptx      # support de soutenance
├── test.jpg                                       # image d'exemple pour tester le programme
└── README.md

Lancer le projet

bashgit clone https://github.com/Vortax1247/Classez-des-images-deep-learning.git
cd Classez-des-images-deep-learning
pip install -r requirements.txt
jupyter notebook Hummel_Adrien_2_programme_062023.ipynb

Pistes d'amélioration


pousser davantage le fine-tuning (learning rate très faible, plus d'epochs) pour améliorer le modèle avant Data Augmentation
tester des architectures plus récentes (EfficientNetV2, ViT)
déployer le modèle final via une API légère (FastAPI, BentoML) pour une utilisation directe par l'association
