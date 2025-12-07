# 🎭 Application de Reconnaissance Faciale

[![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.1.2-green.svg)](https://opencv.org/)
[![dlib](https://img.shields.io/badge/dlib-19.x-orange.svg)](http://dlib.net/)

Application de reconnaissance faciale en temps réel utilisant la webcam, développée en Python avec OpenCV et dlib.

---

## 📋 Description

Cette application permet de :
- **Détecter** les visages en temps réel via votre webcam
- **Reconnaître** les personnes à partir d'une base de données de visages
- **Afficher** le nom de la personne identifiée directement sur l'écran

Le système utilise des modèles pré-entraînés de dlib pour la détection des 68 points faciaux et l'encodage des visages en vecteurs de 128 dimensions.

---

## 🚀 Installation

### Prérequis

- Python 3.6 ou supérieur
- Une webcam fonctionnelle

### Bibliothèques requises

```bash
pip install opencv-python
pip install dlib
pip install numpy
pip install imutils
pip install pillow
```

### Modèles pré-entraînés

Les modèles suivants doivent être présents dans le dossier `pretrained_model/` :
- `shape_predictor_68_face_landmarks.dat`
- `shape_predictor_5_face_landmarks.dat`
- `dlib_face_recognition_resnet_model_v1.dat`

> 💡 Ces modèles peuvent être téléchargés sur [dlib.net](http://dlib.net/files/)

---

## 🖼️ Ajouter des visages à reconnaître

1. Placez vos photos dans le dossier `visages_connus/`
2. Nommez chaque fichier avec le nom de la personne (ex: `Jean.jpg`, `Marie.png`)
3. Le nom du fichier (sans extension) sera affiché lors de la reconnaissance

### Formats supportés
- `.jpg`
- `.png`

### Conseils pour de meilleurs résultats
- Utilisez des photos de face bien éclairées
- Recadrez l'image pour centrer le visage
- Évitez les photos floues ou avec des accessoires masquant le visage

---

## ▶️ Utilisation

Lancez l'application avec la commande :

```bash
python facial_recog.py -i visages_connus
```

### Contrôles
- Appuyez sur **`Q`** pour quitter l'application

---

## 🔧 Comment ça marche ?

1. **Détection** : Le détecteur frontal de dlib localise les visages dans l'image
2. **Points faciaux** : 68 points sont placés sur chaque visage détecté
3. **Encodage** : Chaque visage est converti en un vecteur de 128 dimensions
4. **Comparaison** : Le vecteur est comparé avec ceux de la base de données
5. **Identification** : Si la distance est inférieure à 0.6, la personne est identifiée

---

## 📁 Structure du projet

```
├── facial_recog.py          # Script principal
├── README.md                # Documentation
├── pretrained_model/        # Modèles dlib pré-entraînés
├── visages_connus/          # Base de données des visages
│   ├── kanoute.png
│   ├── paulWalker.jpg
│   ├── wagane.jpg
│   └── Zuckerberg.png
└── traitement_image_env/    # Environnement virtuel Python
```

---

## 📝 Licence

Ce projet est open source et disponible pour un usage éducatif.

---

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.
