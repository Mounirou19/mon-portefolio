---
title: Quitter Wix pour un site sur mesure : quand et comment migrer
seotitle: Quitter Wix : migrer son site sans perdre son référencement
slug: quitter-wix-pour-site-sur-mesure
description: Quitter Wix sans perdre vos visiteurs : ce que vous pouvez exporter, comment garder votre domaine, rediriger les anciennes adresses, dans quel ordre agir.
breadcrumb: Quitter Wix
date: 2026-12-30
lede: Un site Wix ne se « déménage » pas comme un site classique : il faut le reconstruire ailleurs. Voici ce que vous pouvez récupérer, dans quel ordre procéder et ce qui protège votre visibilité sur Google.
related: wordpress-ou-site-sur-mesure, choisir-nom-de-domaine, refaire-son-site-quand
cta_title: Votre site Wix doit changer d'hébergement ?
cta_text: Envoyez-moi l'adresse de votre site et ce qui ne vous convient plus. Je vous dis ce qui peut être repris et comment éviter de perdre vos visiteurs.
cta_label: Parler de ma migration
placeholder: "Ex. : mon site est sur Wix depuis 4 ans, j'ai un blog et un domaine acheté chez Wix. Que puis-je garder ?"
---

## Ce qu'il faut savoir avant de décider

Wix le dit lui-même dans son centre d'aide : votre site est construit avec la technologie propriétaire de Wix et doit être hébergé et exploité sur les serveurs de Wix pour fonctionner. Il n'existe donc pas de bouton « exporter mon site » qui vous donnerait des fichiers à déposer chez un autre hébergeur. En revanche, selon la même page, le contenu que vous avez créé vous appartient.

En pratique, quitter Wix signifie **reconstruire le site ailleurs**, en reprenant vos textes, vos images et votre structure. Ce n'est pas une raison de rester, mais c'est une raison de préparer la sortie.

## Quand le départ se justifie

Rester sur Wix est parfaitement raisonnable si le site remplit son rôle. Partir devient pertinent dans des cas précis :

- vous avez besoin d'une fonction que l'éditeur ne permet pas (un espace client, un outil de devis, une connexion à vos propres outils) ;
- vous voulez maîtriser l'hébergement, les sauvegardes et le code, ou ne plus dépendre d'un abonnement qui évolue ;
- le site est devenu lent ou difficile à faire évoluer, comme décrit dans l'article sur [les signes qu'il faut refaire son site](/blog/refaire-son-site-quand/).

Si votre besoin se limite à quelques pages d'information, la question est plutôt de savoir si l'outil actuel suffit. Comparez avant de décider : [WordPress ou site sur mesure](/blog/wordpress-ou-site-sur-mesure/).

## Ce que vous pouvez récupérer, et ce qui demande du travail

| Élément | Situation |
|---|---|
| Textes et images | Vous les reprenez à la main ou avec un copier-coller organisé ; ils vous appartiennent |
| Articles de blog | Wix indique sur une page du centre d'aide que l'export des articles vers d'autres plateformes n'est pas possible actuellement ; prévoyez une reprise manuelle |
| Nom de domaine | Transférable ou conservable chez Wix en pointant vers un autre hébergement (voir plus bas) |
| Adresses des pages | À lister avant le départ, puis à rediriger |
| E-mails professionnels | À recréer après un transfert de domaine |

^ Sources : Wix, « Exporter ou intégrer votre site Wix ailleurs » et « Wix Blog Request: Exporting Blog Posts to Other Platforms ». Le statut du blog peut évoluer : vérifiez dans votre tableau de bord.

## Le fil conducteur : ne rien couper avant que le nouveau site soit prêt

L'ordre compte plus que la technique. Après l'annulation d'un forfait Premium, Wix précise que l'adresse du site revient à l'adresse gratuite de Wix et que des publicités Wix s'affichent, tout en conservant votre contenu. Annuler trop tôt, c'est donc mettre votre site hors ligne sous votre propre nom. La séquence sûre :

1. **Inventorier l'existant** : toutes les pages, les articles, les images, les formulaires. Les URL qui reçoivent des visites se repèrent dans vos statistiques et dans votre sitemap.
2. **Construire et tester le nouveau site** sur une adresse provisoire.
3. **Faire le tableau de correspondance** entre anciennes et nouvelles adresses.
4. **Basculer le domaine**, activer les redirections et vérifier.
5. **Annuler l'abonnement Wix**, une fois que tout fonctionne.

## Le domaine : le transférer ou le garder où il est

Deux options. La première : **transférer** le domaine chez un autre prestataire. Wix prévient que, dans ce cas, le site Wix est déconnecté. Les conditions publiées par Wix :

- le domaine doit être déverrouillé ;
- la règle de l'ICANN interdit un transfert dans les 60 jours suivant l'achat, et la modification des coordonnées du titulaire bloque aussi le transfert pendant 60 jours ;
- un code d'autorisation (code EPP) est envoyé à l'adresse e-mail du titulaire ;
- le transfert prend généralement jusqu'à 7 jours ;
- les enregistrements MX doivent être recréés, sinon l'e-mail professionnel ne fonctionne plus. Exportez vos enregistrements DNS avant de commencer.

La seconde option : **garder le domaine chez Wix** et simplement le faire pointer vers le nouvel hébergement, en utilisant des serveurs de noms personnalisés, ce que Wix suggère lui-même. Cela évite l'attente du transfert, et vous pouvez transférer plus tard. Dans tous les cas, l'abonnement au domaine est distinct du forfait du site : l'annulation du forfait n'annule pas le domaine ni la messagerie.

Le choix du nom lui-même est traité dans l'article sur [le nom de domaine](/blog/choisir-nom-de-domaine/) : le point essentiel est que le domaine soit à votre nom.

## Conserver votre référencement : les redirections

Si les adresses changent (c'est presque toujours le cas en quittant Wix), il faut dire à Google où sont passées les pages. Les recommandations de Google pour un changement d'URL :

- préparer une **correspondance** entre chaque ancienne adresse et sa nouvelle ;
- utiliser des **redirections permanentes côté serveur** (301 ou 308) et éviter les redirections en chaîne ;
- vérifier que la nouvelle version n'est pas bloquée par un `noindex` ou un robots.txt hérité de la phase de test ;
- soumettre le nouveau sitemap dans la Search Console ;
- **garder les redirections au moins un an** ;
- si le nom de domaine change, déclarer un changement d'adresse dans la Search Console.

Google précise aussi que les redirections 301 ne font pas perdre de PageRank, et que pour un site de taille moyenne, il faut compter quelques semaines, voire plus, pour que les nouvelles adresses remplacent les anciennes dans les résultats. Des variations de classement pendant cette période sont normales. Google recommande en outre de ne changer qu'une chose à la fois : si vous changez de domaine, de contenu et de design en même temps, vous ne saurez pas ce qui a provoqué un éventuel recul.

Un point pratique : avant de choisir le nouvel hébergement, vérifiez qu'il permet bien les redirections côté serveur. Google ne recommande les redirections côté navigateur qu'en dernier recours.

## Combien de temps et combien ça coûte

Je ne peux pas vous donner un chiffre universel : le temps dépend du nombre de pages, du blog et des fonctions à recréer. Pour un site vitrine, mes prestations de [création de site vitrine](/creation-site-vitrine/) vont de 800 à 2 500 €. Si votre projet va au-delà de la présentation (espace client, outil métier), il se chiffre sur devis, comme une [application web sur mesure](/application-web-sur-mesure/). Après la mise en ligne, la [maintenance du site](/maintenance-site-web/) commence à 50 € par mois.

## Sources

- [Wix, Exporter ou intégrer votre site Wix ailleurs (consulté le 30 décembre 2026)](https://support.wix.com/fr/article/exporter-ou-int%C3%A9grer-votre-site-wix-ailleurs)
- [Wix, Transférer votre domaine Wix en dehors de Wix (consulté le 30 décembre 2026)](https://support.wix.com/fr/article/transf%C3%A9rer-votre-domaine-wix-en-dehors-de-wix)
- [Wix, Annuler un forfait Premium ou Studio Wix (consulté le 30 décembre 2026)](https://support.wix.com/fr/article/annuler-un-forfait-premium-wix)
- [Wix, Wix Blog Request: Exporting Blog Posts to Other Platforms (consulté le 30 décembre 2026)](https://support.wix.com/en/article/wix-blog-request-exporting-blog-posts-to-other-platforms)
- [Google Search Central, How to move a site (consulté le 30 décembre 2026)](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Mounirou Cissé, Création de site vitrine](/creation-site-vitrine/)
- [Mounirou Cissé, Application web sur mesure](/application-web-sur-mesure/)
- [Mounirou Cissé, Maintenance de site web](/maintenance-site-web/)
