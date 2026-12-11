# Cadre de la mission – Reconnaissance passive Fictia SAS

## Qui autorise
Fictia SAS, Direction des systèmes d'information.
Signataire : Sarah Benali, DSI. Lettre de mission du 07/12/2026.
Prestataire : équipe B2 Cybersécurité, sous la responsabilité de l'enseignant.

## Périmètre
- Entité : Fictia SAS et ses salariés, dans leur rôle professionnel uniquement.
- Domaine : fictia.example et tous ses sous-domaines.
- Adresses IP : celles qui hébergent ces sous-domaines.

## Hors périmètre
- Toute autre entité, même au nom proche (filiales non citées, homonymes).
- La vie privée des salariés (famille, loisirs, adresses personnelles).

## Méthode autorisée
Collecte PASSIVE uniquement : certificats (CT), DNS passif, RDAP,
bases de bannières, archives, réseaux sociaux publics, dépôts de code publics.

## Interdits
1. Aucune interaction directe avec les systèmes de Fictia
   (scan de ports, connexion, requête vers une page d'administration).
2. Aucun test d'identifiants et aucune utilisation d'un secret découvert.
3. Aucun contact avec les salariés (message, appel, faux profil, hameçonnage).

## Si je tombe sur un mot de passe ou un secret
On arrête, on n'utilise pas, on ne recopie pas la valeur
(on note seulement son type et où il se trouve), on prévient
immédiatement l'enseignant, qui prévient le commanditaire.

## Traçabilité et conservation
Chaque consultation est notée dans journal.csv (date/heure, source,
fichier ou requête, résultat, confiance). Données supprimées à la fin du module.

## Priorités si j'étais la DSI
## Priorités si j'étais la DSI
1. **La recette staging-nexusops (E1, E2, E4).** Un mot de passe de base de données
   est lisible dans un dépôt public, et la base PostgreSQL qu'il protège est ouverte
   sur Internet, à côté d'un Jenkins obsolète : c'est un chemin d'attaque complet,
   sans compétence particulière. Changer le mot de passe aujourd'hui, fermer les
   ports 5432 et 8080, purger l'historique git.
2. **Grafana 8.3.0 (E3).** Une faille publique permet de lire des fichiers du
   serveur sans compte. Mise à jour immédiate et accès via VPN uniquement.
3. **L'usurpation de Fictia (E6, E7).** Avec DMARC en p=none et un sous-domaine
   récupérable, un attaquant peut envoyer de faux e-mails ou héberger une fausse
   page sous le nom de Fictia, auprès de ses salariés et de ses 120 clients.
   Passer DMARC en reject et supprimer le CNAME de shop.