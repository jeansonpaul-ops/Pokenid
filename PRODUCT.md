# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Paul et ses amis adultes, fans de Pokémon. Ils jouent surtout par petites visites de quelques minutes sur mobile, plusieurs fois par jour (nourrir, laver, envoyer en voyage ou en expédition), et aussi sur ordinateur, avec le jeu ouvert à côté du travail. Le jeu est partagé entre amis, à petite échelle.

## Product Purpose

PokéNid est un jeu façon Tamagotchi avec des Pokémon. On fait éclore un œuf, puis on s'occupe de son compagnon au fil des jours. Le lien se construit dans la durée et permet l'évolution. Autour de ce lien : collection (Pokédex, succès), captures pendant les voyages, pension, combats et duels entre amis, mini-jeux.

Le jeu réussit si les amis reviennent chaque jour par plaisir, sans corvée, et s'en parlent entre eux.

## Positioning

Le Pokémon vit vraiment en ton absence : ses besoins évoluent avec le temps réel, et les décisions se prennent sur plusieurs jours, pas en une session. Par-dessus, il y a une couche sociale entre amis (duels, amis, idées proposées par les joueurs), le tout dans un projet gratuit et sans publicité.

## Operating Context

- Jeu web installable (PWA) en français, hébergé sur GitHub Pages : https://jeansonpaul-ops.github.io/Pokenid/
- Comptes et sauvegarde dans le cloud via Firebase (Firestore), avec une sauvegarde locale.
- Sur téléphone, une navigation en bas d'écran ; sur ordinateur, une navigation latérale avec l'appareil (l'écran LCD façon console) au centre.
- Les changements de chaque jour sont annoncés aux joueurs dans la fenêtre « Nouveautés ».
- Une boîte à idées permet aux joueurs de proposer des améliorations.

## Capabilities and Constraints

- Faits techniques actuels : un seul fichier `index.html`, plus `config.json` (réglages centraux), `sw.js`, `manifest.webmanifest` et des icônes. Ce n'est pas un engagement figé.
- Terminologie du jeu : compagnon, lien, pension, expédition, voyage, région d'Aubeval, Nouveautés.
- Les sprites Pokémon viennent du projet PokéLabel de Paul.
- Les lieux, régions et décors sont originaux (région d'Aubeval avec ses noms inventés). Aucune carte, ville ou bâtiment des jeux officiels n'est reproduit, même de façon déguisée.
- Les besoins et les délais (repas, évolutions, voyages par jour) se règlent dans `config.json` et dans le code.

## Brand Commitments

- Nom : PokéNid. Logo : `logo.png`.
- Langue : français.
- Gratuit et sans publicité : pas d'achat ni de pub, ni maintenant ni plus tard.
- L'esprit Tamagotchi est un engagement : le Pokémon vit en ton absence et le lien se construit sur plusieurs jours.

## Evidence on Hand

- Le jeu en ligne et son historique de Nouveautés dans `index.html`.
- Aucun témoignage, chiffre d'audience ou avis de joueur n'est enregistré : ne pas en inventer.

## Product Principles

1. Le temps réel est le cœur du jeu : chaque fonction doit renforcer le lien qui se construit sur plusieurs jours, pas le contourner.
2. Une visite de quelques minutes doit suffire. Les actions du quotidien s'atteignent sans chercher ni faire défiler.
3. Ce qui se partage entre amis (duels, découvertes, idées) prime sur la compétition anonyme.
4. Gratuit et honnête : pas de pub, pas de mécanique d'achat déguisée.
