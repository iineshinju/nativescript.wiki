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
Puis lancer la commande suivante : 
`Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))`

**Installation de Node et du JDK**
Pour installer Node et JDK, ouvrez en tant qu'administrateur une fenêtre d'invite de commandes et lancer la commande suivante :
`choco install -y nodejs.install openjdk8`

## Installation sur Mac
# Création d'un projet
