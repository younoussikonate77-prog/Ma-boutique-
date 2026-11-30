# Registre Boutique – APK Android

## Méthode 1 : sans ordinateur puissant (GitHub, gratuit)
1. Créez un compte sur github.com, puis un nouveau dépôt (repository).
2. Envoyez-y TOUT le contenu de ce dossier (y compris le dossier `.github`).
3. Onglet **Actions** > **Construire l'APK** > **Run workflow**.
4. Après 5 à 8 minutes, ouvrez l'exécution terminée et téléchargez **registre-boutique-apk** (fichier zip contenant `app-debug.apk`).
5. Copiez l'APK sur le téléphone, ouvrez-le et autorisez « Installer des applications inconnues ».

## Méthode 2 : Android Studio
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Puis Build > Build APK(s).

## Modifier l'application
Éditez `www/index.html`, puis relancez `npx cap sync android` (ou repoussez sur GitHub).

## Important
- Les données restent sur le téléphone : utilisez Paramètres > « Exporter une sauvegarde » régulièrement.
- L'APK « debug » convient à l'usage personnel. Pour le Play Store, il faut un APK/AAB signé (release).
