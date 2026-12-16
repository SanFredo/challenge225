
# 🇨🇮 CHALLENGE 225 — DISCOVER AFRICA

**Explore la Côte d’Ivoire. Découvre l’Afrique.**

CHALLENGE 225 est un jeu mobile de culture générale conçu pour faire découvrir la richesse culturelle, historique et géographique de la Côte d’Ivoire et des pays africains.

---

## 🎮 Présentation

Le joueur commence son aventure en Côte d’Ivoire et doit réussir différentes missions pour progresser dans son passeport africain.

Chaque bonne réponse rapporte 100 points.

### Fonctionnalités

- 8 questions sur la Côte d’Ivoire.
- 15 secondes pour répondre à chaque question.
- 100 points par bonne réponse.
- Score maximal : 800 points.
- Explication après chaque réponse.
- Sauvegarde locale du meilleur score.
- Déblocage du Ghana à partir de 5 bonnes réponses.
- Interface sombre et moderne.
- Fonctionnement hors connexion.
- Application Android basée sur WebView.

---

## 🌍 Destinations

| Pays | Statut |
|---|---|
| 🇨🇮 Côte d’Ivoire | Disponible |
| 🇬🇭 Ghana | À débloquer |
| 🇸🇳 Sénégal | À venir |
| 🇧🇫 Burkina Faso | À venir |
| 🇲🇱 Mali | À venir |
| 🇳🇬 Nigeria | À venir |

---

## 🛠️ Technologies utilisées

- Kotlin
- Android SDK
- Android WebView
- HTML5
- CSS3
- JavaScript
- Gradle
- GitHub Actions

---

## 📱 Configuration Android

- Nom : CHALLENGE 225
- Identifiant : `ci.sanfredo.challenge225`
- Version : 2.0.0
- Version minimale : Android 6.0 (API 23)
- Version de compilation : Android SDK 35
- Langue : Français

---

## 📂 Structure du projet

```text
challenge225/
│
├── .github/
│   └── workflows/
│       └── android.yml
│
├── app/
│   ├── build.gradle.kts
│   └── src/
│       └── main/
│           ├── assets/
│           │   └── index.html
│           ├── java/
│           │   └── ci/sanfredo/challenge225/
│           │       └── MainActivity.kt
│           └── AndroidManifest.xml
│
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

---

## ⚙️ Compilation de l'APK

La compilation est automatisée avec GitHub Actions.

1. Ouvrir l'onglet **Actions** du dépôt.
2. Sélectionner **Build Android APK**.
3. Cliquer sur **Run workflow**.
4. Attendre la fin de la compilation.
5. Télécharger l'artefact `CHALLENGE-225-debug-apk`.

Fichier généré :

`app/build/outputs/apk/debug/app-debug.apk`

---

## 🚀 Vision du projet

CHALLENGE 225 ambitionne de devenir une plateforme ludique de découverte de l'Afrique.

Les prochaines évolutions envisagées :

- Ajout de nouveaux pays africains.
- Missions culturelles et historiques.
- Passeport numérique.
- Classement des joueurs.
- Défis entre amis.
- Récompenses et badges.
- Mode multijoueur.
- Classements en ligne.

Ces fonctionnalités sont prévues pour les prochaines versions et ne sont pas encore toutes implémentées.

---

## 👨‍💻 Développement

Projet : **CHALLENGE 225**

Organisation : SanFredo

Plateforme cible : Android

Version actuelle : 2.0.0

---

**CHALLENGE 225 — L'Afrique est ton terrain de jeu.** 🇨🇮🌍
