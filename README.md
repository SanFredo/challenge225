# challenge225
CHALLENGE 225 - Discover Africa Android Game v2.0.0
Application Android légère qui embarque le jeu culturel dans une WebView locale sécurisée via AndroidX WebKit WebViewAssetLoader. Le parcours principal fonctionne hors connexion. Le partage de score utilise la feuille de partage Android.
Compilation cloud (GitHub Actions)
Créer un dépôt GitHub vide.
Extraire ce ZIP et téléverser le contenu du dossier challenge225-android à la racine du dépôt (y compris le dossier caché .github).
Dans GitHub, ouvrir l'onglet Actions et autoriser les workflows si GitHub le demande.
Lancer Build CHALLENGE 225 APK avec Run workflow, ou pousser un commit sur main.
Attendre que le workflow passe au vert.
Ouvrir l'exécution terminée, descendre à Artifacts, puis télécharger CHALLENGE225-Android-debug-APK.
Extraire le ZIP téléchargé : il contient app-debug.apk. Transférer ce fichier sur le téléphone et l'installer. Autoriser l'installation depuis cette source si Android le demande.
Le workflow installe JDK 17, Android SDK Platform 35 et Gradle 8.9, puis exécute :app:assembleDebug.
Configuration
Application ID : com.challenge225.discoverafrica
Version : 2.0.0 (versionCode 2)
Android minimum : API 23 (Android 6.0)
Cible de compilation : API 35
WebView locale : AndroidX WebKit WebViewAssetLoader
Inclus dans cette version
Jeu solo de 8 questions ivoiriennes, 15 secondes par question, score sur 800.
Explications après réponse, passeport, seuil de 5 bonnes réponses pour le Ghana.
Sauvegarde locale des records et partage natif Android.
Contenu principal embarqué pour jouer hors connexion.
Limites fonctionnelles
Cette compilation produit un APK de test debug, non signé pour une distribution commerciale. Il n'y a pas encore de comptes, de classement mondial, de duels en ligne, de synchronisation cloud, de notifications ni de console d'administration. Une release destinée à Google Play nécessitera une clé de signature conservée en sécurité, des tests, une politique de confidentialité et un AAB signé.
Le dépôt GitHub doit être configuré par le propriétaire du compte. Aucun compte ni jeton GitHub n'est intégré à ce projet.
