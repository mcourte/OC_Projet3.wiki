### Application HomeSkolar - Cahier des charges fonctionnel  

L'association HomeSkolar a pour but de mettre en relation des élèves en difficultés et des bénévoles à distance. Elle souhaite mettre en place un site web afin de faciliter ces échanges     

## Spécifications fonctionnelles
Le site web aura deux types d'utilisateurs différents : les <b>élèves</b> et les <b>bénévoles</b>. Le site web doit permettre de mettre en place 4 fonctions principales :   

* <b>L'authentification</b>  
Les utilisateurs doivent pouvoir créer un compte en tant qu'élève ou tuteur. Lorsqu'un élève créé un compte, un tuteur doit lui être attribué.
Ils doivent pouvoir changer leur mot de passe et leurs informations personnelles.   

* <b>La communication</b>    
Une plateforme d'échange doit être créer pour permettre la communication entre élève et tuteur. Chaque utilisateur peut envoyer recevoir et archiver des messages. Chaque nouveau message doit être notifié à l'utilisateur. Les messages importants doivent pouvoir être épinglés par les élèves.   

* <b> Le calendrier</b>   
Chaque utilisateur doit avoir accès à un calendrier où les rendez-vous entre élève et tuteur peuvent être planifiés.   

* <b> Les listes de tâches </b>  
Le site web doit permettre de stocker une liste de tâche à effectuer par l'élève choisie en amont par son tuteur. Cette liste de tâche doit être notifié à l'élève.
Élèves comme tuteur doivent pouvoir ajouter eux mêmes des tâches ou notes pour mémo.   


![Capture du 2023-10-12 15-08-37](https://github.com/mcourte/OC_Projet3/assets/127736499/a4d03a09-fea7-46d7-b90d-eb7acbcbbe29)



## Spécifications techniques

Le site sera réalisé à l'aide du <b>Framework Django</b>, c'est un un framework de développement web en Python, regroupant toutes les fonctions nécessaires pour créer une application complète et sécurisée. Il permet de couvrir à la fois la partie front-end et la partie back-end d'un projet.  
Ce framework, en libre-accès est très complet et facilite le codage.   

* <b>Front-end </b>  
Pour générer les pages HTMLdu site de HomeSkolar, nous utiliserons <u>[Django Bootstrap](https://data-flair.training/blogs/django-bootstrap/)</u>.  
Il est également à noter qu'il est possible de télécharger des [templates](https://adminlte.io/blog/django-website-templates/) déjà existants, que l'on peut modifier suivant vos envies et besoins.     

* <b>Back-end : </b>  
Le site sera réalisé à l'aide du <b>Framework Django</b>, la partie base de données sera écrite avec <b>MySQL</b>.
Django permet la gestion et le routage des URL ainsi que le traitement des requêtes HTTP (Django Url Dispatcher) . Django permet d'organiser et de nommer les URL comme on le souhaite, ils devront être nommer de manière simple et claire, afin de faciliter leurs compréhension et utilisation. Les bases de données seront créer et gérer par les modèles de données Django (Django ORM).
Fonction à utiliser : `django.db.models.Model`   

   * <b>Authentification :</b>  
Il est très facile de créer des comptes utilisateurs avec Django. Django permet également de donner des Permissions et Autorisations différentes suivant les types d'utilisateurs, ce qui nous permettra de donner facilement des droits et accès différents aux Élèves et aux Tuteurs. Chaque utilisateur doit pouvoir mettre à jour ses informations personnelles facilement et quand il le souhaite.
Le système d'authentification de Django intègre également la possibilité aux utilisateurs de changer de mot de passe.  
Un tuteur peut avoir plusieurs élèves. 
Fonction à utiliser : `django.contrib.auth`     

       - Nom  
       - Prénom  
       - Email  (identifiant de connexion)
       - Mot de passe  (identifiant de connexion)
       - Élève/Tuteur  

![authentification](https://github.com/mcourte/OC_Projet3/assets/127736499/360b361b-2f4d-473c-a14c-c8db41c8d733)

   * Fonctionnalités à ajouter après discussion avec le client :  
       - Suppression d'un compte  

   * <b>Communication / Système de messagerie :</b>  
Le site web doit permettre aux utilisateurs de communiquer entre eux. Un système de messagerie instantanée doit être mis en place, et l'historique doit être gardé, avec une option pour les élèves qui doit leur permettre d'épingler les messages qu'ils trouvent important.
Django-channels sera utilisé pour cette partie. Il permet de gérer les connexions de type WebSocket en plus des HTTP classique.     
       - Contenu du message  
       - Date et heure d'envoi  
       - Épinglé  
![messagerie](https://github.com/mcourte/OC_Projet3/assets/127736499/4bf63ddd-0eb0-4888-b2c5-868dc29407a6)

   * <b>Calendrier :</b> 
Le calendrier doit permettre un visuel sur le mois en cours, de voir les rendez-vous à venir et les Tuteurs doivent pouvoir créer des rendez-vous de suivi avec leurs élèves. Python propose un modèle d'import de calendrier HTML. Le framework Django possède des packages qui permettent de gérer facilement les fonctionnalités d'un calendrier. L'ajout d’événements et de rendez-vous pourra se faire via un formulaire.      

       - Rendez-vous/Evènement
       - Date & heure de début
       - Date & heure de fin
       - Lieu  

![calendrier](https://github.com/mcourte/OC_Projet3/assets/127736499/0f03630b-011f-4a32-aa4d-69b29fcd133f)

   * <b>Gestion des listes de tâches :</b>  
Les tuteurs doivent pouvoir créer des listes de tâches pour leurs élèves. Ces listes doivent être créer directement sur le site, et doivent pouvoir être stockées et archivées. Chaque utilisateur (tuteur ou élève) doit pouvoir se créer ses propres tâches ou mémo personnels dans cet onglet.   
     - Tâches  
     - Date & heure de création  

![tâches](https://github.com/mcourte/OC_Projet3/assets/127736499/be0e02ae-05c7-4d68-82a8-8e595a05b740)

   * Fonctionnalités à ajouter après discussion avec le client : 
       - Modification d'une tâche    
       - Suppression d'une tâche   

   * <b>Envoi de notifications :</b>    
Django possède un "signal dispacher", <u>Django Signals</u>, qui permet d'envoyer une notification à des utilisateurs lorsque certaines actions ont eu lieu. Dans le cas de HomeSkolar,cela se traduira par l'envoi d'un mail à l'élève lorsque son tuteur lui a envoyé un message, rajouter une tâche ou créer un rendez-vous/événement dans le calendrier.  
Fonction à utiliser: `django.db.models.signals`  






## Diagramme de classes
Le diagramme doit utiliser la nomenclature UML. Inclure chaque classe obligatoire pour l’application. Assurez-vous qu’il est extensible pour favoriser l’évolutivité.


