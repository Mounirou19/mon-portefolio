---
title: Choisir son hébergement web : mutualisé, VPS ou hébergeur statique
seotitle: Choisir son hébergement web : mutualisé, VPS ou statique
slug: choisir-hebergement-site-web
description: Hébergement mutualisé, VPS, dédié, cloud ou statique : ce que chaque formule implique pour un site de TPE, les critères de choix et les obligations à connaître.
breadcrumb: Choisir son hébergement web
date: 2026-12-28
lede: Pour un site vitrine, la bonne question n'est pas « quel est le serveur le plus puissant ? » mais « qui s'occupe de quoi, et que se passe-t-il en cas de panne ? ». Voici comment comparer les formules sans vous perdre.
related: choisir-nom-de-domaine, securiser-site-web-petite-entreprise, mentions-legales-site-vitrine
cta_title: Un doute sur l'hébergement de votre site ?
cta_text: Décrivez votre site et son trafic. Je vous dis quelle formule est adaptée, et je m'occupe de la mise en ligne.
cta_label: Parler de mon hébergement
placeholder: "Ex. : mon site WordPress est lent et mon hébergeur ne répond plus. Que me conseillez-vous ?"
---

## Ce que fait réellement un hébergeur

Un site web est un ensemble de fichiers (et parfois une base de données) stockés sur un serveur, qui répond chaque fois qu'un visiteur tape votre adresse. Un hébergeur loue ce serveur et, selon la formule, s'occupe aussi de sa maintenance, de sa sécurité et d'une partie des sauvegardes. OVHcloud le résume ainsi : l'hébergeur facilite la publication, la maintenance, la sécurisation et la sauvegarde du site.

La nuance qui compte : dans la plupart des cas, d'après OVHcloud, le client reste responsable de la gestion de ses sauvegardes. Ne supposez pas que « c'est inclus » sans l'avoir vérifié.

## Les cinq grandes formules

| Formule | Principe | Qui gère le serveur ? | Convient plutôt à |
|---|---|---|---|
| Gratuit | Espace offert, souvent limité | L'hébergeur, sans support en général | Un test, pas une activité |
| Mutualisé | Ressources partagées avec d'autres sites | L'hébergeur | Un site vitrine, un blog, un WordPress à trafic modéré |
| VPS | Serveur partagé mais compartimenté | Vous (système, serveur web, fichiers) | Un projet qui demande une configuration précise |
| Dédié | Serveur réservé à un seul client | Vous, en grande partie | Fort trafic, grosses bases de données |
| Cloud | Réseau de serveurs virtuels, facturé à l'usage | Une équipe technique | Une organisation avec une forte expertise |

^ Source : OVHcloud, « Qu'est-ce que l'hébergement web ? ». Le VPS exige davantage de connaissances techniques : c'est vous qui entretenez le serveur.

Pour une TPE, le choix se joue presque toujours entre un mutualisé géré par l'hébergeur et une solution statique. Un VPS n'a de sens que si quelqu'un sait l'administrer et le maintenir à jour : sinon, vous héritez des mises à jour de sécurité que l'hébergeur faisait pour vous.

## Et l'hébergement statique ?

Un site statique est fait de pages déjà construites, sans base de données ni logiciel serveur à maintenir. Des services comme GitHub Pages en proposent. Moins de composants, c'est moins de choses à mettre à jour, donc moins de points d'entrée pour une attaque.

Il y a cependant des limites à lire avant de se lancer. La documentation de GitHub Pages indique que le service n'est pas destiné à servir d'hébergement gratuit pour « faire tourner votre activité en ligne » ni pour un site principalement tourné vers des transactions commerciales ou un logiciel en ligne. Elle fixe aussi une taille maximale de 1 Go pour le site publié et une limite indicative de 100 Go de bande passante par mois. Un site vitrine de présentation ne traite pas de transactions, mais un site avec paiement ou espace client n'a rien à faire sur ce type d'offre.

Autre point : un site statique n'a pas de traitement côté serveur. Un formulaire de contact passe par un service tiers ou par un script séparé, ce qui se prévoit dès la conception.

## Les critères qui comptent vraiment

1. **Le support.** Un hébergeur qui joint un humain par e-mail ou par téléphone en heures ouvrables vaut mieux qu'un forum. OVHcloud recommande a minima une assistance par téléphone et par e-mail pendant les heures ouvrables.
2. **La disponibilité.** Regardez ce que l'hébergeur s'engage à fournir par écrit, pas seulement ce que dit la page commerciale.
3. **Les sauvegardes.** Où sont-elles stockées, à quelle fréquence, et qui les restaure ? La CNIL déconseille de garder la sauvegarde dans le même centre de données que les données. Testez une restauration au moins une fois.
4. **Le HTTPS.** Un certificat doit être fourni et renouvelé automatiquement.
5. **La possibilité de partir.** Pouvez-vous exporter vos fichiers et votre base ? Qui est titulaire du compte ? Vous devez être propriétaire de l'hébergement comme du nom de domaine.
6. **Le courrier.** Si votre adresse e-mail est liée à l'hébergement, un changement d'hébergeur implique aussi de migrer les boîtes.

## Les obligations que l'hébergement entraîne

**Les mentions légales.** Selon le site Bercy Infos Entreprises, la page de mentions légales doit inclure l'hébergeur (nom, raison sociale, adresse, numéro de téléphone), même si le site est hébergé gratuitement. Après un changement d'hébergeur, mettez-la à jour. Le défaut de mentions légales est puni d'un an d'emprisonnement et de 75 000 € d'amende pour une entreprise individuelle (375 000 € pour une société). Le détail est dans l'article sur les [mentions légales](/blog/mentions-legales-site-vitrine/).

**Les données personnelles.** Si votre site collecte des données (un formulaire de contact, par exemple), l'hébergeur qui les stocke agit pour votre compte. La CNIL recommande dans ce cas un contrat qui reprend les exigences de l'article 28 du RGPD, avec notamment la confidentialité, les conditions de restitution et de destruction des données en fin de contrat, et la notification des incidents. Elle précise aussi qu'il ne faut pas recourir à un service cloud sans garantie sur la localisation effective des données ni sur les conditions légales d'un transfert hors de l'Union européenne. Demandez donc où sont les serveurs, et si l'hébergeur propose un contrat de sous-traitance.

**Les données de santé.** Pour ce type de données, la CNIL rappelle qu'un hébergeur doit disposer de la certification HDS.

## Ce qu'il faut garder à l'esprit

- Choisir un hébergeur « gratuit » pour un site professionnel, c'est accepter l'absence de support et de garanties : OVHcloud le signale lui-même.
- Passer à une formule plus puissante ne règle pas un site lent si le problème vient des images ou des extensions. Voyez d'abord [pourquoi un site est lent](/blog/site-web-lent-comment-accelerer/).
- Quel que soit l'hébergeur, les mises à jour et la sécurité du site restent à traiter : voir [les six réflexes de sécurité](/blog/securiser-site-web-petite-entreprise/).

## Comment je procède

Pour un site vitrine, je m'occupe de la réservation du nom de domaine à votre nom, de l'hébergement et de la mise en ligne, et l'hébergement d'un site vitrine peut souvent être gratuit. Mes offres de [création de site vitrine](/creation-site-vitrine/) vont de 800 à 2 500 €. Si votre site existe déjà et que vous voulez que quelqu'un surveille l'hébergement, les mises à jour et les sauvegardes, c'est l'objet de la [maintenance de site web](/maintenance-site-web/), dès 50 €/mois.

## Sources

- [OVHcloud, Qu'est-ce que l'hébergement web ? (consulté le 28 décembre 2026)](https://www.ovhcloud.com/fr-ca/learn/what-is-web-hosting/)
- [GitHub Docs, GitHub Pages limits (consulté le 28 décembre 2026)](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [CNIL, Sécurité : gérer la sous-traitance (fiche du 14 mars 2024, consultée le 28 décembre 2026)](https://www.cnil.fr/fr/securite-gerer-la-sous-traitance)
- [CNIL, Sécurité : cloud, informatique en nuage (fiche du 14 mars 2024, consultée le 28 décembre 2026)](https://www.cnil.fr/fr/securite-cloud-informatique-en-nuage)
- [Bercy Infos Entreprises, Mentions sur votre site internet : les obligations à respecter (écrit le 11 décembre 2025, consulté le 28 décembre 2026)](https://www.economie.gouv.fr/entreprises/site-internet-mentions-obligatoires)
- [Mounirou Cissé, Création de site vitrine](/creation-site-vitrine/)
- [Mounirou Cissé, Maintenance de site web](/maintenance-site-web/)
