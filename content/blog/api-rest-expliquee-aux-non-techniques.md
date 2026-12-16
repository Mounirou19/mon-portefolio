---
title: C'est quoi une API ? Explication simple pour dirigeants
seotitle: C'est quoi une API ? Explication simple pour dirigeants
slug: api-rest-expliquee-aux-non-techniques
description: C'est quoi une API ? Une explication sans jargon pour dirigeants : exemples concrets, sécurité, RGPD et questions à poser avant de connecter vos outils.
breadcrumb: C'est quoi une API ?
date: 2026-12-16
lede: « Est-ce que votre logiciel a une API ? » La réponse décide souvent de ce que vous pourrez automatiser, ou de ce que vous continuerez à recopier à la main. Voici ce que cela veut dire, sans jargon.
related: formulaire-vers-google-sheets-crm, n8n-zapier-make-comparatif
cta_title: Vos outils ne se parlent pas ?
cta_text: Listez les logiciels que vous utilisez et ce que vous recopiez de l'un à l'autre. Je vous dis ce qui peut être connecté et comment.
cta_label: Décrire mon besoin
placeholder: "Ex. : je recopie les commandes de mon site dans mon logiciel de facturation, puis dans un tableur de suivi."
---

## La réponse en une phrase

Une API (en français, « interface de programmation applicative ») est une **porte d'entrée prévue pour les logiciels** : elle permet à un programme de demander des informations à un autre, ou de lui en transmettre, selon des règles écrites à l'avance.

Vous, vous utilisez un logiciel avec des écrans et des boutons. Un autre logiciel, lui, ne clique pas : il passe par l'API.

## L'image du guichet

Imaginez le guichet d'une administration. Vous n'entrez pas dans les archives pour chercher un dossier. Vous remplissez une demande précise, le guichet vérifie que vous y avez droit, puis vous remet la réponse.

Une API fonctionne de la même façon, en quatre temps :

1. **La demande** : « donne-moi la fiche du client n° 125 » ou « crée cette facture ».
2. **Le contrôle** : souvent, une clé d'accès prouve que le demandeur est autorisé.
3. **La réponse** : des données structurées, que la machine sait lire, ou un message d'erreur.
4. **Le mode d'emploi** : la documentation, qui décrit les demandes possibles et leur format.

Vous entendrez souvent parler d'**API REST**. C'est une façon très répandue de construire ces échanges, avec les mêmes mécanismes que le web : des adresses et des requêtes. Vous n'avez pas besoin d'en savoir plus pour décider.

## Trois exemples concrets

### Retrouver une entreprise à partir de son SIREN

L'Insee propose une **API Sirene** pour interroger le répertoire des entreprises et des établissements. Un formulaire ou un logiciel de gestion peut ainsi préremplir la fiche d'un client professionnel à partir de son SIREN, au lieu de tout ressaisir. L'accès passe par la création d'un compte et d'une clé personnelle. Le guide de connexion de l'Insee indique une limite de 30 requêtes par minute pour l'accès public. Certaines personnes ont demandé une diffusion partielle : leurs informations ne doivent notamment pas servir à de la prospection.

### Vérifier une adresse

L'**API de géocodage de la Géoplateforme** fournit des coordonnées à partir d'une adresse, ou l'inverse. Elle peut servir à contrôler une adresse de chantier ou de livraison. Son usage est limité à 50 requêtes par seconde depuis une même adresse IP.

### Relier vos propres outils

Une commande passée sur votre site peut créer le client dans votre CRM, préparer la facture et vous envoyer une alerte. Des outils d'automatisation servent d'intermédiaire. Dans n8n, par exemple, le nœud « HTTP Request » permet d'appeler n'importe quelle API REST, même quand aucun connecteur dédié n'existe. Un premier cas simple est détaillé dans [envoyer les demandes d'un formulaire vers un tableur ou un CRM](/blog/formulaire-vers-google-sheets-crm/).

## Ce que cela change pour vous

| Situation | Sans API | Avec API |
|---|---|---|
| Transférer une donnée | Copier-coller ou export de fichier | Envoi automatique |
| Fraîcheur des informations | Celle du dernier export | À chaque demande ou événement |
| Erreurs de saisie | Possibles à chaque recopie | Moins de ressaisie, mais des règles à bien définir |
| Entretien | Du temps humain | Une connexion à surveiller |

Une API n'est pas magique : elle ouvre seulement les fonctions que l'éditeur a choisi d'ouvrir. Un logiciel peut permettre de lire les factures sans permettre d'en créer.

## Les questions à poser avant de choisir un logiciel

- Y a-t-il une API, et sa documentation est-elle consultable ?
- Est-elle incluse dans mon abonnement, ou réservée à une offre supérieure ?
- Permet-elle de **lire**, mais aussi de **créer et modifier** les données dont j'ai besoin ?
- Existe-t-il une limite de requêtes ?
- Y a-t-il un environnement de test avec des données fictives ?
- Comment l'éditeur prévient-il quand l'API change de version ?
- À défaut d'API, puis-je exporter et importer mes données ?

Posez ces questions **avant** de vous engager. C'est aussi vrai pour la facturation électronique : l'administration distingue les plateformes agréées, seules habilitées à transmettre et recevoir les factures électroniques pour votre compte auprès de vos partenaires, et les « solutions compatibles », qui ne le sont pas. Demandez à votre éditeur comment son logiciel est raccordé.

## Sécurité et RGPD : les règles de base

Dès qu'une API fait circuler des données personnelles (noms, e-mails, adresses), le RGPD s'applique. La CNIL considère que les API peuvent contribuer à fiabiliser, sécuriser et réduire au nécessaire les échanges, à condition de prendre des précautions :

- ne partager que les **données strictement nécessaires**, aux seules personnes et pour les seules finalités prévues ;
- protéger les **clés d'accès** (un coffre-fort numérique, pas un e-mail ni un fichier partagé) ;
- garder des **journaux** pour tracer les échanges et repérer un usage anormal ;
- tenir la **documentation** à jour ;
- ne pas laisser actives d'anciennes versions devenues insuffisamment sûres.

Demandez à votre prestataire où sont rangées les clés, qui y a accès et comment les révoquer. Pour un traitement sensible, faites valider le montage par la personne chargée de la protection des données ou par un juriste.

## Et quand il n'y a pas d'API ?

Il reste l'import et l'export de fichiers, un connecteur déjà prévu par l'éditeur, ou le changement d'outil. Lire les écrans d'un logiciel par un robot est généralement fragile : un bouton déplacé suffit à tout bloquer.

Si vos logiciels proposent une API, une [automatisation n8n](/automatisation-n8n/) suffit souvent : comptez 300 à 1 500 € selon la complexité. Pour choisir l'outil, voyez [n8n, Zapier ou Make](/blog/n8n-zapier-make-comparatif/). Si vous avez besoin d'écrans, de comptes utilisateurs ou de règles propres à votre métier, il s'agit plutôt d'une [application web sur mesure](/application-web-sur-mesure/), sur devis. Dans les deux cas, prévoyez un suivi : une connexion peut cesser de fonctionner quand un des deux côtés évolue. La maintenance démarre à 50 € par mois.

## Sources

- [CNIL : sécurité des API, interfaces de programmation applicative (14 mars 2024)](https://www.cnil.fr/fr/securite-api-interfaces-de-programmation-applicative) (consulté le 16 décembre 2026)
- [CNIL : API, les recommandations sur le partage de données (24 novembre 2023)](https://www.cnil.fr/fr/api-les-recommandations-de-la-cnil-sur-le-partage-de-donnees) (consulté le 16 décembre 2026)
- [data.gouv.fr : API Sirene open data (Insee)](https://www.data.gouv.fr/dataservices/api-sirene-open-data) (consulté le 16 décembre 2026)
- [Insee : utiliser les API de l'Insee, première connexion](https://static.insee.fr/api-sirene/Insee_API_publique_modalites_connexion.pdf) (consulté le 16 décembre 2026)
- [data.gouv.fr : API Géoplateforme, géocodage](https://www.data.gouv.fr/dataservices/api-geoplateforme-geocodage) (consulté le 16 décembre 2026)
- [n8n Docs : nœud HTTP Request](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest) (consulté le 16 décembre 2026)
- [impots.gouv.fr : facturation électronique et plateformes agréées](https://www.impots.gouv.fr/facturation-electronique-et-plateformes-agreees) (consulté le 16 décembre 2026)
