# Les jeux gratuits de Geekozor — mémo pour Claude

Ce fichier est lu automatiquement au début de chaque conversation ouverte dans ce dossier. Mis à jour le 14/11/2026.

## Le propriétaire
- Débutant complet (« j'y connais rien ») : Claude fait tout de A à Z et explique simplement, en français.
- Les comptes, les clés et les paiements restent les siens : il les crée et les saisit lui-même.
- Les clés ne sont jamais collées dans le chat. Elles vont dans `.env` (ignoré par git) ou dans les secrets GitHub.
- On ne contourne pas les conditions d'utilisation des API.
- Il aime qu'on lui propose des idées d'amélioration, puis il choisit lesquelles faire.

## Le projet
- Appli web installable (PWA, sans store) qui liste les jeux gratuits sur toutes les plateformes, en 5 langues (fr, en, it, de, es).
- But : gagner de l'argent plus tard avec des pubs (AdSense) et des liens affiliés.
- Code sans framework :
  - `public/` contient le site : `app.js` (module), `noms.js`, `style.css`, `sw.js`, `index.html`.
  - `scripts/update.mjs` construit `public/data/jeux.json` et les fiches `public/data/jeux/<id>.json`.
- Mise à jour toutes les heures par GitHub Actions (`.github/workflows/maj.yml`), qui publie sur GitHub Pages. Le PC du propriétaire peut rester éteint.
- Si une source tombe en panne, `data/alertes.txt` fait échouer le workflow et GitHub envoie un e-mail.

### Onglets et sources
| Onglet | Source |
|---|---|
| Jeux offerts, Bientôt gratuit | GamerPower, Epic (`freeGamesPromotions`, heure de fin exacte) et recherche Steam des jeux à -100 % (`scripts/steam.mjs`, id `steam<appid>`, sans date de fin ; ajouté le 20/11/2026). Prime Gaming : pas de source publique fiable, pas branché. Ubisoft / EA : passent par GamerPower quand ils offrent un jeu |
| Bonus & DLC | GamerPower |
| Free-to-play | FreeToGame (PC), jeux gratuits GOG, consoles depuis `data/f2p-consoles.json` |
| Indés | flux RSS itch.io, filtré (adultes, fangames) grâce aux étiquettes des pages |
| Démos | GOG, Nintendo Europe (150 démos Switch / Switch 2 les plus téléchargées) et Steam (100 démos, fiche lue 60 par passage, cache `steamDemo`, sans anglais ni français = écartée), présentées en alternance. Nintendo donne lui-même textes et liens en fr/de/it/es (`g.trad`, `g.liens`), donc pas de traduction Claude pour eux. Vidéos et captures des démos Nintendo : cherchées sur Steam puis Xbox (`nomRecherche` enlève « Nintendo Switch 2 Edition »…) ; 94 / 146 en ont, les jeux Nintendo maison n'en ont pas (lien de recherche YouTube) |
| Libres & rétro | `data/jeux-libres.json` puis la section « Rétro légal 👑 » : `data/retro.json` (titre exact GOG + description écrite à la main), jeux retirés du Free-to-play par update.mjs (type `retro`), vidéos via `data/bandes-annonces.json` (chaîne Squakenet, faute de bande-annonce officielle). Règle (20/11/2026) : aucun lien vers abandonware, ROMs ou téléchargements non autorisés |

### Ajouts du 20/11/2026 (soir)
- « 🎮 Gratuit ce week-end » (onglet Jeux offerts, après « Bientôt gratuit ») : liste `essais` (type `essai`), source = mises en avant officielles Steam (`api/featuredcategories`, « Free Weekend »). Pas de date de fin dans la source : disparaît quand Steam retire la mise en avant. Pas d'alerte, pas compté dans les économies.
- Vidéos TikTok de Geekozor : `public/tiktok.json` (`jeu` = id ou titre exact, `video` = lien https://www.tiktok.com/@…/video/…, tout autre lien est ignoré). Bouton dans la fiche. Lu par le navigateur.
- Tableau de bord du propriétaire : `public/tableau.html` (lié nulle part, noindex). Chiffres GoatCounter publics (visites, vues `jeu/`, clics `clic/`, partages, onglets, réseaux) + `public/data/stats.json` écrit par update.mjs (abonnés OneSignal si la clé le permet, 30 dernières alertes avec reçues/cliquées, alertes des sources). Public mais sans donnée personnelle.

### Cartes
- Compte à rebours « Encore 2 j 5 h », puis « Plus que 5 h 12 min » le dernier jour, mis à jour chaque minute.
- Compteur « Tu as économisé X € » (onglets à offres) : valeur gardée dans `localStorage.economies` au moment où on coche « Je l'ai récupéré ».
- Rappel de fin d'offre : notification à tous les abonnés 24 h avant la fin (`aNotifier`). Pas filtré sur « récupéré » : cette case n'existe que sur le téléphone.

### Fiches de jeu
- Vidéos et captures : Steam d'abord, sinon la boutique Xbox, sinon `data/bandes-annonces.json` (YouTube) pour la vidéo et le champ `captures` de `f2p-consoles.json` pour les captures.
- Depuis le 20/11/2026 :
  - Jeux et démos GOG sans vidéo : bandes-annonces YouTube de la fiche api.gog.com (`cache.gogVideos`, 100 par passage, vérifiées par oEmbed).
  - Indés itch.io : captures (version 794x1000, pas l'originale en 4K) et vidéo YouTube lues sur la page du jeu (`mediasItch`, `cache.itchMedias`, 10 pages relues par passage à cause des HTTP 429).
  - Restent sans vidéo : beaucoup de FreeToGame (l'API n'en donne pas), les démos Nintendo maison, Luanti et Freeciv (pas de bande-annonce officielle). `bandes-annonces.json` vaut aussi pour les jeux libres depuis le 20/11/2026.
- Les images des jeux libres viennent de Wikimedia, avec leur crédit.

### Listes faites à la main dans `data/`
- `f2p-consoles.json` : 43 jeux, vérifiés le 14/11/2026. Sert aussi aux free-to-play PC / navigateur absents de FreeToGame (ex. OGame, ajouté le 15/11/2026). Pour un jeu absent de Steam et de la boutique Xbox, on met à la main `image` et `captures` (liste d'adresses, qui vont seulement dans la fiche) : images officielles de l'éditeur, appelées directement chez lui (si l'éditeur les change, elles disparaissent).
  - OGame : images de `secure-asset-delivery.gameforge.com` (page https://gameforge.com/en-US/play/ogame). L'autre serveur d'images de cette page, `rgw-txx01.gfsrv.net`, ne répond pas depuis l'extérieur.
- `offerts-manuels.json` (16/11/2026) : jeux offerts que GamerPower rate (jeux Steam gratuits avant de devenir payants…). `fin` : le jeu sort tout seul de la liste après ; `null` si non annoncée (Radiant Exodus), à retirer à la main. Image, vidéos et captures viennent de Steam ; traductions à la main dans `cache.trad`. Pistes pour en trouver : SteamDB « Free to keep » (bloque les robots, à regarder à la main), GamingHQ, Nerdzap.
- `bandes-annonces.json` : un identifiant = secours si aucune vidéo, une liste [trailer, gameplay] = s'ajoute à celles de Steam, `_steam` = numéro Steam du jeu de base pour un playtest ou un DLC (25/12/2026) ; vaut aussi pour les offres, le week-end et les démos depuis le 05/12/2026 ; sans captures, la fiche prend 3 images tirées de la vidéo (hq1-3) (ex. OGame : « OGame Cinematic Trailer », chaîne officielle)
- `jeux-libres.json`. Champs en plus (22/11/2026) : `retro: true` = section « Rétro légal » (jeux rendus gratuits par leurs ayants droit, hors GOG : Steam, ScummVM, oldunreal.com, classicdosgames.com…, vérifiés à la main), `steam` = numéro de fiche Steam pour les médias (jeu retiré de la vente ou nom différent), `captures` = liste d'images pour la fiche. Sans image officielle (StarCraft, Xargon, CM 01/02) : miniature de la vidéo YouTube.
- `exclusions.json` : jeux à masquer.
- `annonces.json` (22/11/2026) : notifications écrites à la main (`id`, `titre`/`texte` fr+en, `url` = `#<id du jeu>`, `image`), envoyées une seule fois à tous les abonnés au passage suivant (`cache.annoncesEnvoyees`). Pour une nouvelle annonce : ajouter une entrée avec un nouvel `id`.
- `public/choix-du-roi.json` (19/11/2026) : 1 à 3 « Choix du Roi » par onglet, sauf Bonus & DLC (choix confié à Claude par le propriétaire le 20/11/2026) (`jeu` = id ou titre exact ; id pour Indés et Démos, un titre peut y exister deux fois ; `verdict`). Ceux des Jeux offerts expirent avec l'offre : à renouveler. Chaque jeu qui entre dans le fichier déclenche une notification à tous les abonnés au passage suivant (une seule pour tout le lot, `messageRoi`, déjà annoncés dans `cache.roiNotifies`). Carte remontée en tête de sa liste, badge doré, verdict à la place de la description. Lu par le navigateur, pas par update.mjs.

### Décisions déjà prises
- Pas de notes de jeux.
- Badges de langue (20/11/2026), seulement depuis le champ Steam `supported_languages`, jamais le titre ni la description : « VF » si français avec voix (`*`) et au plus 16 langues avec voix (au-delà, le développeur a tout coché : pas de badge), « FR » si textes seulement, rien sinon. `francais()` dans `scripts/titres.mjs` ; fiches marquées `regle2` dans le cache.
- Prix (20/11/2026) : vrai prix en euros de la boutique d'abord (Epic `country=FR`, Steam `cc=fr` pour les offres Steam), sinon conversion du dollar affichée avec « env. ».
- Mise à jour toutes les heures.
- RAWG retiré : le propriétaire ne voulait pas demander de clé. Il est remplacé par la liste consoles.
- Wikidata a été testé et rejeté : incomplet, et il liste des jeux fermés.
- Sources rejetées :
  - Reddit : API payante.
  - Boutique PlayStation et API Epic : pas d'accès public.
  - IGDB : partenariat obligatoire pour un usage commercial.
  - Prime Gaming et Game Pass : ce sont des abonnements.

### Traductions
- Choix du propriétaire (15/11/2026) : français seulement. L'italien, l'allemand et l'espagnol affichent l'anglais (`LANGUES = ['fr']` dans update.mjs).
- Les 756 descriptions courtes présentes le 15/11/2026 ont été traduites à la main par Claude dans la conversation, sans API, et rangées dans `cache.trad` (clé = hash de la description).
- Les nouveaux jeux arrivent en anglais. Claude (`claude-opus-5-5`) les traduit tout seul seulement si `ANTHROPIC_API_KEY` est présente. Sinon, on peut refaire une traduction à la main de temps en temps dans une conversation.
- Descriptions longues (15/11/2026) : les 416 de FreeToGame traduites à la main par Claude, dans `cache.trad` (clé = hash du texte), copiées dans la fiche en `tradLongue`. Nintendo donne les siennes en fr/de/it/es. Les nouvelles fiches FreeToGame arrivent en anglais (l'API ne traduit que les courtes).
- Instructions « Comment le récupérer » (15/11/2026) : les 60 textes différents traduits à la main par Claude, dans `cache.trad` (clé = hash du texte), copiés dans la fiche en `tradInstructions`. Les nouvelles arrivent en anglais (l'API ne les traduit pas) : à refaire à la main de temps en temps.

## Déjà fait
- Filtres : plateformes, genre, tri, recherche. Une seule plateforme à la fois depuis le 13/12/2026 (re-cliquer = « Toutes ») ; avant, on pouvait en cumuler.
- Design « premium » (en ligne le 13/12/2026), aligné sur geekozor.github.io/accueil et le guide : fin de `style.css` (fond #08080a, Space Grotesk partout, boutons et onglet actif en dégradé bleu-violet du logo, halos colorés, barre d'onglets transparente en haut puis verre sombre au défilement (animation-timeline), or pour le Roi, fiche animée à l'ouverture et à la fermeture en CSS). Les icônes de l'appli restent celles d'avant.
- Fiche de jeu à l'adresse `#<id>` : un lien partagé l'ouvre directement, le bouton retour la ferme.
- Bouton Partager. Compteur « X $ de jeux offerts » retiré le 19/11/2026 : même sans les lots, les prix IndieGala gonflés (29,99 $ le petit jeu) en faisaient plus de la moitié. Prix affichés en euros (`public/prix.js`, taux fixe).
- Badges « Nouveau » et « Plus que N h ».
- Messages clairs quand une liste est vide, et affichage par paquets de 40.
- Jeux suivis ★, étape 1 : mémorisés sur le téléphone (localStorage `suivis`), avec un bandeau à l'ouverture et un filtre « Mes jeux suivis ».
- Case « Je l'ai récupéré » (localStorage `recuperes`).
- Notifications push OneSignal (19/11/2026, compte du propriétaire, offre gratuite, App ID dans `scripts/notifications.mjs` et `app.js`, clé dans le secret `ONESIGNAL_API_KEY`) : bouton « 🔔 Me prévenir » dans l'en-tête (iPhone hors appli installée : explication), service worker à part dans `public/push/`. Le script horaire envoie « nouveau jeu » et « moins de 24 h » (jeux seulement, pas les DLC, groupés par passage, mémoire `cache.notifies`, premier passage silencieux). Le SDK ne marche que sur https://geekozor.github.io (pas en local). Pas encore de choix des plateformes (6 étiquettes max en gratuit).
- Historique « Déjà offerts » en bas de l'onglet Jeux offerts (15/11/2026) : `cache.offresVues` note les jeux offerts en cours, ceux qui disparaissent de GamerPower passent dans `cache.historique` (dates + valeur). Total sur tout l'historique, 200 derniers dans jeux.json. Commencé le 15/11/2026 : les sources ne donnent pas les offres passées.

## Tests et aperçu local
```
node --test scripts/titres.test.mjs scripts/plateformes.test.mjs scripts/prix.test.mjs scripts/notifications.test.mjs
npm run maj
python -m http.server 8765 --directory public
```
- `npm run maj` lit `.env`.
- Le serveur Python donne l'aperçu sur http://localhost:8765.

## Prochaine étape : la mise en ligne
1. Fait le 14/11/2026 : compte `geekozor`, dépôt public https://github.com/geekozor/jeux-gratuits (branche main, poussé). Site prévu : https://geekozor.github.io/jeux-gratuits/
2. Fait le 14/11/2026 : Pages activé, site en ligne et premier workflow réussi. Secret `ANTHROPIC_API_KEY` reporté : pas encore de crédits API, le site tourne sans traductions en attendant.
3. Fait : `og:image` et `og:url` en adresses github.io complètes (à changer si nom de domaine).
4. Vérifier que les e-mails d'échec GitHub Actions sont activés.
5. Le chemin des traductions Claude n'a jamais tourné avec une vraie clé : à tester.

## Pour plus tard (déjà acceptés ou notés)
- **Notifications par jeu (étape 2 des jeux suivis)**, après la mise en ligne :
  - Un Cloudflare Worker avec un stockage KV et des notifications web-push, environ 250 lignes. Le propriétaire crée le compte Cloudflare.
  - On ne stocke ni nom ni e-mail ; une mention est à ajouter à la page de confidentialité.
  - Choisi plutôt que OneSignal, parce qu'il faut des préférences par utilisateur. (Les alertes générales, elles, passent par OneSignal depuis le 19/11/2026.)
  - Sur iPhone, les notifications ne marchent que si l'app est installée sur l'écran d'accueil.
- **Moins dépendre de GamerPower** (noté le 19/11/2026) : ajouter Steam (recherche boutique, jeux à -100 % « à garder »), GOG (catalogue, prix 0) et itch.io (promos à -100 %) en direct, comme Epic, en gardant GamerPower (il reste seul pour Bonus & DLC : clés des sites partenaires). But : la liste survit à une panne de GamerPower, et moins de jeux à ajouter à la main dans `offerts-manuels.json`. Steam d'abord. À tester, et conditions d'utilisation à lire.
- **Choix des plateformes pour les notifications** (OneSignal, 6 étiquettes max en gratuit, en regroupant les plateformes).
- **Onglet « Bons plans »** : les promos de CheapShark, avec les liens affiliés du propriétaire. Pas les alertes e-mail de CheapShark.
- **Monétisation** : pages légales, bandeau cookies, nom de domaine (AdSense refuse github.io), AdSense, emplacement de pub dans la fiche, liens affiliés.
- **Pour attirer du monde** : chaîne Telegram ou Discord qui publie toute seule les nouveaux jeux offerts ; statistiques sans cookies (GoatCounter : fait, compte `geekozor`. `stat()` dans app.js compte les pages `onglet/<onglet>` et `jeu/<id>`, et les événements `clic/<id>` (bouton vers la boutique, titre « Jeu → domaine ») et `partage/<id>`).
- **Référencement** : filtres dans l'adresse (`#f2p/ps5/...`) et une page par jeu.
- **Petites choses** :
  - Filtres par boutique Steam, Epic ou GOG.
  - Regrouper les genres rares (RPG, MMO…).

## À surveiller dans la liste consoles
- Non confirmés : Sky sur PS5 ; Pokémon UNITE, Fall Guys et Disney Speedstorm encore actifs ?
- Pokémon UNITE : image officielle `https://unite.pokemon.com/images/share-fb.jpg` (20/11/2026), appelée chez eux.
- Filtres PS5 / Xbox Series / Switch 2 : ils montrent aussi les jeux PS4 / Xbox One / Switch (rétrocompatibilité, table `AUSSI` dans app.js). Code `switch2` = version Switch 2 native (Fortnite, Apex ; Apex a quitté la Switch 1 en août 2026).
- Revoir la liste tous les 2 ou 3 mois : fermetures, nouvelles consoles.
