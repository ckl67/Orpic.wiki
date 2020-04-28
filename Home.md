# Orpic

Orpic est l'acronyme pour **Or**i**c** et Raspberry **Pi**

![Orpic](http://christian.klugesherz.free.fr/wp-content/uploads/2020/02/orpic-01.png)

Ce projet va consister à développer un serveur WEB tournant sur Raspberry Pi (ou éventuellement autre machine Linux) permettant d'héberger des jeux pour Oric/ Oric Atmos au format TAP, puis de les convertir à la volée en fichier .wav, afin de les transférer vers l'Oric Atmos à partir de n'importe quel PC ou Smartphone

# Principe

Ci dessous le principe d'Orpic
![](http://christian.klugesherz.free.fr/wp-content/uploads/2020/04/Orpic-Principe-1024x644.png)

# Installation

## Introduction

Bien que le serveur Orpic puisse tourner sur n'importe quelle distribution Linux, je donne ici les recommandations pour l'installation cible: Raspberry

## Prérequis sur Raspberry

Git doit également être installé sur votre Raspberry

   sudo apt-get install git-core

## Installation Automatique

Par la suite, se placer au niveau /home et lancer la commande suivante qui va créer le répertoire Orpic.

    git clone https://github.com/ckl67/Orpic.git 
    _Va récupérer la version en cours de développement_

Pour maintenir à jour cette version, au niveau du répertoire Orpic, lancer

   cd Orpic
   git pull

Ci dessous les différentes étapes pour l'installation et le lancement.

   cd Orpic
   source orpic_intstall
   _(Cette commande va également activer l'environnement venv)_

![](http://christian.klugesherz.free.fr/wp-content/uploads/2020/04/Orpic-Install.png)

   source orpic_run
   (Avant de lancer cette commande vérifiez bien que l'environnement "venv" est bien activé.

![](http://christian.klugesherz.free.fr/wp-content/uploads/2020/04/Orpic-Run.png)
