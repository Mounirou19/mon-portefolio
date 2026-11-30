---
title: Envoyer automatiquement les demandes d'un formulaire vers un tableur ou un CRM
seotitle: Formulaire vers Google Sheets ou CRM : automatiser
slug: formulaire-vers-google-sheets-crm
description: Comment envoyer automatiquement les demandes de votre formulaire de contact vers Google Sheets ou un CRM : principe, étapes, pièges et règles RGPD.
breadcrumb: Formulaire vers tableur ou CRM
date: 2026-11-30
lede: Recopier à la main chaque demande reçue par le formulaire du site fait perdre du temps, et finit par faire perdre des clients. Voici comment la transmettre automatiquement vers un tableur ou un CRM, et ce qu'il faut vérifier avant.
related: automatiser-taches-repetitives-pme, n8n-zapier-make-comparatif
cta_title: Vos demandes arrivent par e-mail et vous les recopiez ?
cta_text: Je relie le formulaire de votre site à votre tableur ou à votre CRM, avec une alerte à chaque nouvelle demande. Décrivez votre outil actuel, je vous dis ce qui est faisable et à quel prix.
cta_label: Décrire mon besoin
placeholder: "Ex. : les demandes du formulaire arrivent par e-mail, je les recopie dans un tableur et je perds du temps le lundi."
---

## Le problème : la demande qui reste dans la boîte mail

Un formulaire de contact envoie en général un e-mail, et c'est tout. Pour suivre vos demandes, vous les recopiez dans un tableur ou un CRM, ou vous cherchez dans votre boîte mail quand un client relance. Les risques sont connus : une demande oubliée, une faute de frappe dans un numéro, un suivi qui dépend de votre mémoire.

L'automatisation consiste à faire arriver chaque demande, dès qu'elle est envoyée, **dans l'outil où vous la suivez** : une ligne dans Google Sheets, une fiche contact dans un CRM, et une alerte pour vous prévenir. C'est l'un des cas les plus simples à automatiser, et l'un des plus utiles.

## Le principe : un webhook qui reçoit la demande

La plupart des outils d'automatisation fonctionnent de la même façon. Le formulaire du site envoie les données à une adresse web dédiée, le « webhook ». L'outil la reçoit et lance une suite d'actions.

Sous n8n, le nœud Webhook sert de point de départ : il reçoit les données d'une application ou d'un service dès qu'un événement se produit. Il propose deux adresses : une adresse de test, utilisée pendant la construction du scénario, et une adresse de production, enregistrée quand vous publiez le scénario. Pour une demande réelle, c'est l'adresse de production qui compte, et ses exécutions se consultent ensuite dans l'onglet « Executions ».

## Les étapes, en pratique

1. **Définir les colonnes.** Date, nom, e-mail, téléphone, message, page d'origine. Quelques champs bien choisis valent mieux qu'un tableau de vingt colonnes.
2. **Recevoir la demande.** Le formulaire envoie ses champs au webhook.
3. **Nettoyer si besoin.** Un nœud « Edit Fields » permet de renommer ou de réordonner les champs pour qu'ils correspondent aux colonnes du tableur.
4. **Écrire dans le tableur.** Le nœud Google Sheets propose l'opération « Append Row », qui ajoute une ligne à la fin des données. Si vous voulez éviter les doublons (la même personne qui écrit deux fois), l'opération « Append or Update Row » met à jour la ligne existante quand elle trouve une correspondance, par exemple sur l'e-mail.
5. **Vous prévenir.** Une notification par e-mail ou par message avec le résumé de la demande, pour répondre vite.

Un point de détail utile : en mode « Map Automatically », les champs reçus doivent porter **exactement le nom des colonnes** de la feuille. Sinon, par défaut, n8n crée de nouvelles colonnes pour les champs en trop. Vous pouvez choisir de les ignorer ou de bloquer l'exécution avec une erreur.

## Tableur ou CRM : lequel choisir ?

| Critère | Tableur (Google Sheets) | CRM |
|---|---|---|
| Mise en place | Très rapide | Plus longue |
| Volume adapté | Quelques demandes par semaine | Suivi de nombreux contacts et d'étapes de vente |
| Suivi des relances | À la main | Intégré (statuts, tâches, historique) |
| Coût | Souvent déjà en place | Selon l'outil et l'offre |

Si vous recevez quelques demandes par semaine, le tableur suffit largement : mieux vaut un outil que vous ouvrez vraiment qu'un CRM que vous n'alimentez plus. Quand vous voulez suivre les relances, les devis et l'historique des échanges, le CRM devient pertinent. Côté technique, les deux sont accessibles : n8n propose par exemple un nœud HubSpot qui sait créer ou mettre à jour un contact.

## Les pièges à éviter

- **Doublons.** Sans règle de correspondance, la même personne apparaît plusieurs fois. Choisissez la clé (l'e-mail le plus souvent) dès le départ.
- **Formulaire modifié, colonnes cassées.** Si vous ajoutez un champ au formulaire sans adapter la feuille, la ligne peut se décaler ou une erreur apparaître. Prévoyez une alerte quand le scénario échoue, sinon une demande peut se perdre sans que vous le sachiez.
- **Webhook ouvert à tous.** Une adresse de webhook trouvée par un robot peut recevoir du spam. n8n permet d'exiger une authentification (Basic, en-tête, JWT), de limiter l'accès à une liste d'adresses IP et d'ignorer les robots.
- **Feuille mal organisée.** Si les données de la feuille comportent des lignes vides ou des ruptures, l'option « Use Append » peut placer les nouvelles lignes au mauvais endroit, d'après la documentation de n8n.

## Ce que dit le RGPD

Un formulaire collecte des données personnelles, et les envoyer vers un tableur ou un CRM ne change pas vos obligations. Selon la CNIL, vous devez informer la personne au moment de la collecte : votre identité, la finalité (répondre à sa demande, par exemple), la base légale, le caractère obligatoire ou facultatif des champs, les destinataires, la durée de conservation, les droits de la personne et la possibilité de saisir la CNIL.

Deux conséquences pour votre automatisation. D'abord, le principe de minimisation : ne collectez que ce dont vous avez besoin pour répondre. Ensuite, le tableur, le CRM et l'outil d'automatisation sont des **destinataires** ou des sous-traitants : ils doivent figurer dans votre information. La CNIL recommande une information courte et lisible sous le formulaire, avec un lien vers une politique de confidentialité complète. Pour les mentions de votre site, voir [Mentions légales d'un site : ce qui est obligatoire](/blog/mentions-legales-site-vitrine/). Ce texte n'est pas un avis juridique : en cas de doute, rapprochez-vous de la CNIL ou d'un juriste.

## Quel outil pour le construire ?

Le choix de l'outil dépend de votre volume et de l'hébergement souhaité, comme on l'a vu dans [n8n, Zapier ou Make : quel outil choisir ?](/blog/n8n-zapier-make-comparatif/). Ce scénario est court, donc peu coûteux à faire tourner, sur n'importe lequel des trois. Pour d'autres idées dans la même veine, [7 tâches répétitives qu'une PME peut automatiser](/blog/automatiser-taches-repetitives-pme/).

## Quand faire appel à un freelance

Le scénario de base se monte en quelques heures. Le temps passe surtout dans les détails : gestion des doublons, alertes d'erreur, sécurisation du webhook, branchement sur votre CRM. Je mets en place des automatisations sous n8n pour [300 à 1 500 € selon la complexité](/automatisation-n8n/), avec un prix fixé avant de commencer.

## Sources

- [n8n Docs : nœud Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/) (consulté le 30 novembre 2026)
- [n8n Docs : nœud Google Sheets, opérations sur les feuilles](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/sheet-operations/) (consulté le 30 novembre 2026)
- [n8n Docs : nœud HubSpot](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.hubspot/) (consulté le 30 novembre 2026)
- [CNIL : Conformité RGPD, comment informer les personnes et assurer la transparence ?](https://www.cnil.fr/fr/conformite-rgpd-information-des-personnes-et-transparence) (consulté le 30 novembre 2026)
- [CNIL : RGPD, exemples de mentions d'information](https://www.cnil.fr/fr/passer-laction/rgpd-exemples-de-mentions-dinformation) (consulté le 30 novembre 2026)
