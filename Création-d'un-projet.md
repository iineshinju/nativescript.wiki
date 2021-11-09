# Création d'un projet nativescript

## Création d'un appareil Android Virtuel
Ouvrir Android Studio et aller sur AVD Manager. Si vous êtes sur la page d'accueil, c'est sous Configuration > AVD Manager. Sinon l'icône AVD Manager se trouve en haut à droite.

Si la liste des appareils virtuels est vide, vous aurez besoin de créer un nouveau AVD.

Pour cela, cliquer sur **Create Virtual Device...** et choisir un appareil dans la liste, puis cliquer sur **Next**.
Pour l'image système, sélectionner la dernière version (l'API en haut de la liste).
Si votre sélection n'est pas installé, télécharger là, une fois le téléchargement fini, cliquer sur **Next** puis sur **Finish** pour créer l'AVD.
La nouveau AVD devrait apparaître dans la liste et vous devriez pouvoir appuer sur le bouton "jouer" pour démarrer l'appareil virtuel.

### Warning

Si votre machine virtuel ne se lance pas, les causes peuvent être multiple.
Pour cela : 
* Vérifier si vous avez Gradle en tapant `gradle` dans un invite de commandes.
* Vérifier votre version de java en tapant `java -version` dans un invite de commandes.
* Vérifier l'espace de votre ordinateur
* Vérifier  si dans SDK Tools (Android SDK > SDK Tools) vous avez bien **Android Emulator** et **Intel x86 Emulator Accelerator (HAXM installer)** ou **Android Emulator Hypervisor Driver for AMD Processors (installer)** de cocher (Intel ou AMD à choisir en fonction de votre processeur).
* Vérifier si vous avez bien le dossier extras dans le dossier de votre sdk. Si le fichier existe, ouvrez un invite de commande et déplacer vous dans le dossier extras du SDK, normalement ce chemin `cd C:\Users\<votre-nom-utilisateur>\AppData\Local\Android\Sdk\extras\google\Android_Emulator_Hypervisor_Driver`. Et lancer l'installer avec `silent_install.bat`.
* Vérifier que l'emulateur est autorisé dans votre BIOS.

Si aucune de ces vérifications ne règlent votre problème, regarder s'il n'y a pas de réponses dans les forums, sinon utiliser un appareil physique android.

### Utilisation d'un appareil physique

Vous devez mettre votre appareil android en mode développeur.
Pour mettre en mode développeur, celà devrait être comme ci-dessous (sinon vérifier pour votre appareil sur le web) : 
1. Accéder aux Paramètres principaux de votre appareil.
2. Faites défiler vers le bas pour trouver À propos du périphérique et appuyez dessus.
3. Localiser Version MIUI ou Android et touchez plusieurs fois. Au bout de 7 fois, vous recevrez un message " Vous êtes maintenant un développeur! " sur l'écran de votre appareil. Si celà n'est pas le cas, chercher comment faire pour votre appareil.

Puis vous devez activer le débogage USB sur votre téléphone (comme précédemment chercher si besoin) : 
1. Revenir aux Paramètres.
2. Exécutez Paramètres supplémentaires (ou vous devriez avoir un nouvel onglet) et appuyez sur Options du développeur pour l'activer.
3. Faites défiler vers le bas pour trouver l'option Débogage USB et activez-la.

Maintenant, vous avez activé le débogage USB sur vos périphériques.

## Création d'un nouveau projet