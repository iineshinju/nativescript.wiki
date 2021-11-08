# Installation
Nativescript permet de créer des applications Android et IOS.
Avec le système d'exploitation Windows, l'utilisateur peut créer uniquement une application Android et non des applications IOS, car le système ne permet pas de construire des projets IOS.
Avec le système d'exploitation Mac, l'utilisateur peut créer une application Android et IOS, puisque Mac permet la création de code native IOS.

## Installation sur Windows

### Prérequis
vous aurez besoin de :
* Node
* NativeScript CLI (command line interface)
* Android Studio
* JDK (java development kit)

La documentation de NativeScript recommande d'utiliser `Chocolatey` pour installer les dépendances requises.
We recommend using Chocolatey to install the required dependencies — a popular package manager for Windows.

**Installation de Chocolatey**

1. Exécutez en tant qu'administrateur une fenêtre d'invite de commandes (clique droit et sélectionner "Exécutez en tant qu'administrateur".
2. Lancer `Get-ExecutionPolicy`. Si la commande retourne `Restricted`, alors lancer `Set-ExecutionPolicy AllSigned` ou `Set-ExecutionPolicy Bypass -Scope Process`.
3. Puis lancer la commande suivante : 
`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`
4. Attendre que la commande se termine.
5. S'il n'y a pas de message d'erreur, vous êtes prêt à utiliser Chocolatey.

**Installation de Node et du JDK**

Pour installer Node et JDK, ouvrez en tant qu'administrateur une fenêtre d'invite de commandes et lancer la commande suivante : 
`choco install -y nodejs.install openjdk8`


**Installation d'Android Studio**

Aller sur https://developer.android.com/studio pour télécharger et installer Android Studio.
Dans l'assistant d'installation, assurez-vous d'avoir sélectionné les composants suivants : 
* Android SDK
* Android SDK Platform
* Android Virtual Device
* Performance (Intel ® HAXM ou Hypervisor Driver for AMD Processors)

Android Studio installe par défaut la dernière version d'Android SDK, qui dans la majorité des cas est tout ce dont nous avons besoin pour créer une application NativeScript.

**Configuration**

Configurer l'environnement de variable `ANDROID_HOME`pour NativeSctipt pour être capable de trouver l'Android SDK.
1. Chercher "Modifier les variables d'environnement système" dans la barre de recherche Windows et le selectionner.
2. Cliquer sur "Variables d'environnement".
3. Sous "Variable utilisateur pour X" cliquer
    Under the "User variables for..." click on New... to create the ANDROID_HOME user variable that points to the path of the Android SDK:

## Installation sur Mac
# Création d'un projet

# Crédits
Documentation officielle : https://docs.nativescript.org/environment-setup.html#windows-android
La majorité des points abordées sont la traduction de la documentation officielle