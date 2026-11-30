# Bot de commande de repas (Moneweb / Click & Collect Casier)

Ce projet commande automatiquement ton repas du midi sur **allresto.moneweb.fr**, tôt le matin, avant qu'il n'y ait plus de plats. Il tourne gratuitement sur GitHub Actions : tu n'as pas besoin de laisser ton ordinateur allumé.

Il fait, à ta place, le parcours habituel :
Réserver → service **CASIER LILLE : Wenov Euratech (midi)** → lieu **Casier Wenov** (pas la version PMR) → offre **Formules** → **Formule Click & Collect Casier** → un plat + deux desserts/périphériques selon tes mots-clés → Réserver → Valider et payer → Payer.

> **Chacun son dépôt.** Le bot utilise un seul compte Moneweb par dépôt. Si vous êtes plusieurs, chacun crée son propre dépôt avec ses propres identifiants.

## Ce qu'il te faut

- un compte **GitHub** ;
- un compte **Moneweb** avec du solde (la formule coûte 1 € avec la carte étudiant) ;
- un compte **cron-job.org** (gratuit), qui déclenche le bot à l'heure exacte ;
- *(facultatif)* un compte **Gmail** pour recevoir un mail récapitulatif.

## Le contenu du dépôt

```
.
├── bot.py                          # le robot (Playwright) qui commande
├── mail_commande.py                # le mail récapitulatif (facultatif)
└── .github/workflows/commande.yml  # le workflow GitHub Actions
```

## Installation

### 1. Créer ton dépôt

Crée un nouveau dépôt GitHub, **privé de préférence**, et mets-y les trois fichiers ci-dessus, avec cette arborescence. La branche principale doit s'appeler `main`.

### 2. Ajouter tes secrets

Dans ton dépôt : **Settings > Secrets and variables > Actions > New repository secret**.

| Secret | Contenu | Obligatoire |
|---|---|---|
| `BOT_USER` | ton identifiant Moneweb | oui |
| `BOT_PASS` | ton mot de passe Moneweb | oui |
| `MAIL_USER` | ton adresse Gmail d'envoi | non |
| `MAIL_PASS` | un **mot de passe d'application** Gmail (16 caractères) | non |
| `MAIL_TO` | l'adresse qui reçoit le mail (par défaut `MAIL_USER`) | non |

Pour le mot de passe d'application Gmail : https://myaccount.google.com/apppasswords (la validation en deux étapes doit être activée). **Ce n'est pas ton vrai mot de passe Gmail.** Utilise un mot de passe Moneweb que tu n'utilises pas ailleurs, et ne partage jamais ces valeurs.

### 3. Choisir tes plats

En haut de `bot.py` :

```python
PLAT_PREFERE = "Poulet, Pate, Pâte"
DESSERT_1_PREFERE = "Banane, Pomme, gaufre, gauffre"
DESSERT_2_PREFERE = "Yaourt, compote, fruit"
```

- Les mots-clés sont séparés par des virgules, **par ordre de priorité** : le premier qui correspond à un article disponible gagne.
- La casse est ignorée, mais **pas les accents**. Sur le site, les noms sont en majuscules sans accent (`PATE JAMBON EMMENTAL`), donc mets `Pate` **et** `Pâte`.
- Si aucun mot-clé ne correspond, le bot prend **le premier article disponible**, quel qu'il soit.
- Un plat sans image se commande directement au clic, sans fenêtre de confirmation. Le bot gère les deux cas.

Astuce : le mail récapitulatif joint des captures de tous les plats et desserts disponibles, pratique pour affiner ta liste.

### 4. Créer un token GitHub pour cron-job.org

Le planificateur intégré de GitHub est souvent en retard, voire saute des exécutions. C'est donc cron-job.org qui lance le workflow à l'heure.

1. Va sur https://github.com/settings/personal-access-tokens/new (*Fine-grained token*).
2. Donne un nom, choisis une expiration (note la date : après, le bot s'arrête).
3. **Repository access** : *Only select repositories* puis ton dépôt, uniquement.
4. **Permissions > Repository permissions > Actions : Read and write**. Laisse le reste à « No access ».
5. Génère le token et **copie-le tout de suite** : il ne s'affiche qu'une fois.

### 5. Configurer cron-job.org

Crée un « cronjob » avec :

- **URL** : `https://api.github.com/repos/TON_PSEUDO/TON_DEPOT/actions/workflows/commande.yml/dispatches`
- **Méthode** : `POST` (onglet Avancé)
- **En-têtes** :
  - `Authorization` : `Bearer TON_TOKEN`
  - `Accept` : `application/vnd.github+json`
  - `Content-Type` : `application/json`
- **Corps** : `{"ref":"main"}`
- **Fuseau horaire** : `Europe/Paris`
- **Planning** (mode « Personnalisé ») : `2,20 6 * * 1,2` (6h02 et 6h20, lundi et mardi)

Le second horaire sert de secours : si le premier a échoué, le bot réessaie. Si la commande est déjà passée, il ne fait rien.

Clique sur **Test de fonctionnement** : la réponse doit être **204**. Active aussi l'historique des réponses et les notifications d'échec.

> Les jours de commande se règlent à **deux endroits** : le planning de cron-job.org (`1,2` = lundi, mardi) et les lignes `cron:` de `commande.yml` (`1-2`). Change les deux si tu veux d'autres jours.

### 6. Tester

- **Le mail** : onglet **Actions > Commande Repas > Run workflow**, coche **uniquement `test_mail`**. Un mail de test est envoyé avec de faux choix, sans toucher au site.
- **Le déclenchement** : le test de cron-job.org doit répondre 204 et une exécution apparaît dans l'onglet Actions. Hors de la fenêtre 6h-10h, elle sort aussitôt sans rien commander, c'est voulu.
- **Un vrai essai** : lance **Run workflow** avec **`force` coché**. **Attention : le bot commande et paie vraiment 1 €.** Ne le fais que si des plats sont disponibles et que tu veux le repas.

## Comment ça marche

1. cron-job.org appelle l'API GitHub à 6h02 (puis 6h20 en secours).
2. Le workflow vérifie qu'il est entre **6h et 10h à Paris** (les commandes ouvrent à 6h et ferment à 10h).
3. **Anti-doublon** : si une commande a déjà réussi aujourd'hui, un marqueur existe et le workflow s'arrête. Si le bot a échoué, il n'y a pas de marqueur et la tentative suivante recommence.
4. Playwright (un navigateur sans écran) joue le parcours et prend des captures à chaque étape.
5. Si la commande réussit, un mail récapitulatif part avec tes choix, ton solde restant et les captures des plats disponibles.

Le bot ne sait pas si tu as commandé à la main. Dans ce cas, désactive la tâche cron-job.org ce jour-là.

## Voir ce qui a été commandé

- le **mail récapitulatif** ;
- les **logs** de l'étape « Lancer la commande » (lignes `Article choisi : …`) ;
- l'**artifact `captures-commande`** en bas de la page de la run : `10_9_Valider_et_payer.png` montre le panier avant paiement.

## Réglages dans `commande.yml`

Dans l'étape « Mail récapitulatif » :

- `SEUIL_SOLDE: "1.00"` : en dessous de ce solde (en €), le mail contient un avertissement « à recharger » ;
- `MAIL_A_CHAQUE_COMMANDE: "true"` : mets `"false"` pour ne recevoir un mail que lorsque le solde est bas.

## Si tu n'es pas au même endroit

Le bot est écrit pour le service **Wenov Euratech (midi)**, le lieu **Casier Wenov** et la formule **Click & Collect Casier**. Pour un autre service, adapte les textes recherchés dans la fonction `commander()` de `bot.py` (`Wenov Euratech`, `Casier Wenov…`, `Formules`, `FORMULE CLICK & COLLECT CASIER`). Pour un autre serveur mail que Gmail, change `smtp.gmail.com` dans `mail_commande.py`.

## Problèmes fréquents

| Symptôme | Cause probable |
|---|---|
| cron-job.org répond **401** | token faux, expiré, ou `Bearer ` manquant devant |
| cron-job.org répond **404** | nom du dépôt ou du fichier workflow incorrect, ou fichier absent de `main` |
| cron-job.org répond **422** | la branche n'est pas `main` : corrige le corps de la requête |
| L'exécution dure 3 secondes et rien n'est commandé | hors fenêtre 6h-10h, ou déjà commandé aujourd'hui (voir les logs de « Vérifier la fenêtre horaire » et « Décider ») |
| Erreur sur un clic (timeout) | plus de plats, déjà commandé (le site propose alors un choix de date), ou le site a changé. Regarde `99_ERREUR_SCREENSHOT.png` et `99_ERREUR_PAGE.html` dans l'artifact |
| Aucun mail reçu | secrets mail absents ou faux ; regarde aussi les spams et les logs de l'étape « Mail récapitulatif » |
| Plus aucune exécution après des semaines | sur un dépôt **public**, GitHub désactive les workflows après 60 jours sans activité : réactive-le dans l'onglet Actions. Le token a aussi pu expirer |

Quand un essai plante en cours de route, une réservation non payée peut rester ouverte sur le site : annule-la avec « Annuler la réservation ».

## À savoir

- Le bot **paie réellement** à chaque commande : surveille ton solde.
- Il dépend de la mise en page du site : si Moneweb change son interface, des sélecteurs devront être ajustés.
- N'utilise-le que pour **ton propre compte**, et à tes risques : renseigne-toi sur les conditions d'utilisation de ta plateforme.
- Ne publie jamais tes secrets, ton token, ni de capture qui les montre. Si l'un d'eux fuite, supprime-le et recrées-en un.