### Application HomeSkolar - Cahier des charges fonctionnel  

L'association HomeSkolar a pour but de mettre en relation des élèves en difficultés et des bénévoles à distance. Elle souhaite mettre en place un site web afin de faciliter ces échanges  

## Spécifications fonctionnelles
Le site web aura deux types d'utilisateurs différents : les élèves et les bénévoles. Le site web doit permettre de mettre en place 4 fonctions principales : 
*  <b>L'authentification</b>  
Les utilisateurs doivent pouvoir créer un compte en tant qu'élève ou tuteur. 
Ils doivent pouvoir changer leur mot de passe et leurs informations personnelles.

*  <b>La communication</b>    
Une plateforme d'échange doit être créer pour permettre la communication entre élève et tuteur. Chaque utilisateur peut envoyer recevoir et archiver des messages. Chaque nouveau message doit être notifié à l'utilisateur. Les messages importants doivent pouvoir être épinglés.
* <b>Calendrier</b>   
Chaque utilisateur doit avoir accès à un calendrier où les rendez-vous entre élève et tuteur peuvent être planifiés.
* <b>Correspondance</b>  
Le site web doit permettre de stocker une liste de tâche à effectuer par l'élève choisie en amont par son tuteur. Cette liste de tâche doit être notifié à l'élève.
Élèves comme tuteur doivent pouvoir ajouter eux mêmes des tâches ou notes pour mémo.

## Spécifications techniques

Le site sera réalisé à l'aide du <b>Framework Django</b>, c'est un un framework de développement web en Python, regroupant toutes les fonctions nécessaires pour créer une application complète et sécurisée. Il permet de couvrir à la fois la partie front-end et la partie back-end d'un projet.  

* <b>Front-end </b>  
Pour générer les pages HTMLdu site de HomeSkolar, nous utiliserons <u>Django Templates</u>.  
Il est à noté qu'il est possible de télécharger des [templates](https://adminlte.io/blog/django-website-templates/) déjà existants, que l'on peut modifier suivant vos envies et besoins.  

* <b>Back-end : </b>  
Le site sera réalisé à l'aide du <b>Framework Django</b> et <b>MySQL</b> pour la partie base de données.

Fonctionnement Technique : Django gère le routage des URL et le traitement des requêtes HTTP.Le modèle de données Django est utilisé pour définir la structure de la base de données.

* Système de messagerie :  
Technologies Utilisées : django-channels: Pour la gestion de la communication en temps réel, notamment pour la messagerie instantanée entre élèves et tuteurs bénévoles.
Fonctionnement Technique : Django Channels epour gérer les WebSocket et la communication en temps réel entre les utilisateurs.
* Authentification :  
Il est très facile de créer des comptes utilisateurs avec Django. Django permet également de donner des Permissions et Autorisations différentes suivant les types d'utilisateurs, ce qui nous permettra de donner facilement des droits et accès différents aux Élèves et aux Tuteurs.  
Le système d'authentification de Django intègre également la possibilité aux utilisateurs de changer de mots de passe.  
Fonction : django.contrib.auth  

* Calendrier : 
Technologies Utilisées : packages Django existants pour gérer les fonctionnalités de calendrier
Fonctionnement Technique : Intégration d'un package Django de calendrier pour la gestion des rendez-vous et des tâches
* Système de messagerie :  
Technologies Utilisées : django-channels: Pour la gestion de la communication en temps réel, notamment pour la messagerie instantanée entre élèves et tuteurs bénévoles.
Fonctionnement Technique : Django Channels epour gérer les WebSocket et la communication en temps réel entre les utilisateurs.
* Envoi de notifications :  
Django possède un "signal dispacher", <u>Django Signals</u>, qui permet d'envoyer une notification à des utilisateurs lorsque certaines actions ont eu lieu. Dans le cas de HomeSkolar,cela se traduira par l'envoi d'un mail à l'élève lorsque son tuteur lui a envoyé un message, rajouter une tâche ou créer un rendez-vous/événement dans le calendrier.
Fonction : django.db.models.signals

.







## Diagramme de classes
Le diagramme doit utiliser la nomenclature UML. Inclure chaque classe obligatoire pour l’application. Assurez-vous qu’il est extensible pour favoriser l’évolutivité.


