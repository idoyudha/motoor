---
layout: page
title: Conditions générales
permalink: /fr/terms/
ref: /terms/
lang: fr
updated: 2026-12-01
lede: "Les règles d’utilisation de Motoor, ce que comprend Premium, et ce dont nous sommes responsables ou non."
description: "Les règles d’utilisation de Motoor, ce que comprend Premium, et ce dont nous sommes responsables ou non."
---
{% assign p = site.privacy %}
{% assign dev = site.developer %}
{% assign t = site.data.i18n[page.lang] %}
{% assign lp = '' %}{% if page.lang != 'en' %}{% assign lp = '/' | append: page.lang %}{% endif %}

<p class="mt-doc__meta">Ceci est une traduction. En cas de divergence avec la <a href="{{ '/terms/' | relative_url }}">version anglaise</a>, la version anglaise fait foi.</p>

<div class="mt-note"><strong>En bref.</strong> Motoor est un carnet d’entretien pour vos véhicules. Vos données vous appartiennent et vous pouvez nous en demander une copie à tout moment, quelle que soit la formule. Premium est facturé par Google Play ou l’App Store, et vous pouvez le résilier là-bas quand vous voulez. Les rappels sont indicatifs : vérifiez toujours le plan d’entretien officiel de votre véhicule.</div>

## Acceptation des présentes conditions

Ces conditions constituent un accord entre vous et **{{ dev.name }}** (« nous »), qui conçoit et publie Motoor. Elles s’appliquent à l’application Motoor sur Android et iOS, aux pages de partage créées par Motoor et à ce site web. En utilisant Motoor, vous les acceptez. Si vous ne les acceptez pas, n’utilisez pas l’application.

La façon dont nous traitons vos informations personnelles est expliquée dans la [politique de confidentialité]({{ lp | append: '/privacy/' | relative_url }}), qui fait partie de ces conditions.

## Qui peut utiliser Motoor

Vous devez avoir au moins {{ p.min_age }} ans pour utiliser Motoor. Si vous êtes mineur selon la loi de votre pays, vous avez besoin de l’autorisation d’un parent ou d’un tuteur. Vous devez utiliser Motoor conformément aux lois qui vous sont applicables.

## Votre compte

Vous vous connectez avec Google, avec Apple sur iOS, ou avec votre e-mail et un mot de passe. Un compte est nécessaire pour enregistrer des véhicules. Protégez votre mot de passe et votre compte Google ou Apple : toute personne qui peut s’y connecter peut ouvrir votre carnet. Prévenez-nous à [{{ dev.email }}](mailto:{{ dev.email }}) si vous pensez que quelqu’un d’autre a utilisé votre compte.

## Free et Premium

**Free** vous offre un carnet complet pour un véhicule actif : carburant et recharge, entretiens, dépenses, rappels d’entretien et de renouvellement, et historique.

**Premium** supprime la limite de véhicules et ajoute des fonctions comme vos propres rappels d’entretien et autres, la numérisation des tickets, le partage de l’historique d’un véhicule et le transfert d’un véhicule. Il coûte **1,30 US$ par mois** ou **10,80 US$ par an**. Les prix sont fixés en dollars américains ; le store peut les afficher dans votre devise et ajouter les taxes locales.

**Limites de fichiers.** Free comprend 1 photo et 1 document par véhicule, et 1 pièce jointe par entrée ou rappel. Premium comprend 10 photos et 10 documents par véhicule, et 5 pièces jointes par entrée ou rappel. Chaque fichier peut peser jusqu’à 10 Mo.

- Premium est facturé par **Google Play** ou l’**App Store** et se renouvelle automatiquement selon leurs conditions, jusqu’à ce que vous le résiliiez.
- Vous pouvez résilier à tout moment dans le store. Premium reste actif jusqu’à la fin de la période payée.
- Quand Premium prend fin, les limites de Free s’appliquent de nouveau, mais **rien n’est supprimé**. Votre premier véhicule reste actif et les autres passent en lecture seule jusqu’à un nouvel abonnement.
- Les remboursements sont gérés par le store où vous avez acheté, selon sa propre politique. Voir la [page d’assistance]({{ lp | append: '/support/' | relative_url }}).

Si nous modifions le prix, le store vous en informera avant que le nouveau prix ne s’applique à votre abonnement.

## Votre carnet vous appartient

Tout ce que vous saisissez dans Motoor (véhicules, entrées, photos, tickets et notes) est votre contenu, et il vous appartient. Vous nous accordez une licence limitée pour le stocker, le sauvegarder et le synchroniser, et pour l’afficher à vous et aux personnes avec qui vous choisissez de le partager. Nous ne l’utilisons pour rien d’autre.

Vous pouvez demander une copie de votre carnet, tickets compris, à tout moment en écrivant à [{{ dev.email }}](mailto:{{ dev.email }}), en Free comme en Premium.

Vous êtes responsable de votre contenu. N’importez rien que vous n’avez pas le droit d’utiliser.

## Partager et transférer un véhicule

Ces deux fonctions font partie de Premium.

- **Partager l’historique** crée un lien en lecture seule vers l’historique d’un véhicule. Le lien expire au bout de 24 heures, et vous pouvez le révoquer plus tôt. D’ici là, toute personne qui l’a peut l’ouvrir.
- **Transférer la propriété** crée un code à usage unique qui expire au bout de 24 heures. Le destinataire doit avoir Premium. Une fois le code utilisé, le transfert est **définitif** : le véhicule, son historique et ses tickets passent au destinataire, et votre copie passe en lecture seule.

Vous êtes responsable des personnes avec qui vous partagez liens et codes. Nous ne pouvons pas annuler un transfert déjà effectué.

## Numérisation des tickets

La numérisation des tickets fait partie de Premium. Motoor lit les montants, la date et le lieu sur un ticket et les remplit pour vous. Ce sont des suggestions : vous vérifiez et confirmez chaque champ avant tout enregistrement, et vous êtes responsable de ce que vous enregistrez. Le compteur kilométrique n’est jamais lu sur un ticket.

## Les rappels sont indicatifs

Motoor propose des intervalles d’entretien tirés du carnet d’entretien du constructeur, des pratiques courantes des garages ou de vos propres réglages, et chaque intervalle indique sa source. Les rappels dépendent des relevés du compteur et des dates que vous saisissez.

Les rappels sont indicatifs et ne constituent pas un conseil professionnel. Vérifiez toujours le plan d’entretien officiel de votre véhicule et suivez l’avis d’un mécanicien qualifié. Motoor n’est pas responsable d’un entretien oublié, tardif ou incorrect, ni des dommages qui en résultent.

Les rappels de renouvellement pour les taxes, l’assurance, le contrôle technique et le permis de conduire utilisent les échéances que vous saisissez. Vérifiez-les sur vos documents et auprès de l’administration ou de l’assureur qui les a émis. Motoor n’est pas responsable des amendes, d’une couverture expirée ou d’autres pénalités liées à un renouvellement oublié ou tardif.

## Utilisation acceptable

En utilisant Motoor, vous ne devez pas :

- enfreindre la loi ou les droits d’autrui
- importer un contenu illégal, nuisible ou que vous n’avez pas le droit de partager
- tenter d’accéder à des comptes, données ou systèmes qui ne sont pas les vôtres
- copier, désassembler, revendre ou perturber l’application ou nos serveurs, sauf si la loi l’autorise
- utiliser Motoor pour envoyer du spam ou du code malveillant

Nous pouvons suspendre ou fermer un compte qui enfreint ces règles. Lorsque c’est possible, nous vous prévenons d’abord et vous expliquons pourquoi.

## Disponibilité

Motoor fonctionne hors connexion, et votre carnet reste sur votre téléphone. La connexion au compte, la sauvegarde, la numérisation des tickets, le partage et les transferts nécessitent une connexion et nos serveurs.

Nous faisons en sorte que Motoor fonctionne, mais nous ne pouvons pas promettre qu’il sera toujours disponible ou exempt de défauts. Nous pouvons modifier, ajouter ou arrêter des fonctions. Si nous arrêtons une fonction dont vous dépendez, ou Motoor entièrement, nous vous préviendrons dans l’application lorsque c’est possible, afin que vous ayez le temps de demander une copie de votre carnet.

## Supprimer votre compte

Vous pouvez cesser d’utiliser Motoor à tout moment. Pour supprimer votre compte, ouvrez **Réglages → Profil → Supprimer le compte** et confirmez.

Votre compte est verrouillé immédiatement. Pendant {{ p.deletion_grace_days }} jours, vous pouvez le restaurer en vous reconnectant ; ensuite, votre compte et votre carnet sont supprimés définitivement. Supprimer votre compte ne résilie pas votre abonnement : résiliez-le dans le store. Si vous n’avez plus l’application, consultez la [page d’assistance]({{ lp | append: '/support/#delete-your-data' | relative_url }}). La [politique de confidentialité]({{ lp | append: '/privacy/' | relative_url }}) explique ce qui est supprimé et quand.

## Avertissements

Motoor est fourni « en l’état » et « selon disponibilité ». Dans la mesure permise par la loi, nous ne faisons aucune promesse au-delà de ces conditions, y compris que l’application répondra à tous vos besoins ou que chaque calcul, comme la consommation, les dépenses ou les taux de change, est exact. Vérifiez vous-même les chiffres importants.

## Limitation de responsabilité

Dans la mesure permise par la loi, nous ne sommes pas responsables des pertes indirectes ou consécutives, comme un manque à gagner, une perte de données ou un dommage à un véhicule, résultant de votre utilisation de Motoor. Notre responsabilité totale envers vous est limitée au montant que vous avez payé pour Premium au cours des 12 mois précédant la réclamation. Rien dans ces conditions ne limite une responsabilité que la loi ne permet pas de limiter, ni ne vous retire vos droits de consommateur.

## Droit applicable

Ces conditions sont régies par le droit de la **République d’Indonésie**. En cas de litige, contactez-nous d’abord et nous chercherons une solution. Cela n’affecte pas les droits impératifs de protection des consommateurs dont vous bénéficiez là où vous vivez.

## Modifications de ces conditions

Si nous modifions ces conditions, nous mettrons à jour la date en haut de cette page. Si une modification compte pour votre utilisation de Motoor, nous vous en informerons aussi dans l’application avant son entrée en vigueur. Si vous continuez à utiliser Motoor ensuite, vous acceptez les nouvelles conditions.

## Contact

Pour toute question sur ces conditions, écrivez à **{{ dev.name }}** à [{{ dev.email }}](mailto:{{ dev.email }}). Nous répondons {{ t.ui.response_time }}.
