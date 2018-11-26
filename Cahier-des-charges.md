# Cahier des charges

Notre projet consiste à traduire un sous-ensemble du langage Bash vers du C. Il sera réalisé en Python.

## Définition précise du projet

Nous réalisons donc un compilateur. Le langage source est Bash et la langage cible est C. Les fonctionnalités supportées du langage source sont les suivantes :

* echo [contenu]
* [Variables gloables](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-5.html)
* [Conditions simples if .. then .. fi, if .. then .. else .. fi](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-5.html)
* [Boucles for, while et until](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-7.html)
* [Redirection de flux stdout, stderr, file](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-3.html)
* Arithmétique de base (+, -, *, /)
* [fonctions sans paramètres](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-8.html)

## Contraintes

L'architecture du projet sera semblables aux TPs réalisés dans le cadre du cours de compilateur. Il sera donc articulé sous forme de modules s'utilisant les uns les autres. Nous utiliserons PLY pour les analyseurs et le module AST pour la représentation de l'arbre ainsi que sa couture.

Il sera fonctionnel sous Windows et Linux.