# Alpholio — test Android

Alpholio permet de suivre des investissements réalisés auprès de son courtier. L’application ne transmet pas d’ordre d’achat ou de vente.

Cette version est réservée aux essais : elle utilise un environnement de recette en ligne et certaines fonctions ou données peuvent être incomplètes. Utilisez des informations que vous acceptez de confier à cet environnement de test. Vérifiez toujours les montants et titres à partir de vos justificatifs avant de confirmer une opération.

## Installer l’application

1. Sur votre téléphone Android, ouvrez la [page des versions de test](https://github.com/siuAboni/alpholio-android-test/releases) et sélectionnez la plus récente.
2. Dans **Assets**, téléchargez le fichier `alpholio-test-android.apk`.
3. Ouvrez le fichier téléchargé et suivez les indications d’Android. Si le téléphone le demande, autorisez temporairement l’installation depuis le navigateur ou le gestionnaire de fichiers utilisé, puis revenez au fichier pour terminer l’installation. Vous pouvez retirer cette autorisation après l’installation.
4. Ouvrez **Alpholio** et créez votre compte de test ou connectez-vous.

Pour mettre à jour une version de test déjà installée, téléchargez le nouvel APK depuis la dernière version, ouvrez-le et choisissez **Mettre à jour**. Gardez l’application installée pour conserver ses données locales ; reconnectez-vous si nécessaire.

Ce fichier est distribué directement, en dehors du Google Play Store. Téléchargez-le uniquement depuis cette page officielle de test. Si Android refuse l’installation ou signale un risque, arrêtez-vous et contactez la personne qui organise le test.

## Tester les confirmations du courtier

- Vous pouvez importer un PDF ou un CSV depuis l’application et examiner les opérations proposées avant de les confirmer.
- Pour rechercher des confirmations Gmail, votre adresse Google doit avoir été ajoutée aux utilisateurs de test autorisés. La connexion est facultative et nécessite votre accord sur l’écran Google ; elle accorde une autorisation de lecture de la boîte Gmail. En mode test, Google peut demander une nouvelle connexion après expiration de l’autorisation.
- Les formats CGF déjà étudiés sont partiellement pris en charge. Les documents scannés ou provenant d’autres courtiers peuvent ne pas être reconnus. Leur envoi ne rend pas automatiquement l’extracteur compatible ; de nouveaux formats nécessitent un travail d’adaptation.
- Sur Android, la visualisation intégrée du justificatif n’est pas encore disponible. Conservez votre document d’origine pour vérifier les informations.

Ne communiquez jamais vos mots de passe, codes de connexion ou jetons. Avant de partager un document pour aider au diagnostic, convenez avec l’organisateur d’un moyen sûr de transmission et masquez les informations personnelles qui ne sont pas nécessaires.

## Vérifier le fichier téléchargé

À partir de la version 0.1.1, la somme SHA-256 du fichier APK est indiquée dans le fichier `SHA256SUMS.txt` joint à la version. Comparez-la à la somme du fichier téléchargé pour vérifier que les deux correspondent.
