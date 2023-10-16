

Description d'une activité d'informatique débranchée sur le thème des attaques par "canal auxiliaire".
Cette activité a été préparée lors de l’École sur la [médiation informatique de la SIF](https://www.societe-informatique-de-france.fr/ecole-mediation-scientifique-en-informatique/) en Juin 2018.  L'idée de l'activité a été proposée par Pascal Lafourcade et construite par Maude Pupin et Julien Narboux avec la participation de David Cachera et Cécile Pierrot.


# Matériel

* Le dessin d'un clavier numérique (voir ci-dessous).
* Éventuellement un objet pour indiquer qu'un code est faux (lampe rouge ou morceau de papier)  
* Un ordinateur pour la dernière partie en branchée.

# Déroulé de l'activité

## Introduction
On commence par la question: "Quelle est la différence entre un ordinateur et un humain ?"
On attend la réponse: "ordinateur rapide mais bête, humain intelligent mais lent".

"Bonjour, aujourd'hui vous allez ouvrir un coffre fort.
Pour la première étape, je vais remplacer le coffre fort en exécutant un programme pour vérifier si le code est correct.
Mais comme je suis un humain, je ne suis pas rapide alors allez lentement !
C'est une coffre fort mal conçu, vous allez donc peut-être pouvoir trouver la combinaison rapidement. Essayez !"

## Exploration du premier coffre

![Photo de l'activité](https://github.com/jnarboux/MediationInfoStrasbourg/raw/master/Attaques%20par%20canal%20auxiliaire/digicode-ecole-sif.jpg)

On choisit un code à quatre chiffres, on laisse les participants appuyer sur notre clavier en papier, **dès qu'un chiffre ** est faux on l'indique à l'aide d'un objet ou en faisant un bruit (La question se pose de savoir quel genre de digicode on simule, est-ce que l'on repart à zéro dès qu'un chiffre est faux ou est-ce qu'il faut un temps d'attente entre deux tentatives ?).

D'expérience avec des élèves de secondes, les participants vont vite commencer à explorer plusieurs code et trouver la solution.

![Photo du jeu](https://lh3.googleusercontent.com/pw/ADCreHd3tKVx9yN4x-tJMEZEvDI7YyM64QOYTJP9zZMT6ZSI_n32dslb050dOzLGG2f1YI51Aj7XMG5zqm6kKIzbKuhI4kGXV9MtjsNaWu2TLrL8fIIlNwSd5VTa4Gwrt0FKGzzBE1mZfNnLx0dagBxuuq0P_Q=w2174-h1630-s-no?authuser=0)


## Analyse de l'exploration du premier coffre.

Question: "Pourquoi ce coffre est mal conçu ?".
Réponse attendue: "Parce qu'il répond dès qu'un chiffre est faux sans attendre les quatre".

On peut continuer en demandant combien d'essais au maximum il faudra réaliser pour trouver le code.

Réponse attendue: En 4*10 essais on sera sûr d'avoir trouvé le code.

À mettre en opposition avec le nombre de propositions à faire si on n'avait aucune indication pendant la saisie, ce qui correspond au nombre de codes différents à quatre chiffres. Il faut aussi leur demander combien il y en a.
Pour aider on peut reformuler, "combien y a-t-il de possibilités pour le premier chiffre, etc."
Puis, s'ils ne trouvent toujours pas, on peut demander: "Jusqu'à quel nombre peut-on compter avec 4 chiffres ?"


## Exploration du deuxième coffre

![Image Scratch](https://github.com/jnarboux/MediationInfoStrasbourg/raw/master/Attaques%20par%20canal%20auxiliaire/scratch-digicode-screen.png)


"Ok, c'était facile ! Maintenant, je vais vous proposer un deuxième coffre pas très bien conçu non plus. À vous de trouver la combinaison."

![Programme Scratch ](https://github.com/jnarboux/MediationInfoStrasbourg/raw/master/Attaques%20par%20canal%20auxiliaire/scratch-digicode.png)

Ce coffre est matérialisé par un programme Scratch disponible 
[ici](https://scratch.mit.edu/projects/228338538/#player).

On ne montre pas le programme aux participants, le coffre doit rester une boite noire. Le code secret est la date de naissance d'Ada Lovelace, ça permet éventuellement de faire une parenthèse en posant la question "Qui était le premier programmeur ?".

Si les participants ne trouvent pas la faille, on peut donner une indication:
"Est-ce que tu as un chronomètre sur toi ?"

## Explications

"Ici notre exemple est simplifié pour que l'on puisse deviner le code en chronométrant grossièrement.
Mais dans la réalité ce genre de failles ont déjà été exploitées: on peut exploiter par exemple le temps de réponse d'un algorithme qui décide si un code est correct ou non pour obtenir de l'information sur ce code. On peut aussi exploiter la consommation électrique, toutes les instructions exécutées par une carte à puce ne consomment pas forcement la même quantité d'énergie.
Depuis que ce genre de failles est connu, on essaie de concevoir des puces qui consomment tout le temps la même quantité d'énergie. Pour plus d'informations voir l'article d'Hélène Le Bouder [Des attaques informatiques utilisant la physique](https://interstices.info/jcms/p_91127/des-attaques-informatiques-utilisant-la-physique)
"

# Retours d'expériences

On a testé avec une classe de seconde uniquement en débranché, sans l'application Scratch. Il fallait environ 15 minutes pour faire l'activité (sans le deuxième coffre).

On pourrait améliorer l'activité en essayant de ne pas utiliser d'ordinateur. Voici deux pistes non explorées:

1. Remplacer le programme Scratch par un objet avec un vrai clavier et une LED pilotés par un Arduino.
1. Présenter l'activité sous forme d'un tour de magie:
 *  Les participants choisissent un code à trois chiffres.
 *  Quand le magicien essaie un code, ils doivent exécuter à la main un petit programme.
Par exemple, le programme pourrait consister à dessiner des choses au moyens de feutres, le magicien ne voit pas les dessins mais uniquement les feutres utilisés, suivant les feutres utilisés on en déduirait le nombre de chiffres corrects.


On pourrait aussi prolonger l'activité en essayant d'expliquer le pipeline d'un microprocesseur à l'aide de jouets: une mini machine à laver, une mini-machine à sécher le linge vs une machine lavante - séchante.


### Liens:

* [Programme Scratch](https://scratch.mit.edu/projects/228338538/#player)
* [Wikipedia - Attaque par canal auxiliaire](https://fr.wikipedia.org/wiki/Attaque_par_canal_auxiliaire)
* [Article dans Interstices de Hélène Le Bouder](https://interstices.info/jcms/p_91127/des-attaques-informatiques-utilisant-la-physique)
