# Mon Cockpit

Ton tableau de bord perso pour le PC et le téléphone : tâches, habitudes, agenda, focus, sport, notes, musique. Tes données restent chez toi, sur ton PC.

## Installer sur le PC (Windows 10 ou 11)

1. Télécharge **[CockpitSetup.exe](https://github.com/Zarrok01/cockpit/releases/latest/download/CockpitSetup.exe)**.
2. Double-clique sur le fichier.
3. Windows affiche sans doute une alerte bleue, « Windows a protégé votre ordinateur ». C'est normal : l'installeur n'est pas signé par un éditeur payant. Ce n'est pas un virus. Deux clics suffisent :

   **① Clique sur « Informations complémentaires »**, le lien sous le texte.

   ![Alerte bleue de Windows : le lien « Informations complémentaires » est entouré](alerte-windows-1.svg)

   **② Clique sur « Exécuter quand même »**, le bouton qui vient d'apparaître.

   ![Même alerte : le bouton « Exécuter quand même » est entouré](alerte-windows-2.svg)

4. Laisse les cases cochées, puis clique sur **Installer**. Aucun mot de passe administrateur n'est demandé.

Cockpit s'ouvre. Ensuite, tu le retrouves dans le menu Démarrer : **Mon Cockpit**. À la fin de l'accueil, tu peux **importer tes tâches** (Todoist, Google Tasks, Google Keep, Microsoft To Do) ou **relier ton téléphone**.

### Vérifier le fichier (facultatif)

Chaque version publie l'empreinte SHA-256 de `CockpitSetup.exe` dans sa note de version. Pour comparer, ouvre PowerShell dans ton dossier Téléchargements et tape :

```powershell
Get-FileHash .\CockpitSetup.exe
```

Les deux suites de chiffres et de lettres doivent être identiques. Sinon, supprime le fichier et télécharge-le à nouveau.

## Ce que tu y trouves

- **Aujourd'hui** : tes priorités, ta journée, la météo, et deux cartes à ajouter (**Personnaliser › Ajouter**) : « Que faire maintenant ? » propose les tâches qui tiennent avant ton prochain rendez-vous, et « Mes objectifs » suit tes progrès.
- **Sport**, en six onglets : Aperçu, Entraînement, Programme, Progrès, Bibliothèque, Journal. Un coach compose ta semaine et t'explique chaque changement (voir plus bas).
- **Tâches, Agenda, Habitudes, Focus, Notes, Listes, Recettes, Musique, Résumés** : chaque écran a sa couleur.
- **Automatisations** (Réglages), éteintes au départ : par exemple, cocher ton habitude Sport à la fin d'une séance.
- Sur le téléphone, une barre en bas : Accueil, Tâches, Agenda, Sport et **Modules** pour tout le reste.

## Le Sport

**Ton coach de la semaine.** Active-le dans **Sport › Programme › Mon coach** : objectif, nombre de séances, durée, matériel. Il prépare ta routine par cycles de quelques semaines. Ensuite, il l'ajuste d'après tes séances : variante plus dure quand un exercice est acquis, séries en plus pour un muscle en retard, séance manquée déplacée, séance express quand l'agenda est plein. Chaque changement dit pourquoi, avec sa source, et se refuse d'un clic.

![Ta semaine : les 7 jours, les séries prévues par muscle et ce qui change](sport-semaine.jpg)

![La séance du jour et la carte du coach](sport-coach.jpg)

**La séance en plein écran** sur le PC : série par série, repos en anneau, échauffement et retour au calme guidés, puis un bilan. Quand tu réussis toutes les séries d'un exercice, la cible monte d'une répétition par série la fois suivante.

![Écran de départ d'une séance : les exercices, les cibles et les options](sport-seance.jpg)

**Sur le téléphone**, le même coach, et la séance se pilote aussi à distance quand elle tourne sur le PC.

<img src="sport-telephone.jpg" alt="Ta semaine sur le téléphone" width="320">

## Relier ton téléphone

Dans Cockpit : **Réglages › Synchro avec le PC › Relier un téléphone**. L'assistant connecte Tailscale (gratuit), rend Cockpit accessible à tes seuls appareils, puis affiche deux QR codes : le premier installe Tailscale sur le téléphone, le second relie Cockpit. Le guide (**Ouvrir le guide**) détaille chaque étape, sur Android comme sur iPhone.

## Près de l'horloge

Quand tu fermes sa fenêtre, Cockpit reste près de l'horloge pour la synchro du téléphone et les rappels de tes tâches. Clic droit sur son icône : **Ouvrir Cockpit**, **Panneau**, **Dock** ou **Quitter Cockpit**.

## Mises à jour

Cockpit se met à jour tout seul : la nouvelle version se télécharge en fond, son empreinte est vérifiée, puis elle s'installe quand tu fermes la fenêtre de Cockpit, ou au prochain démarrage du PC. Une carte « Quoi de neuf » te présente ensuite les nouveautés. Tes données restent.

Tu préfères décider toi-même ? **Réglages › Version et mises à jour › Installer les mises à jour toutes seules : Non**. Cockpit te préviendra alors, et tu cliqueras sur **Mettre à jour**.

## Tes données

- Elles restent sur ton PC et ton téléphone, sans compte ni serveur.
- Une sauvegarde est faite chaque jour, et chaque semaine Cockpit vérifie qu'elle se restaure bien.
- Tu peux chiffrer les copies de sauvegarde, avec une phrase secrète et une clé de secours : **Réglages › Données › Chiffrer les copies de sauvegarde**.

## Désinstaller

Va dans **Paramètres Windows › Applications › Mon Cockpit › Désinstaller**. Windows te demande s'il faut aussi supprimer tes données. La réponse par défaut est non.

---

Ce dépôt sert uniquement à distribuer l'installeur. Le code source n'y est pas publié.
