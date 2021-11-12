Nativescript permet de créer des applications Android et IOS.
Avec le système d'exploitation Windows, l'utilisateur peut créer uniquement une application Android et non des applications IOS, car le système ne permet pas de construire des projets IOS.
Avec le système d'exploitation Mac, l'utilisateur peut créer une application Android et IOS, puisque Mac permet la création de code native IOS.

# Installation sur Windows

## Prérequis
Vous aurez besoin de :
* Node
* NativeScript CLI (command line interface)
* Android Studio
* JDK (java development kit)

La documentation de NativeScript recommande d'utiliser `Chocolatey` pour installer les dépendances requises.

## Installation de Chocolatey

1. Exécutez en tant qu'administrateur une fenêtre d'invite de commandes (clique droit et sélectionner "Exécutez en tant qu'administrateur").
2. Lancer `Get-ExecutionPolicy`. Si la commande retourne `Restricted`, alors lancer `Set-ExecutionPolicy AllSigned` ou `Set-ExecutionPolicy Bypass -Scope Process`.
3. Puis lancer la commande suivante : 
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
4. Attendre que la commande se termine.
5. S'il n'y a pas de message d'erreur, vous êtes prêt à utiliser Chocolatey.

## Installation de Node et du JDK

Pour installer Node et JDK, ouvrez en tant qu'administrateur une fenêtre d'invite de commandes et lancer la commande suivante : 
```
choco install -y nodejs.install openjdk8
```

## Installation d'Android Studio

Aller sur https://developer.android.com/studio pour télécharger et installer Android Studio.
Dans l'assistant d'installation, assurez-vous d'avoir sélectionné les composants suivants : 
* Android SDK
* Android SDK Platform
* Android Virtual Device
* Performance (Intel ® HAXM ou Hypervisor Driver for AMD Processors)

Android Studio installe par défaut la dernière version d'Android SDK, qui dans la majorité des cas est tout ce dont nous avons besoin pour créer une application NativeScript.

## Configuration d'Android

Configurer l'environnement de variable `ANDROID_HOME`pour NativeSctipt pour être capable de trouver l'Android SDK.
1. Chercher "Modifier les variables d'environnement système" dans la barre de recherche Windows et le selectionner.
2. Cliquer sur "Variables d'environnement".
3. Sous "Variable utilisateur pour X", cliquer sur Nouvelle... pour créer la variable utilisateur ANDROID_HOME qui pointe le chemin de l'Android SDK:
![](https://docs.nativescript.org/assets/new_user_variable_dialog.27b3e9fa.png)

Le SDK est par défaut au chemin `%LOCALAPPDATA%\Android\Sdk`

Pour trouver le chemin du SDK, aller dans les paramètres d'Android Studio, naviguer vers Appearance & Behavior › System Settings › Android SDK et copier la localisation d'Android SDK ou aller sur SDK Manager et copier la localisation.

Ajouter l'Android platform-tools à Path.

1. Chercher "Modifier les variables d'environnement système" dans la barre de recherche Windows et le sélectionner.
2. Cliquer sur "Variables d'environnement".
3. Sous "Variable utilisateur pour X", sélectionner la variable Path et cliquer sur Modifier... Ensuite cliquer sur "Nouveau" et ajouter le chemin de platform-tools à la liste.

La localisation par défaut est dans le dossier platform-tools de Android SDK au chemin `%LOCALAPPDATA%\Android\Sdk\platform-tools`

## Installation du NativeScript CLI

Ouvrir une fenêtre d'invite de commandes et lancer la commande 
```
npm install -g nativescript
```

Pour vérifier si l'installation s'est effectué correctement, ouvrer une nouvelle fenêtre d'invite de commande et lancer la commande `ns doctor android`

Si vous voyez écris **No issues were detected** le système a été installé avec succès.
Si vous avez une erreur, vérifier et corriger les points mis en erreur par ns doctor.

# Installation sur Mac

## Prérequis
vous aurez besoin de :
* Node
* NativeScript CLI (command line interface)
* Android Studio
* JDK (java development kit)
La documentation de NativeScript recommande d'utiliser `Homebrew` pour installer les dépendances requises, un gestionnaire de paquets populaire pour macOS.

## Installation de Homebrew
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
Collez la ligne précédente dans votre Terminal.

## Installation de Node et du JDK
Une fois Homebrew installé, pour installer Node, ouvrez un Terminal et exécutez la commande suivante :
```
brew install node
```
Pour installer un JDK, exécutez la commande suivante :
```
brew tap AdoptOpenJDK/openjdk
brew install --cask adoptopenjdk15
```

## Installation d'Android Studio

Aller sur https://developer.android.com/studio pour télécharger et installer Android Studio.
Dans l'assistant d'installation, assurez-vous d'avoir sélectionné les composants suivants : 
* Android SDK
* Android SDK Platform
* Android Virtual Device
* Performance (Intel ® HAXM) — optional

Configurez la variable d'environnement `ANDROID_HOME` pour NativeScript afin de pouvoir trouver le SDK Android et ajoutez les outils requis au chemin.
Ajouter les lignes suivantes au fichier de configuration shell profile, généralement `~/.bash_profile` ou `~/.bashrc`, ou si vous utilisez `zsh` alors `~/.zprofile` ou `~/.zshrc` :
```
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

## Installation du NativeScript CLI
exécutez la commande suivante :
```
npm install -g nativescript
```
Pour vérifier si l'installation a réussi, ouvrez une nouvelle fenêtre de terminal pour vous assurer que les nouvelles variables d'environnement sont chargées et exécuter la commande :
```
ns doctor android
```
Si vous voyez `No issues were detected`, vous avez correctement configuré votre système.

# Crédits
Documentation officielle : https://docs.nativescript.org/environment-setup.html#windows-android
La majorité des points abordée sont la traduction de la documentation officielle.