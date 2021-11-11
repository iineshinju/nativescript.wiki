Pour ce TP, nous n'utiliserons pas la version local de nativescript, mais la version web.

Pour cela, nous allons aller sur la page de nativescript en ligne : https://play.nativescript.org/

# Prérequis
Vous devrez télécharger l'application NativeScript Playground et NativeScript Preview sur votre mobile.

# Pour démarrer
1. Aller sur https://play.nativescript.org/?template=play-js&id=gZ5abS
2. Télécharger l'application et scanner le QR code. Vous devriez avoir le code que vous devrez modifier.

# Étapes
1. Aller sur **app/app.css** et effectuer le changement `forest.css` par `sky.css`.
> Avez-vous constaté le changement de couleur ?
La couleur du bandeau devrait passer de vert à bleu.
2. Aller sur **home/home-page.xml** et ajouter `class="h2 description-label"` au premier Label.
> Avez-vous vu le changement de mise en page ? 
La classe .description-label dans **app/app.css** va s'appliquer à ce Label.
3. Créer un nouveau Label dont le texte sera :"Adresse mail : " et la couleur sera : color="blue".
> Un nouveau texte en bleu s'affichera.
4. Dans le premier TextField, changer le `keyboardType="phone"` par `keyboardType="email"`.
> Avez-vous constatez le changement de votre clavier ?
5. Ajouter un `secure="true"` et un `hint="Votre mot de passe ici"` dans le second TextField.
> Voyez-vous un changement lorsque vous écrivez du texte ? Il est maintenant caché.
6. Ajouter après le Label "Date de naissance :" un _DatePicker_ contenant seulement les propriétés year, month et day et faire en sorte que lorsque la page se charge la fonction changeDatePicker s'active.
> Pour vous aidez voir https://v6.docs.nativescript.org/ui/components/date-picker#usage 

> Vous deviez avoir le même résultat que montrer sur le PowerPoint.
7. Aller sur **home/home-page.js**. Prendre exemple sur la fonction showStartDialog pour modifier la fonction onTap. 
Au lieu d'avoir un  alert("Button pressed !!"), vous devrez avoir une alerte personnalisé avec comme titre: `"Sauvegarde"`, comme message: `"Vous venez de sauvegarder"`, comme bouton ok: `"Super !"`, comme cancelable: `false` et comme message dans la console: `"Vous avez appuyer sur le bouton sauvegarder"`.

> Pour vous aidez voir https://v6.docs.nativescript.org/ui/components/dialogs#alert-dialog 

> Vous deviez avoir le même résultat que montrer sur le PowerPoint.

Bonne chance.

PS :
* Si vous ne voyez pas de changement n'hésitez pas à fermer et réouvrir l'application sur votre téléphone.
* Si le message d'alert, "C'est partie" vous gène, remplacez le label de l'étape 2 `<Label textWrap="true" text="Bienvenue à ce TP" color="blue" loaded="showStartDialog" />` par `<Label textWrap="true" text="Bienvenue à ce TP" color="blue"/>` en n'oubliant pas d'y remettre vos modifications.