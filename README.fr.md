# Cavalera Link

[English](README.md) · **Français** · [Español](README.es.md)

L'application compagnon de **Star Citizen** sur votre second écran. Pendant que vous jouez, elle affiche en direct votre personnage, votre vaisseau, vos contrats et ce qui compte sur le moment. Pensée pour la Corsair Xeneon Edge (écran tactile 2560 x 720), elle fonctionne aussi sur n'importe quel autre écran, en largeur ou en hauteur.

**Gratuite. Windows. En français, anglais et espagnol.**

**[Télécharger l'installeur](https://cavalera.news/link?lang=fr)** · [En savoir plus sur cavalera.news/link](https://cavalera.news/link?lang=fr)

## Ce qu'elle fait

- **À pied** : signes vitaux, équipement et votre personnage en 3D.
- **En vol** : votre vaisseau en 3D, boucliers, carburant, saut quantique et son coût avant de sauter.
- **Commandes** : des boutons qui envoient des commandes au jeu, et des écrans multifonctions.
- **Préparation** : carte, contrats, routes commerciales, crafting, minage, butin et actualités.
- **À plusieurs** : amis, groupes, escouades et opérations, avec un compte Discord.
- **À votre goût** : déplacez, redimensionnez, ajoutez ou masquez les widgets, créez vos écrans et votre thème.

## D'où viennent les données

De la télémétrie du jeu (Alpha 5.0 et suivantes), de son fichier `Game.log` et de données extraites des fichiers du jeu. Quand le jeu ne transmet pas une information, l'application le dit au lieu de deviner.

L'application peut activer la télémétrie pour vous. Elle garde une copie datée de votre `USER.cfg`.

## Ce qui quitte votre PC

Vos données de jeu sont lues et traitées sur votre PC. L'application contacte d'autres services dans ces cas :

| Quand | Ce qui est envoyé | À qui |
|---|---|---|
| Au lancement, puis toutes les heures | un identifiant d'installation tiré au hasard, la version et le canal de mise à jour, le code de votre thème si vous en avez un, et votre pseudo en jeu | cavalera.news |
| Quand vous utilisez les actualités, la recherche, les prix, les cartes ou les mises à jour | la demande elle-même, par exemple l'objet recherché | cavalera.news |
| Si vous reliez Discord et utilisez Social | votre situation en jeu : lieu, vaisseau, santé ou contrat. Vous choisissez qui voit quoi dans **Partage** | cavalera.news |
| Quand les actualités montrent une vidéo ou un stream | la demande de l'image d'aperçu | YouTube ou Twitch |
| Si vous envoyez un signalement ou une question | votre texte, la version de l'application et, pour un signalement, le journal de l'application autour du moment, plus ce que vous cochez ou joignez : valeurs brutes du jeu, captures d'écran. Vous pouvez lire le contenu exact avant l'envoi | cavalera.news. L'équipe le lit dans un salon Discord privé |
| Si vous laissez **Réponse par l'assistant IA** activé au moment de l'envoi | votre texte, l'extrait du journal, un résumé des données jointes et vos captures | Anthropic (Claude), qui rédige la réponse |
| Si vous ajoutez votre propre clé d'IA | ce que vous demandez à l'assistant et les données de l'opération dont il a besoin, pseudos en jeu des membres compris | le fournisseur que vous avez choisi (OpenAI, Claude, Gemini ou Grok) |

- Tant que vous ne changez rien, un groupe que vous rejoignez voit votre santé, votre lieu, votre vaisseau et votre contrat. Vos amis voient que vous êtes en ligne, votre système stellaire et votre vaisseau. Vos organisations voient que vous êtes en ligne et votre système stellaire.
- L'état partagé par Social est effacé 15 minutes après votre dernier envoi.
- Aucune adresse IP n'est enregistrée avec votre installation.
- Les pseudos des autres joueurs que l'application lit dans `Game.log` restent sur votre PC.
- Les signalements, conversations et captures sont effacés 30 jours après la fermeture du ticket, 180 jours après l'envoi au plus tard, ou dès que vous appuyez sur **Effacer**. Les copies sur Discord partent avec.
- La lecture d'écran pour le minage est désactivée par défaut et se fait sur votre PC. Aucune image n'est enregistrée ni envoyée.

## Aucun coût caché

L'application est gratuite. L'assistant des opérations est facultatif et ne marche qu'avec votre propre clé d'IA. Les réponses à vos signalements et questions ne vous coûtent rien, et vous pouvez refuser l'IA avant l'envoi.

## Aide et retours

Pour signaler un souci ou poser une question, utilisez le bouton en bas à gauche de l'application, ou Ctrl + Maj + F9 en jeu pour marquer l'instant. Vous lisez la réponse et continuez la conversation dans **Réglages, Aide et debug**. Une IA rédige les réponses ; vous pouvez demander un humain à tout moment.

Si l'application n'affiche aucune donnée en direct, cliquez sur l'état de connexion en haut de l'application : il indique ce qui manque. Si le bouton **Copier le diagnostic** est présent, envoyez-nous ce texte avec une description de ce que vous avez vu.

## Mentions légales

Outil de fan non officiel, ni affilié à Cloud Imperium Games ni approuvé par elle. Star Citizen®, Roberts Space Industries® et Cloud Imperium® sont des marques de Cloud Imperium Rights LLC ; les vaisseaux, leurs modèles, les noms et tous les autres contenus du jeu appartiennent à Cloud Imperium Rights LLC et Ltd.
