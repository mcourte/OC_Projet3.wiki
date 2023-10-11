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

##Spécifications techniques

Le site sera réalisé à l'aide du Framework Django.

Backend (Serveur Web et Base de Données)
Technologies Utilisées : Django: Utilisé comme framework web pour le backend et MySQL pour la base de données
Fonctionnement Technique : Django gère le routage des URL et le traitement des requêtes HTTP.Le modèle de données Django est utilisé pour définir la structure de la base de données.
Frontend (Interface Utilisateur)
Technologies Utilisées :Django Templates pour générer les pages HTML du site.
Fonctionnement Technique : Les templates Django pour générer les pages web et afficher les données.
Communication en Temps Réel :
Technologies Utilisées : django-channels: Pour la gestion de la communication en temps réel, notamment pour la messagerie instantanée entre élèves et tuteurs bénévoles.
Fonctionnement Technique : Django Channels epour gérer les WebSocket et la communication en temps réel entre les utilisateurs.
Authentification :
Technologies Utilisées : Django's built-in authentication system: Pour l'authentification des utilisateurs.
Fonctionnement Technique :Le système d'authentification intégré de Django pour gérer l'inscription, la connexion et la gestion des comptes utilisateur.
Calendrier : 
Technologies Utilisées : packages Django existants pour gérer les fonctionnalités de calendrier
Fonctionnement Technique : Intégration d'un package Django de calendrier pour la gestion des rendez-vous et des tâches
Notifications : 
Technologies Utilisées : Django Signals: gestion des notifications personnalisées lors d'actions spécifiques, par exemple, l'envoi d'e-mails lors de l'attribution de tâches.
Fonctionnement Technique : Mise en place de notification Django pour créer des mécanismes de notification personnalisés en réponse à certaines actions de l'utilisateur.


Pour chaque technologie, précisez la raison pour laquelle vous l’avez choisie (plutôt qu’une autre) et son rôle pour le projet.

##Diagramme de classes
Le diagramme doit utiliser la nomenclature UML. Inclure chaque classe obligatoire pour l’application. Assurez-vous qu’il est extensible pour favoriser l’évolutivité.


