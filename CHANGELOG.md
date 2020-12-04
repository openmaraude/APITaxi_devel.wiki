# Changelog

Terminologie utilisée dans le changelog : 

* **applicatif chauffeur**: application utilisée par le chauffeur du taxi pour envoyer sa géolocalisation en temps réel à l'API le.taxi et répondre aux demandes de courses.
* **applicatif client**: application utilisée par un client souhaitant commander un taxi.
* **ZUPC**: Zone Unique de Prise en Charge, c'est à dire la zone sur laquelle un taxi est autorisé à prendre un client sur la voie publique sans justifier d'une réservation préalable.

## En cours de développement

...

## 04/12/2020

#### Réduction du timeout de la double confirmation

L'applicatif client effectue une demande de course que le taxi accepte. Le statut de la course est `accepted_by_taxi`. Auparavant, l'applicatif client avait 60 secondes pour confirmer la demande du client. Suite aux demandes de plusieurs fournisseurs d'applicatif client, ce délai a été réduit à 20 secondes afin de ne pas faire patienter le taxi trop longtemps et d'augmenter la fiabilité de la prise en charge.

## 01/12/2020

#### Applicatif client: ajout du paramètre `session_id` lors de la création d'une course

Un utilisateur souhaitant commander un taxi effectue une demande sur son applicatif client. Cet applicatif peut effectuer plusieurs requêtes à l'API le.taxi afin de trouver un taxi qui puisse répondre à la demande de course. On parle de "session" pour désigner toutes les requêtes effectuées pour répondre à la demande de l'utilisateur.

L'endpoint d'API `POST /hails` permet d'effectuer une demande de course. Cet appel nécessite plusieurs paramètres, dont l'identifiant du client effectuant la course. La réponse retournée contient un `session_id`. Les futurs appels à `POST /hails` pour ce client peuvent fournir ce même `session_id`.

Si le `session_id` n'est pas fourni et qu'une demande de course a été effectuée par le client moins de cinq minutes auparavant, le `session_id` de la course précédente est retourné.

Cet identifiant de session nous permet de créer des tableaux de bord.

#### Applicatif chauffeur: bugfix sur mymap

mymap est l'outil de visualisation des taxis, disponible sur https://dev.api.taxi/mymap/ pour l'environnement de développement et https://api.taxi/mymap/ pour l'environnement de production.

Il arrivait que le nombre de taxis connectés dans la ZUPC soit faux. Le problème est désormais corrigé.