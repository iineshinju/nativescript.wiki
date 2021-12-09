# Création d'un projet nativescript

## Création d'un appareil Android Virtuel
Ouvrir Android Studio et aller sur AVD Manager. Si vous êtes sur la page d'accueil, c'est sous Configuration > AVD Manager. Sinon l'icône AVD Manager se trouve en haut à droite.

Si la liste des appareils virtuels est vide, vous aurez besoin de créer un nouveau AVD.

Pour cela :
1. Cliquer sur **Create Virtual Device...** et choisir un appareil dans la liste, puis cliquer sur **Next**.
2. Pour l'image système, sélectionner la dernière version (l'API en haut de la liste).
3. Si votre sélection n'est pas installé, télécharger là, une fois le téléchargement fini, cliquer sur **Next** puis sur **Finish** pour créer l'AVD.
4. La nouveau AVD devrait apparaître dans la liste et vous devriez pouvoir appuyer sur le bouton "jouer" pour démarrer l'appareil virtuel.

### Warning Windows

Si votre machine virtuelle ne se lance pas, les causes peuvent être multiples.
Pour cela : 
* Vérifier l'espace de votre ordinateur
* Vérifier si dans SDK Tools (Android SDK > SDK Tools) vous avez bien **Android Emulator** et **Intel x86 Emulator Accelerator (HAXM installer)** ou **Android Emulator Hypervisor Driver for AMD Processors (installer)** de cocher (Intel ou AMD à choisir en fonction de votre processeur).
* Pour les AMD Processeur, vérifier si vous avez bien le dossier extras dans le dossier de votre sdk. Si le fichier existe, ouvrez une invite de commande et déplacer vous dans le dossier extras du SDK, normalement ce chemin 
```
cd C:\Users\<votre-nom-utilisateur>\AppData\Local\Android\Sdk\extras\google\Android_Emulator_Hypervisor_Driver
```
Et lancer l'installer en tapant et lançant `silent_install.bat`.
* Vérifier que l'émulateur est autorisé dans votre BIOS.

Si aucune de ces vérifications ne règlent votre problème, regarder s'il n'y a pas de réponse dans les forums, sinon utiliser un appareil physique android.

## Utilisation d'un appareil physique

Vous devez mettre votre appareil android en mode développeur.
Pour mettre en mode développeur, cela devrait être comme ci-dessous (sinon vérifier pour votre appareil sur le web) : 
1. Accéder aux Paramètres principaux de votre appareil.
2. Faites défiler vers le bas pour trouver À propos du périphérique et appuyez dessus.
3. Localiser Version MIUI ou Android et touchez plusieurs fois. Au bout de 7 fois, vous recevrez un message " Vous êtes maintenant un développeur! " sur l'écran de votre appareil. Si cela n'est pas le cas, chercher comment faire pour votre appareil.

Puis vous devez activer le débogage USB sur votre téléphone (comme précédemment chercher si besoin) : 
1. Revenir aux Paramètres.
2. Exécutez Paramètres supplémentaires (ou vous devriez avoir un nouvel onglet) et appuyez sur Options du développeur pour l'activer.
3. Faites défiler vers le bas pour trouver l'option Débogage USB et activez-la.

Maintenant, vous avez activé le débogage USB sur vos périphériques.

## Création d'un nouveau projet

Créer un projet est en fait un processus assez simple, nous allons commencer par créer une application via l'invite de commandes.

1. Dans une invite de commande, tapez : `nativescript create newproject` ou sont équivalent :
```
ns create newproject
```
> Vous devrez choisir avec quel langage écrire votre code, puis à partir de quel template par défaut vous souhaitez commencer.
2. La commande va créer un dossier _newproject_ à l'emplacement où vous vous trouvez où vous pourrez y lancer vos commandes nativescript.
3. Vous aurez besoin de changer d'emplacement pour le nouveau dossier en tapant : 
```
cd newproject
```
4. Puis taper : `nativescript platform add android` et/ou `nativescript platform add ios` selon votre système d'exploitation et le type d'application que vous souhaitez créer.

Félicitations !! Votre projet est créé. Il faut maintenant pouvoir le lancer.

> Vous pouvez également créer des projets à partir de templates spécifique : https://v6.docs.nativescript.org/app-templates/app-templates.html

## Visualiser un projet sur votre appareil

1. Dans une invite de commandes, placez-vous dans le dossier du projet : 
```
cd newproject
```
2. Ouvrez Android Studio et lancer votre appareil virtuel ou connectez votre appareil android à votre téléphone en mode développeur et activer le débogage USB sur votre téléphone.
3. Exécuter la commande `nativescript run android --emulator` ou `nativescript run ios --emulator` selon s'il s'agit d'un projet android ou ios.
4. Vous devrez voir sur votre appareil virtuel ou physique votre application fonctionner.

### Warning

Si vous avez un message d'erreur, les causes peuvent être multiples.
Pour cela : 
* Vérifier si vous avez bien un appareil (physique ou virtuel) de connecter lors de la recherche d'appareil.
* Vérifier si vous avez Gradle en tapant `gradle` dans une invite de commandes. Sinon l'installer, si l'erreur vient de là (error ./gradlew). Une fois gradle télécharger. Aller sur le dossier du projet dans une ligne de commande, lancer `gradle tasks` puis `gradle build` puis `gradle wrapper`. vous pouvez lancer votre projet.
* Vérifier votre version de java en tapant `java -version` dans une invite de commandes. Vous devriez avoir la version openjdk14 au dessus, cela ne fonctionne pas.

Si aucune de ces vérifications ne règlent votre problème, regarder s'il n'y a pas de réponse dans les forums.

# Crédit
Utilisation de la documentation officielle : https://docs.nativescript.org/introduction.html#prerequisites

Utilisation des souvenirs des solutions des forums pour les erreurs auxquelles Perle a été confrontée.

Utilisation du sous chapitre "Creating the application in easy steps" du livre "Getting Started with NativeScript" de Nathanael J. Anderson.