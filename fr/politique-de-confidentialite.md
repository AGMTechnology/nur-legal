---
layout: default
title: Politique de confidentialité - Sefyr
permalink: /fr/politique-de-confidentialite
lang: fr
---

# Politique de confidentialité

**Sefyr — apprendre le Coran, pour toute la famille**
**Dernière mise à jour : 28 novembre 2026**

Ce texte français est la version de référence. La [version anglaise](../privacy-policy) en est une traduction fidèle.

---

## En bref

- **Sefyr fonctionne sans compte.** Tu peux l’installer, créer ton foyer et apprendre aussi longtemps que tu veux sans rien nous donner.
- **Les enregistrements ne quittent jamais ton téléphone.** Ni vers nous, ni vers personne. Ils restent dans l’espace privé de l’appli sur ton appareil, et ne sont jamais envoyés.
- **Un enfant n’a jamais de compte.** Seul un parent en a un. Tout ce que Sefyr sait d’un enfant, c’est son parent qui l’a saisi : un prénom et un âge.
- **Pas de pub. Pas d’identifiant publicitaire. Aucun pistage du comportement des enfants.** Nous n’utilisons aucun outil d’analyse qui établit le profil des gens, et nous ne le ferons jamais pour des enfants.
- **Tu peux tout effacer depuis l’appli**, en deux touches, sans écrire à personne.

Le reste de ce document détaille ces cinq phrases.

---

## 1. Qui nous sommes

Sefyr est édité par AGM Technology (« nous »). Pour toute question sur cette politique, y compris une demande d’effacement de tes données, écris à **[ahmed.agoummadane@gmail.com](mailto:ahmed.agoummadane@gmail.com)**.

Au sens du Règlement général sur la protection des données (RGPD), dans l’Union européenne comme au Royaume-Uni, nous sommes le responsable du traitement des informations décrites ci-dessous.

---

## 2. Sefyr fonctionne sans compte

Ce point mérite sa propre section. Sefyr fonctionne d’abord hors ligne : la progression de ton foyer vit sur ton téléphone, et l’appli est complète sans serveur.

Si tu ne crées jamais de compte :

- Nous ne détenons **rien** sur toi ni sur personne de ton foyer.
- Le plan, la progression, les enregistrements et les réglages de ton foyer restent sur ton appareil.
- Perdre ou réinitialiser le téléphone les fait disparaître, car il n’en existe aucune copie ailleurs.

Un compte existe pour une seule raison : permettre à un nouveau téléphone de retrouver la progression de ton foyer. En créer un est ton choix ; tu peux le faire quand tu veux, ou jamais.

---

## 3. Ce que nous collectons, et seulement quand

### 3.1 Ton compte — seulement si tu en crées un

| Quoi | Pourquoi | Qui le détient |
|---|---|---|
| Ton adresse e-mail | Identifier ton compte et te permettre de te reconnecter | Supabase |
| Ton mot de passe | Protéger le compte. Nous ne le voyons jamais : notre fournisseur d’authentification le hache avant de le stocker | Supabase |

Si tu te connectes plutôt avec Apple ou Google, nous recevons ce que ce fournisseur nous transmet. Apple nous transmet une adresse e-mail et un identifiant de compte. Google nous transmet aussi le nom de ton compte Google et l’adresse de sa photo de profil : Supabase les garde avec ton compte, et Sefyr ne s’en sert jamais. Si tu utilises **Masquer mon adresse e-mail** d’Apple, nous recevons une adresse relais, jamais ta vraie adresse. Ni l’un ni l’autre ne nous transmet ton mot de passe.

Si tu te connectes avec Apple, nous gardons aussi un jeton qu’Apple nous remet, dans un endroit que l’appli ne peut pas lire. Il ne sert qu’à une chose : quand tu supprimes ton compte, nous le renvoyons à Apple pour que Sefyr disparaisse de ta liste « Se connecter avec Apple ». Il est effacé avec ton compte.

### 3.2 Le plan de ton foyer — seulement si tu as un compte

Quand tu as un compte, l’appli enregistre un document dans notre base de données, pour pouvoir le restaurer sur un autre téléphone. Il contient :

- le **prénom**, l’**âge** et la couleur d’avatar choisie de chaque apprenant ;
- l’endroit où chaque apprenant est arrivé dans le parcours, et le résultat de son test de placement ;
- les étoiles, les séries, les cœurs, les éléments du jardin, la progression dans les histoires et la place dans la ligue ;
- les intentions choisies par ton foyer, et l’heure de ton rappel.

C’est la liste complète. Elle est stockée comme un seul document qui appartient à ton compte, et des règles de la base de données garantissent qu’aucun autre compte ne peut le lire.

**Ce qui est volontairement exclu de ce document :**

- **Les enregistrements.** Voir ci-dessous : ils ne voyagent jamais.
- L’identité de ton compte elle-même, qui est ce *sous* quoi le document est rangé.

### 3.3 Les enregistrements — ils ne quittent jamais ton appareil

Quand un apprenant récite, Sefyr peut enregistrer sa voix pour qu’un parent puisse la réécouter.

**Ces enregistrements ne sont jamais envoyés : ni à nos serveurs, ni à un tiers, nulle part.** Ils sont écrits dans l’espace privé de l’appli sur ton téléphone, et ils y restent. Notre base de données n’a aucune table, aucune colonne et aucun espace de stockage qui pourrait en contenir un. C’est voulu, et c’est ainsi qu’elle est construite.

Dans les Réglages, sur la page d’un apprenant, tu peux réécouter ses enregistrements et choisir d’en garder. Ceux que tu ne gardes pas sont effacés au bout de 30 jours. Tous restent sur ce téléphone.

La conséquence est réelle et nous l’assumons : **un téléphone perdu, réinitialisé ou remplacé perd tous ses enregistrements, définitivement.** Restaurer ton compte ramène la progression, jamais l’audio.

### 3.4 Les rappels

Le rappel quotidien, et celui qui te prévient 2 jours avant la fin d’un essai gratuit, sont programmés **par ton téléphone, sur ton téléphone**. Il n’y a pas de serveur de notifications, aucun identifiant d’appareil ne nous est envoyé, et rien n’indique nulle part si tu les as ouverts. Les activer ne nous apprend rien, puisque rien n’est envoyé.

### 3.5 Les rapports de plantage

Si l’appli plante, nous recevons un rapport technique pour pouvoir corriger le problème. Ces rapports contiennent l’erreur, la ligne de code, la version de l’appli et le modèle de l’appareil.

Ils sont **débarrassés des identifiants de l’utilisateur** : pas d’adresse e-mail, pas d’identifiant de compte, pas de prénom d’apprenant, pas d’enregistrement, et rien de ce qu’un apprenant a tapé ou dit. À côté, l’appli tient de simples compteurs sur ton propre appareil ; tu peux les voir dans les Réglages, et ils ne sont pas transmis.

Notre prestataire de rapports de plantage est Sentry.

### 3.6 Les abonnements

Si tu t’abonnes, le paiement est entièrement géré par **l’App Store d’Apple ou Google Play**. Nous ne voyons jamais ta carte, ton adresse de facturation ni ton nom complet. Nous recevons la confirmation qu’un abonnement est actif, par RevenueCat, qui gère l’état des abonnements pour nous. Si tu as un compte, RevenueCat range cet abonnement sous l’identifiant de ton compte, pour qu’il te suive sur un autre téléphone.

Rien d’autre n’est jamais vendu dans l’appli.

### 3.7 Les mises à jour de l’appli

À chaque lancement, l’appli demande à Expo s’il existe une mise à jour. La demande contient un identifiant tiré au hasard à l’installation, le système de ton téléphone et la version de l’appli. Si l’appli a planté au démarrage, la demande suivante contient aussi le texte de cette erreur. Elle ne dit rien de toi ni de ton foyer.

---

## 4. Ce que nous ne collectons pas

Cette liste compte autant que la précédente.

- **Pas de publicité.** Pas de pub, pas de régie publicitaire, pas d’identifiant publicitaire (IDFA, identifiant publicitaire Android), pas de kit de mesure publicitaire.
- **Aucune analyse du comportement des enfants.** Pas de PostHog, pas d’Amplitude, pas de Firebase Analytics, aucun flux d’événements sur ce qu’un enfant a fait. C’est une décision délibérée, et elle est consignée dans nos documents techniques, pour qu’un futur développeur la lise comme une décision et non comme un oubli.
- **Aucune donnée de localisation.** Jamais, sous aucune forme.
- **Pas de contacts, pas de photothèque, et pas d’accès au micro, sauf pendant l’enregistrement d’une récitation choisie par l’apprenant.**
- **Aucune vente ni aucun partage de données personnelles**, au sens que ces termes ont dans le California Consumer Privacy Act ou toute loi comparable. Nous ne vendons pas de données, et nous ne les partageons pas pour de la publicité comportementale entre services.
- **Pas de fonctions sociales, pas de messagerie, pas de recherche d’amis, aucun contenu échangé entre foyers.** La ligue affiche des prénoms et rien d’autre : pas de photo, pas de message, et aucun moyen de trouver ou de contacter quelqu’un.

---

## 5. La vie privée des enfants

Sefyr est fait pour les familles, et conçu pour qu’un enfant puisse l’utiliser sans qu’aucun service n’apprenne jamais qui il est.

**Un enfant n’a jamais de compte.** Un apprenant est un profil dans le foyer de son parent, pas un identifiant de connexion. Seul un parent peut créer un compte. Une famille peut verrouiller les réglages, les enregistrements et les commandes du compte par un code PIN, qu’elle active dans les Réglages.

**Un parent fournit la seule information sur un enfant, et elle est minimale :** un prénom et un âge. Nous demandons l’âge parce que l’appli n’enseigne pas et ne parle pas de la même façon à quelqu’un de quatre ans et à un adulte, et non pour établir le profil de qui que ce soit. Nous ne demandons jamais à un enfant une adresse e-mail, un numéro de téléphone, une photo, un nom de famille, ni rien qui puisse l’identifier en dehors de l’appli.

**Les enregistrements de la voix d’un enfant ne quittent jamais l’appareil** (section 3.3). C’est l’engagement de confidentialité le plus fort du produit, et celui sur lequel nous te demandons de nous juger.

**Nous n’utilisons pas d’identifiants persistants pour établir le profil d’un enfant ni pour lui montrer de la publicité**, ce que le Children’s Online Privacy Protection Act (COPPA) et l’article 8 du RGPD existent pour encadrer.

Si tu penses qu’un enfant nous a donné des informations directement, ce que l’appli ne permet pas, écris-nous et nous les effacerons.

---

## 6. Nos bases légales (RGPD, Union européenne et Royaume-Uni)

| Quoi | Base légale |
|---|---|
| Garder ton compte pour que tu puisses te reconnecter | L’exécution d’un contrat avec toi |
| Stocker le plan de ton foyer pour pouvoir le restaurer | L’exécution d’un contrat avec toi |
| Les rapports de plantage | Notre intérêt légitime à faire fonctionner l’appli, mis en balance par le retrait de chaque identifiant |
| L’état de l’abonnement | L’exécution d’un contrat avec toi |

Quand des informations sur un enfant sont traitées, elles sont fournies par le titulaire de l’autorité parentale, qui est le titulaire de notre compte.

---

## 7. Qui d’autre touche à tes données

Nous faisons appel à un petit nombre de sous-traitants, chacun pour une seule tâche.

| Sous-traitant | Ce qu’il fait | Ce qu’il reçoit |
|---|---|---|
| **Supabase** | L’authentification, et la base de données qui contient le plan de ton foyer | L’adresse e-mail, le mot de passe haché, le document du plan décrit à la section 3.2, et avec la connexion Google le nom et l’adresse de la photo de ton compte Google |
| **Sentry** | Les rapports de plantage | Des données techniques de plantage, débarrassées de tout identifiant |
| **RevenueCat** | L’état de l’abonnement | Un identifiant d’abonné, anonyme ou celui de ton compte si tu en as un, et le reçu d’achat de la boutique |
| **Resend** | L’envoi du code qui te permet de choisir un nouveau mot de passe | Ton adresse e-mail et le code, seulement quand tu en demandes un |
| **Expo** | Les mises à jour de l’appli | Un identifiant d’installation tiré au hasard, le système du téléphone, la version de l’appli et, après un plantage au démarrage, le texte de l’erreur |
| **Apple / Google** | Le paiement, la connexion si tu la choisis, et l’annulation de cette connexion quand tu supprimes ton compte | Ce que leurs propres conditions décrivent ; nous ne voyons jamais les données de paiement |

Nous ne donnons tes données à personne d’autre. Nous les communiquerions si une décision de justice valable nous y obligeait, et nous te préviendrions, sauf si cela nous était interdit.

---

## 8. Où elles sont stockées, et combien de temps

Ton compte et le plan de ton foyer sont stockés sur l’infrastructure de Supabase. Les enregistrements ne sont stockés que sur ton propre appareil.

Nous gardons ton compte et son plan **aussi longtemps que ton compte existe**. Quand tu supprimes ton compte, les deux sont effacés (section 9). Deux choses restent, parce qu’aucune ne permet de te retrouver : les rapports de plantage, que Sentry garde pendant une durée limitée puis supprime ; et l’état de ton abonnement chez RevenueCat, sous un identifiant qui ne renvoie plus à aucun compte (écris-nous avec ton reçu d’achat et nous le ferons effacer).

---

## 9. Tes droits, et comment les exercer

**L’effacement, sans rien nous demander.** La suppression du compte est intégrée à Sefyr. Dans l’onglet Profil, ouvre les Réglages, va dans ton compte, et choisis de le fermer. Cela supprime ton compte et le plan de ton foyer de notre base de données, et efface tout sur l’appareil, enregistrements compris. C’est irréversible. Si ton foyer n’a jamais créé de compte, la même commande efface quand même l’appareil. C’est le chemin principal. Sans l’appli, tu peux aussi demander la suppression par e-mail (plus bas), depuis l’adresse de ton compte.

Deux choses à savoir avant de l’utiliser :

- **Si ta session est fermée, mais que le plan de ton foyer a déjà été enregistré sur un compte, nous te demanderons d’abord de te connecter.** Nous pourrions vider ton téléphone sans cela, mais notre copie existerait encore, et nous t’aurions dit le contraire.
- **Supprimer ton compte n’annule pas un abonnement.** C’est Apple ou Google qui te facture, pas nous. Résilie-le d’abord : sur Android, dans l’app Google Play, Paiements et abonnements, puis Abonnements ; sur iPhone, dans Réglages, ton nom, puis Abonnements. Nous ne pouvons pas le faire à ta place.

Tu as aussi le droit d’**accéder** aux informations que nous détenons, de les faire **rectifier**, de les **exporter** dans un format portable, de t’**opposer** à un traitement fondé sur l’intérêt légitime, et de **porter réclamation** auprès de ton autorité de protection des données : dans l’Union européenne, ton autorité nationale ; au Royaume-Uni, l’Information Commissioner’s Office.

Pour exercer l’un de ces droits, écris à **[ahmed.agoummadane@gmail.com](mailto:ahmed.agoummadane@gmail.com)**. Nous répondons sous 30 jours.

---

## 10. Sécurité

Les mots de passe sont hachés par notre fournisseur d’authentification ; nous ne les stockons ni ne les transmettons jamais sous une forme lisible. Chaque requête entre l’appli et notre base de données passe par TLS. L’accès au plan de ton foyer est contrôlé par la base de données elle-même, avec des règles de sécurité au niveau de chaque ligne : un compte ne peut pas lire celui d’un autre, et ce n’est pas laissé au bon fonctionnement de l’appli.

Aucun système n’est parfait, et nous ne prétendrons pas le contraire. Si nous découvrons un jour une faille qui touche tes données, nous te préviendrons, ainsi que l’autorité compétente, dans les délais que la loi exige.

---

## 11. Transferts internationaux

Nos sous-traitants peuvent stocker ou traiter des données hors de ton pays, notamment aux États-Unis. Quand cela concerne des données personnelles venant du Royaume-Uni ou de l’Union européenne, ces transferts reposent sur les clauses contractuelles types de la Commission européenne ou sur une décision d’adéquation, comme le prévoient les conditions de chaque sous-traitant.

---

## 12. Modifications de cette politique

Si nous modifions cette politique, nous mettrons à jour la date en haut de la page. Si une modification change de façon importante ce que nous collectons ou qui le reçoit, nous te le dirons dans l’appli avant qu’elle ne s’applique.

---

## 13. Contact

**E-mail :** [ahmed.agoummadane@gmail.com](mailto:ahmed.agoummadane@gmail.com)

---

[Conditions d’utilisation](conditions-d-utilisation) · [Accueil](./)
