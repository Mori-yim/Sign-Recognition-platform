# Sign-Recognition-platform
# 🤟 CASL Sign Platform — Reconnaissance de la langue des signes par Intelligence Artificielle

\<p align="center">   \<strong>Une plateforme intelligente de reconnaissance de signes basée sur le Deep Learning et la vision par ordinateur.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Project-Academic%20%26%20Research-blue](https://img.shields.io/badge/Project-Academic%20%26%20Research-blue)" alt="Project">   \<img src="[https://img.shields.io/badge/AI-Deep%20Learning-purple](https://img.shields.io/badge/AI-Deep%20Learning-purple)" alt="AI">   \<img src="[https://img.shields.io/badge/Backend-Spring%20Boot-green](https://img.shields.io/badge/Backend-Spring%20Boot-green)" alt="Spring Boot">   \<img src="[https://img.shields.io/badge/Frontend-React-61DAFB](https://img.shields.io/badge/Frontend-React-61DAFB)" alt="React">   \<img src="[https://img.shields.io/badge/Inference-FastAPI-009688](https://img.shields.io/badge/Inference-FastAPI-009688)" alt="FastAPI">   \<img src="[https://img.shields.io/badge/Database-PostgreSQL-336791](https://img.shields.io/badge/Database-PostgreSQL-336791)" alt="PostgreSQL"> \</p>

---

## 📌 1. Présentation du projet

**CASL Sign Platform** est une application web intelligente conçue pour reconnaître automatiquement certains gestes de la langue des signes à partir de séquences vidéo.

Le projet exploite les techniques de vision par ordinateur et de Deep Learning afin d'analyser les mouvements des mains, d'extraire les caractéristiques pertinentes et de prédire la signification du geste réalisé.

L'utilisateur peut soumettre une vidéo ou utiliser une caméra compatible afin de faire analyser un signe par le système. La plateforme retourne ensuite la classe prédite et sa signification en français.

Le projet s'appuie sur le jeu de données **CASL-W60** et sur une architecture combinant une application web, une API métier et un service spécialisé dans l'inférence du modèle d'intelligence artificielle.

### 🎯 Objectif principal

Concevoir une solution numérique capable de faciliter la compréhension et la communication autour de certains signes, en proposant une reconnaissance automatisée de gestes isolés.

> **Périmètre actuel :** le système porte sur la reconnaissance de 10 signes isolés. Il ne réalise pas encore la traduction continue de phrases complètes en langue des signes.

---

## 🎯 2. Objectifs spécifiques

Le projet poursuit les objectifs suivants :

- Exploiter le jeu de données CASL-W60 pour construire un système de reconnaissance de signes.
- Extraire les caractéristiques visuelles et les informations relatives aux mains.
- Prétraiter et normaliser les séquences de mouvements.
- Entraîner et exploiter un modèle de Deep Learning.
- Développer une interface web simple et intuitive.
- Permettre l'analyse de vidéos et l'utilisation de la caméra.
- Afficher la signification du geste reconnu en français.
- Conserver un historique des reconnaissances.
- Proposer une architecture logicielle modulaire, maintenable et évolutive.

---

## 🤟 3. Les 10 signes pris en charge

La version actuelle du projet se concentre sur les dix classes suivantes :

| Code | Classe CASL-W60 | Signification française |
| ---- | --------------- | ----------------------- |
| G010 | Sleep           | Dormir                  |
| G011 | School          | École                   |
| G017 | Thank you       | Merci                   |
| G018 | Not know        | Ne pas savoir           |
| G022 | Police          | Police                  |
| G028 | Deaf            | Sourd                   |
| G029 | Taxi            | Taxi                    |
| G037 | Sorry           | Désolé                  |
| G039 | Water           | Eau                     |
| G051 | Problem         | Problème                |

L'objectif est de permettre au modèle d'identifier correctement ces gestes à partir de séquences vidéo correspondant à son périmètre d'entraînement.

---

## 🧠 4. Approche d'intelligence artificielle

Le système repose sur une chaîne de traitement combinant la vision par ordinateur et l'apprentissage profond.

### 4.1. Prétraitement vidéo

Les vidéos sont analysées afin d'extraire les informations nécessaires à la reconnaissance des gestes.

Le pipeline utilise notamment :

- **MediaPipe Holistic** pour l'analyse des éléments corporels et des mains.
- La détection et l'extraction des caractéristiques des mains.
- La normalisation des coordonnées par rapport aux épaules.
- La segmentation des séquences temporelles.
- La préparation des données pour le modèle de reconnaissance.

### 4.2. Représentation des données

Le modèle exploite une représentation de :

- 128 caractéristiques par image.
- 40 pas temporels par séquence.
- 10 classes de sortie.

Les caractéristiques comprennent notamment les coordonnées des 21 points de la main gauche, les coordonnées des 21 points de la main droite ainsi que les indicateurs de présence des mains.

### 4.3. Architecture du modèle

Le modèle de reconnaissance repose sur un **Transformer Encoder**.

Architecture générale :

1. Entrée : séquence de dimensions `(40, 128)`.
2. Projection des caractéristiques : `128 → 64`.
3. Traitement par deux couches Transformer.
4. Classification finale en 10 classes.
5. Production des scores associés aux classes prédites.

### 4.4. Évaluation expérimentale

Les résultats rapportés dans le notebook d'expérimentation sont les suivants :

| Indicateur                               | Résultat rapporté |
| ---------------------------------------- | ----------------: |
| Vidéos inspectées                        |               925 |
| Vidéos conservées après contrôle qualité |               923 |
| Vidéos du jeu de test                    |               216 |
| Accuracy                                 |           94,44 % |
| Macro F1-score                           |           94,10 % |

**Important :** ces résultats correspondent à l'évaluation expérimentale sur des séquences isolées. Ils ne constituent pas, à eux seuls, une garantie de performance en reconnaissance vidéo temps réel ou par webcam. Une validation complète du pipeline de bout en bout reste nécessaire.

---

## 🏗️ 5. Architecture technique

Le projet adopte une architecture distribuée en plusieurs composants indépendants.

```text
                    UTILISATEUR
                         |
                         v
                REACT FRONTEND
                         |
                         v
                SPRING BOOT API
                  /           \
                 /             \
                v               v
          POSTGRESQL       FASTAPI SERVICE
                                  |
                                  v
                          MEDIAPIPE PIPELINE
                                  |
                                  v
                         TRANSFORMER MODEL
                                  |
                                  v
                         PREDICTION RESULT
                                  |
                                  v
                         SPRING BOOT API
                                  |
                                  v
                             REACT UI
```

### Technologies utilisées

| Domaine                     | Technologies                            |
| --------------------------- | --------------------------------------- |
| Frontend                    | React                                   |
| Backend principal           | Java, Spring Boot                       |
| Service IA                  | Python, FastAPI                         |
| Vision par ordinateur       | MediaPipe                               |
| Machine Learning            | PyTorch                                 |
| Architecture du modèle      | Transformer Encoder                     |
| Base de données             | PostgreSQL                              |
| Gestion des migrations      | Flyway                                  |
| Conteneurisation            | Docker, Docker Compose                  |
| Serveur Web / Reverse Proxy | Nginx                                   |
| Documentation et tests      | Markdown, Pytest et outils de test Java |

### Rôle des composants

**React**

Responsable de l'interface utilisateur, de la navigation, de la soumission des vidéos et de la présentation des résultats.

**Spring Boot**

Responsable de la logique métier, de la gestion des utilisateurs, des requêtes, de l'historique et de la communication avec le service IA.

**FastAPI**

Expose le service Python chargé de recevoir les données vidéo, d'exécuter le pipeline de traitement et de retourner les prédictions.

**PostgreSQL**

Stocke les informations nécessaires au fonctionnement de la plateforme, notamment les utilisateurs et les données d'historique.

**PyTorch**

Permet de charger et d'exécuter le modèle Transformer entraîné.

---

## ✨ 6. Fonctionnalités de la plateforme

La plateforme est organisée autour de plusieurs modules fonctionnels.

### 👤 Gestion des utilisateurs

- Inscription.
- Connexion.
- Gestion des sessions.
- Gestion des rôles utilisateur et administrateur.

### 📊 Tableau de bord

- Vue d'ensemble de l'activité.
- Accès aux différentes fonctionnalités.
- Consultation des informations principales.

### 🎥 Reconnaissance des signes

- Soumission d'une vidéo.
- Utilisation de la caméra lorsque le dispositif et le navigateur le permettent.
- Analyse par le service d'intelligence artificielle.
- Affichage du résultat de reconnaissance.

### 📚 Vocabulaire

- Consultation des dix signes pris en charge.
- Affichage des codes et significations.
- Découverte du vocabulaire reconnu par le système.

### 🕘 Historique

- Consultation des reconnaissances précédentes.
- Accès aux informations associées aux résultats enregistrés.

### 📈 Statistiques

- Visualisation des données d'activité disponibles.
- Suivi des reconnaissances enregistrées.

### ⚙️ Administration

- Interface dédiée à la gestion administrative.
- Consultation de l'état des services et des informations disponibles.

### 🔊 Restitution du résultat

La plateforme prévoit également une restitution textuelle et une possibilité de lecture vocale de la signification reconnue, selon les fonctionnalités effectivement activées dans la version déployée.

---

## 📂 7. Structure générale du projet

L'organisation générale du dépôt est la suivante :

```text
casl-sign-platform/
│
├── frontend-react/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   ├── public/
│   └── package.json
│
├── backend-java/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
│
├── ai-service/
│   ├── casl_vision.py
│   ├── casl_gestes.py
│   ├── casl_reseau.py
│   ├── casl_flux.py
│   ├── webcam.py
│   ├── labels.json
│   ├── config.json
│   ├── weights.pt
│   └── ...
│
├── database/
│   └── migrations/
│
├── nginx/
│
├── docs/
│
├── scripts/
│
├── compose.yaml
├── .env.example
└── README.md
```

*Remarque : cette arborescence présente l'organisation logique des principaux composants. Les noms exacts des dossiers doivent correspondre à ceux du dépôt réellement publié.*

---

## ⚙️ 8. Prérequis

Avant d'installer le projet, il est nécessaire de disposer des outils suivants :

- Git.
- Node.js et npm.
- Java Development Kit compatible avec la version du backend.
- Maven ou le wrapper Maven du projet.
- Python compatible avec les dépendances du service IA.
- PostgreSQL, ou Docker avec Docker Compose.
- Docker Desktop pour une exécution conteneurisée.

Pour vérifier les installations :

```bash
git --version
node --version
npm --version
java -version
python --version
docker --version
docker compose version
```

---

## 🚀 9. Installation et démarrage

### 9.1. Cloner le dépôt

```bash
git clone https://github.com/VOTRE-UTILISATEUR/casl-sign-platform.git
```

Accéder au dossier :

```bash
cd casl-sign-platform
```

### 9.2. Configurer les variables d'environnement

Créer le fichier `.env` à partir du modèle fourni :

```bash
cp .env.example .env
```

Sous Windows PowerShell :

```powershell
Copy-Item .env.example .env
```

Renseigner les paramètres nécessaires :

- Configuration PostgreSQL.
- Identifiants de connexion à la base de données.
- Ports des différents services.
- URLs de communication entre les composants.
- Paramètres du service IA.

Ne jamais publier les mots de passe, clés privées ou autres secrets dans le dépôt GitHub.

### 9.3. Démarrer avec Docker

Depuis la racine du projet :

```bash
docker compose up --build
```

Pour démarrer les services en arrière-plan :

```bash
docker compose up -d --build
```

Pour consulter les journaux :

```bash
docker compose logs -f
```

Pour arrêter les services :

```bash
docker compose down
```

Les ports et adresses d'accès dépendent de la configuration définie dans le fichier `compose.yaml`.

### 9.4. Démarrage individuel des composants

Il est également possible de démarrer les composants séparément, en respectant les variables d'environnement et les dépendances définies dans le projet.

**Frontend React :**

```bash
cd frontend-react
npm install
npm run dev
```

**Backend Spring Boot :**

```bash
cd backend-java
./mvnw spring-boot:run
```

Sous Windows :

```powershell
.\mvnw.cmd spring-boot:run
```

**Service IA Python :**

```bash
cd ai-service
python -m venv .venv
```

Sous Windows :

```powershell
.\.venv\Scripts\Activate.ps1
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Démarrer le service selon le point d'entrée FastAPI défini dans le projet.

Exemple, si le module d'entrée est `main.py` :

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

*Les commandes de démarrage individuel doivent être adaptées aux noms réels des modules et fichiers de configuration du dépôt.*

---

## 🧪 10. Tests et validation

Le projet prévoit plusieurs niveaux de tests :

- Tests unitaires du service IA.
- Tests de chargement du modèle.
- Tests de compatibilité des dimensions d'entrée et de sortie.
- Tests des API Spring Boot.
- Tests du fonctionnement du frontend.
- Tests d'intégration entre les différents composants.

Exécution des tests Python :

```bash
pytest
```

Exécution des tests Java :

```bash
./mvnw test
```

Sous Windows :

```powershell
.\mvnw.cmd test
```

Exécution des tests du frontend selon les scripts disponibles :

```bash
npm test
```

La validation finale doit notamment confirmer le fonctionnement complet de la chaîne :

**Vidéo / Caméra → Prétraitement → MediaPipe → Transformer → Prédiction → API → Interface utilisateur.**

---

## 🔐 11. Sécurité et bonnes pratiques

La plateforme intègre des mécanismes de protection au niveau applicatif, notamment :

- Authentification des utilisateurs.
- Hachage des mots de passe.
- Gestion des rôles.
- Protection des ressources selon les autorisations.
- Validation des données reçues.
- Limitation de la taille des fichiers téléversés.
- Gestion des sessions et révocation des jetons.
- Gestion des erreurs.

Pour une mise en production, il reste important de renforcer et de vérifier notamment :

- L'utilisation systématique de HTTPS.
- La limitation des tentatives de connexion.
- La protection contre les attaques courantes.
- La gestion des secrets.
- La journalisation des actions sensibles.
- Les sauvegardes et restaurations de la base de données.
- L'analyse des dépendances et les tests de sécurité.

---

## 🔬 12. Données et reproductibilité

Le projet utilise le jeu de données CASL-W60.

Un fichier de manifeste CSV permet notamment de documenter les vidéos sélectionnées, leurs identifiants, leurs classes, leurs empreintes SHA-256 et leurs partitions.

Le manifeste comprend les informations nécessaires à la traçabilité des données et à la reproductibilité des expériences.

Les partitions finales documentées sont :

| Partition  | Nombre de vidéos |
| ---------- | ---------------: |
| Train      |              597 |
| Validation |              122 |
| Test       |              216 |
| **Total**  |          **935** |

La répartition est également organisée par signeurs afin d'évaluer la capacité de généralisation du modèle à des personnes non présentes dans les données d'entraînement.

Les vidéos du jeu de données ne sont pas nécessairement distribuées avec le code source. Leur utilisation doit respecter les conditions de licence et les modalités d'accès du jeu de données original.

---

## 🚧 13. Limites actuelles et perspectives

### Limites actuelles

- Reconnaissance limitée à dix signes isolés.
- Les performances expérimentales ne garantissent pas encore les mêmes résultats en conditions réelles.
- La robustesse face aux variations d'éclairage, de distance et de position doit être évaluée.
- La reconnaissance de phrases continues n'est pas encore prise en charge.
- La validation complète du parcours webcam vers l'affichage du résultat reste à consolider.

### Perspectives d'évolution

- Augmenter progressivement le nombre de signes reconnus.
- Améliorer la robustesse du modèle.
- Optimiser l'inférence en temps réel.
- Ajouter la reconnaissance de séquences continues.
- Étudier la traduction de phrases complètes.
- Améliorer la restitution vocale.
- Développer une application mobile.
- Constituer de nouvelles données avec des utilisateurs de la langue des signes.
- Déployer la plateforme sur une infrastructure de production.

---

## 👥 14. Équipe du projet

Projet académique réalisé dans le cadre de l'UE **Ingénierie des données et Machine Learning**.

**Formation :** Master 1 Informatique — Systèmes embarqués et Intelligence artificielle.

**Établissement :** Université de Douala, Cameroun.

**Équipe :** 3 étudiants.

### Contributions

Le travail couvre plusieurs domaines complémentaires :

- Préparation et analyse des données.
- Conception, entraînement et évaluation du modèle.
- Développement frontend et backend.
- Intégration du service d'intelligence artificielle.
- Tests, documentation et déploiement.

*Les noms des membres et leurs contributions individuelles peuvent être ajoutés ici.*

---

## 🤝 15. Contribution

Les contributions et propositions d'amélioration sont les bienvenues.

Pour contribuer :

1. Forker le dépôt.
2. Créer une branche dédiée :

```bash
git checkout -b feature/nom-de-la-fonctionnalite
```

3. Effectuer les modifications.
4. Tester les changements.
5. Créer un commit :

```bash
git commit -m "feat: description de la fonctionnalite"
```

6. Envoyer la branche :

```bash
git push origin feature/nom-de-la-fonctionnalite
```

7. Ouvrir une Pull Request.

---

## 📄 16. Licence

La licence du projet doit être définie en fonction des décisions de l'équipe et des droits associés aux composants et données utilisés.

Ne pas ajouter une licence open source sans avoir vérifié les conditions de redistribution du code, des modèles et du jeu de données.

---

## ⭐ 17. Conclusion

**CASL Sign Platform** est une initiative visant à mettre l'intelligence artificielle et la vision par ordinateur au service de l'accessibilité et de la communication.

En associant React, Spring Boot, FastAPI, MediaPipe, PyTorch et PostgreSQL, le projet propose une architecture modulaire permettant de combiner développement web et reconnaissance intelligente de gestes.

Au-delà de la réalisation académique, cette plateforme constitue une base évolutive pour des travaux futurs sur la reconnaissance et la compréhension automatique de la langue des signes.

\<p align="center">
&#x20; \<strong>CASL Sign Platform — Making communication more accessible through AI.\</strong>
\</p>
