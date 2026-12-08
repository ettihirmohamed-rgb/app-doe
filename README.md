# DOE Photos – appli de dossiers photo

Appli web installable sur l'écran d'accueil du téléphone. Elle fonctionne hors ligne : les dossiers
sont enregistrés sur le téléphone, puis envoyés automatiquement dès que le réseau revient.

## 1. Mise en ligne (obligatoire)

Une appli installable doit être servie en **HTTPS** (ouvrir le fichier directement ne suffit pas).

Option simple et gratuite : **GitHub Pages**
1. Créez un dépôt GitHub (ex. `app-doe`) et envoyez-y tous les fichiers de ce dossier.
2. Dépôt → *Settings* → *Pages* → *Build and deployment* : source « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. L'adresse sera du type `https://VOTRE-NOM.github.io/app-doe/`.

## 2. Installation sur le téléphone

- **Android (Chrome)** : ouvrir l'adresse → menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».
- **iPhone (Safari)** : ouvrir l'adresse → bouton Partager → « Sur l'écran d'accueil ».

## 3. Adresse d'envoi (à configurer)

Dans l'appli : *Réglages d'envoi* → coller l'adresse qui recevra les dossiers.
L'adresse à coller est celle d'un **script Google Apps Script** (fichier `apps-script-Code.gs`, mode d'emploi
en tête de fichier). Le PDF est envoyé par e-mail à l'adresse du destinataire saisie dans l'appli.
Si l'envoi échoue (pas de réseau), le dossier reste en attente et sera renvoyé automatiquement.

## 4. Fonctionnement hors ligne

- L'appli reste disponible sans réseau (fichiers mis en cache au premier chargement).
- Les dossiers et photos sont stockés dans le navigateur du téléphone.
- L'envoi est tenté : au retour du réseau, à l'ouverture de l'appli et toutes les minutes.
- Un dossier envoyé reste visible dans la liste (PDF et Word téléchargeables).

## Limites connues

- Sur iPhone, l'envoi n'a lieu que lorsque l'appli est ouverte (iOS ne permet pas l'envoi en arrière-plan).
- Les données sont liées au navigateur : supprimer les données du site ou désinstaller le navigateur efface les dossiers non envoyés. Pensez à vérifier l'envoi.
- Le Word est au format .doc (ouvert par Word).
- Les dossiers doivent être réellement vérifiés (format et contenu) avant transmission aux clients.
