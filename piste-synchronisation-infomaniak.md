# Piste : transfert des projets entre la tablette et le PC par l'hébergement Infomaniak

> Note du 23/11/2026, à reprendre **après les essais de la synchronisation de TodoT** (lot 3), qui
> validera le même mécanisme (serveur PHP, connexion, sauvegardes) sur des données simples.
> Rien n'est décidé ni réalisé.

## Besoin

- **Tablette** sur chantier : pose des remarques, photos.
- **PC** au bureau : rapports, corrections, suivi des points après les retours des entreprises.
- Un seul utilisateur, **jamais deux appareils en même temps** sur un même projet.

Aujourd'hui, les données sont propres à chaque appareil. Solution d'attente : exporter le `.zip` du
projet dans kDrive, puis l'importer sur l'autre appareil. Attention : l'import **remplace** le projet,
donc les modifications faites entre-temps sur l'appareil de destination sont perdues.

## Pourquoi pas une synchronisation remarque par remarque

- **Numérotation** : les numéros de remarques (et de rapports, et les indices de plans) sont continus et
  jamais réutilisés. Deux appareils qui travaillent chacun de leur côté attribueraient les mêmes numéros.
- **Poids** : plans PDF et photos font plusieurs Mo ; une fusion fine serait lourde à écrire et à
  maintenir.

Pour cet usage (un appareil à la fois), ce n'est pas nécessaire.

## Principe retenu : transfert du projet entier

Le projet entier (le `.zip` de l'export actuel) est envoyé au serveur et récupéré par l'autre appareil.

- **À l'ouverture d'un projet** (avec réseau) : si le serveur a une version plus récente, elle est
  récupérée d'office.
- **Après une modification, ou en quittant le projet** : envoi au serveur ; sans réseau (chantier),
  l'envoi attend le retour du réseau.
- **Protection essentielle : refus d'un envoi dépassé.** Chaque version du projet porte un numéro.
  L'appareil envoie le numéro de la version dont il est parti ; si le serveur en a une plus récente,
  il refuse, et l'application prévient (« ce projet a été modifié sur un autre appareil depuis ») sans
  rien remplacer sans accord. C'est ce qui protège les données en cas d'oubli.

**Seule habitude à prendre** : ouvrir le projet sur la tablette avant de partir du bureau (ou là où il y
a du réseau), pour partir avec la dernière version.

**Risque couvert** : le soir, le PC passe des remarques en « levée » ; le lendemain, la tablette part sans
avoir récupéré le projet et pose de nouvelles remarques. Sans protection, son envoi écraserait les levées
et reprendrait des numéros déjà donnés ; avec le refus de l'envoi dépassé, il est bloqué et signalé.

## Points à trancher

1. **Hébergement de RepeR** : rester sur GitHub Pages (il faut alors autoriser l'échange entre les deux
   sites, CORS) ou déménager chez Infomaniak. Déménager change l'adresse : les données des appareils y
   sont liées, il faudrait tout exporter, réimporter et réinstaller l'application.
2. **Mot de passe** : le même que TodoT, ou un autre.
3. **Sauvegardes sur le serveur** : combien de versions garder par projet (plans et photos pèsent lourd).
4. **Transfert automatique** (comme décrit ci-dessus) **ou boutons** « envoyer » et « récupérer ».
5. **Sécurité** : plans et photos de chantiers réels sur le serveur. Accès protégé par mot de passe,
   fichiers hors de la racine web ; rien de tout cela dans le dépôt GitHub, qui est public.

## Si le transfert s'avère trop contraignant

Seulement alors, envisager une vraie synchronisation remarque par remarque, ce qui obligerait à revoir la
numérotation (numéros attribués par le serveur, ou plages réservées à chaque appareil).
