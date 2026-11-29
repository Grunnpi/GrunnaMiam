# GrunnaMiam

Application web de recettes de cuisine : recherche par ingrédients (requis / optionnel / exclu), par tags et par titre, listes de préférences, photos par étape, import/export ZIP.

Les données sont stockées **sur le serveur** (pas dans le navigateur) et partagées entre tous les appareils. Les visiteurs sans compte consultent en **lecture seule** ; les utilisateurs identifiés ajoutent, modifient et suppriment des recettes.

- Front : React 19 + Vite + Tailwind, installable en PWA.
- Back : un petit serveur Node.js **sans aucune dépendance npm** (`server/`), qui sert le site compilé et l'API sur un seul port.
- Pas de Docker, pas de base de données externe : tout est dans un dossier `data/`.

## Sommaire

1. [Fonctionnalités](#fonctionnalités)
2. [Démarrage rapide (poste de dev)](#démarrage-rapide-poste-de-dev)
3. [Créer une recette depuis un texte](#créer-une-recette-depuis-un-texte)
4. [Partager une recette](#partager-une-recette)
5. [Imprimer un livret](#imprimer-un-livret)
6. [Comptes et droits](#comptes-et-droits)
7. [Installation sur un Synology](#installation-sur-un-synology)
8. [Mise à jour depuis l'application](#mise-à-jour-depuis-lapplication)
9. [Configuration](#configuration)
10. [Scripts et commandes](#scripts-et-commandes)
11. [Données et sauvegarde](#données-et-sauvegarde)
12. [API](#api)
13. [Structure du projet](#structure-du-projet)
14. [Dépannage](#dépannage)

## Fonctionnalités

| | Visiteur (sans compte) | Utilisateur | Administrateur |
|---|:-:|:-:|:-:|
| Consulter, rechercher, filtrer | ✅ | ✅ | ✅ |
| Exporter les recettes (ZIP) | ❌ | ✅ | ✅ |
| Imprimer un livret de recettes | ❌ | ✅ | ✅ |
| Créer une recette depuis un texte (OCR) | ❌ | ✅ | ✅ |
| Créer / modifier / supprimer une recette | ❌ | ✅ | ✅ |
| Importer un ZIP, tout supprimer | ❌ | ✅ | ✅ |
| Utiliser les listes de préférences : voir, afficher, créer, modifier, supprimer (☰ Menu → Mes listes) | ❌ | ✅ | ✅ |
| Gérer les comptes | ❌ | ❌ | ✅ |
| Mettre à jour l'application | ❌ | ❌ | ✅ |

- **Recherche par titre** : insensible à la casse et aux accents ; tous les mots saisis doivent figurer dans le titre. Se combine avec les filtres ingrédients, tags et listes.
- **Menu** (comptes connectés uniquement) : un seul bouton **☰ Menu** regroupe *Nouvelle recette* (saisir, ou depuis un texte), *Listes* (mes listes de préférences), *Impression* (livret) et *Gestion* (export, import, version, mise à jour, suppression de toutes les recettes). Pour un administrateur, une rubrique *Administration* donne accès au *Journal d'audit* (fenêtre séparée). Un visiteur sans compte ne voit que la recherche et la connexion.
- **Origine** : champ facultatif de chaque recette (livre, site, personne…), affiché dans un bloc « Origine » sur la page de la recette et dans le livret ; un lien `https://…` est cliquable. Il se renseigne dans le formulaire et dans « Depuis un texte ».
- **Tag `new`** : proposé par défaut à la création d'une recette (formulaire et « Depuis un texte »), pour retrouver les recettes récentes avec le filtre par tags ; il se retire comme n'importe quel tag.
- **Petit écran** : la recherche (titre, ingrédients, tags) est **repliée par défaut** derrière la barre « 🔍 Rechercher et filtrer » (qui indique le nombre de filtres actifs) ; le header est réduit et la version s'affiche dans *Menu → Gestion*.
- **Header** : sur grand écran, affiche la version, le commit git et l'heure de démarrage du serveur.
- **Suppression d'une recette** : bouton « Supprimer » sur la page de la recette, avec confirmation. Ses photos sont effacées du disque et elle est retirée des listes.
- **Partage** : chaque recette a un lien direct (`…/recette/123`) et un bouton **↗ Partager**, accessibles à tous (voir [Partager une recette](#partager-une-recette)).

## Démarrage rapide (poste de dev)

Prérequis : Node.js récent (la version indiquée dans `.mise.toml` convient ; Vite 8 demande au minimum Node 20.19 ou 22.12).

```sh
npm install
npm run dev
```

Ouvrir http://localhost:8443. L'API est montée directement dans le serveur de dev : rien d'autre à lancer. Les données sont écrites dans `./data`.

Au tout premier lancement, l'application demande de **créer le compte administrateur**, puis charge 10 recettes d'exemple (supprimables avec *Menu → Gestion → Supprimer toutes les recettes*).

Tester comme en production :

```sh
npm run build
npm start          # http://localhost:3100
```

## Créer une recette depuis un texte

Le bouton **☰ Menu → Depuis un texte (OCR)** (comptes connectés) crée une recette à partir d'un texte copié, typiquement celui du **« Texte en direct » de l'iPhone** :

1. Sur l'iPhone, ouvrez l'appareil photo, visez la recette, touchez le bouton « Texte en direct », puis *Tout sélectionner* → *Copier* (marche aussi sur une photo ou une capture d'écran, dans l'app Photos).
2. Dans l'application, ouvrez **Depuis un texte**, collez le texte, touchez **Analyser le texte**.
3. Vérifiez l'écran de résultat, corrigez ce qui doit l'être, touchez **Créer la recette**. Une photo peut être ajoutée ensuite avec *Modifier* (en attendant, la recette porte une vignette neutre, qui n'est pas imprimée dans les livrets).

**Ce qui est reconnu**

| Élément | Comment |
|---|---|
| Nettoyage | Caractères invisibles de l'OCR, puces, signes parasites ; fractions (½, ¼…) conservées |
| Titre | Première ligne si elle ressemble à un titre (courte, sans point final, pas un ordre de cuisine). Sinon le champ reste vide et il faut le saisir |
| Personnes, temps, difficulté | Lignes du type « Pour 4 personnes », « Préparation : 15 min », « Cuisson : 20 min », « Difficulté : facile ». Sans indication de temps, il est estimé en additionnant les durées citées dans les étapes |
| Ingrédients | Titre « Ingrédients » s'il existe ; sinon, le bloc de lignes qui commence par une quantité (« 350 g de potimarron », « 2 c. à soupe d'huile », « ½ sachet de levure », « Le zeste de ½ citron ») et les lignes courtes qui suivent (« Fleur de sel »). Les ingrédients sans quantité reçoivent « au goût » |
| Étapes | Un paragraphe = une étape ; les lignes coupées par l'OCR sont recollées ; les numéros (« 1. », « Étape 2 ») sont retirés. Le titre court de chaque étape est le début de sa première phrase |

**Rapprochement avec vos ingrédients existants**

Chaque ingrédient est comparé à la liste d'ingrédients déjà utilisés dans vos recettes (casse, accents et pluriels ignorés ; « bio », « frais », « du moulin »… ne comptent pas) :

- **✓ Dans votre liste** : l'ingrédient existe déjà ; son nom est repris tel que vous l'utilisez (« poivre du moulin » devient « poivre » si « poivre » existe).
- **Proche de « sel » — Utiliser** : un ingrédient voisin existe (« fleur de sel » → « sel », « zeste de citron » → « citron », faute de frappe « ricota » → « ricotta »). Le nom n'est remplacé que si vous cliquez sur **Utiliser**.
- **Nouvel ingrédient** : rien de proche n'existe ; le nom est gardé tel quel.

Tout reste modifiable : quantités, noms (avec suggestions de votre liste), ajout, suppression, et pour les étapes le titre, le texte et l'ordre.

**Normaliser le texte avec Gemini (facultatif)**

Quand l'OCR est de mauvaise qualité (erreurs de lettres, lignes coupées, symboles parasites), l'écran de saisie propose un **prompt prêt à l'emploi** pour Gemini (ou une autre IA) :

1. Touchez **Copier le prompt** (ou ouvrez **Voir le prompt** pour le lire ; **Ouvrir Gemini** ouvre le site).
2. Collez-le dans Gemini, puis ajoutez le texte de la recette, ou joignez directement la photo.
3. Copiez la réponse de Gemini et collez-la dans la zone de texte, puis **Analyser le texte**.

Le prompt demande à Gemini de ne **pas réécrire** : il garde les phrases d'origine, corrige seulement les erreurs d'OCR évidentes et met la recette au format que l'analyseur reconnaît le mieux (titre, `Pour N personnes`, `Préparation : …`, `Ingrédients`, `Préparation`, une étape par ligne). Quand Gemini n'est pas sûr d'un mot ou d'un nombre, il ajoute **`[?]`** : l'écran de vérification met ces champs en rouge et affiche un avertissement tant qu'il en reste. Le texte du prompt est dans `src/geminiPrompt.ts` : modifiez-le là si vous voulez changer les consignes.

> Gemini est un service externe : le texte ou la photo que vous lui donnez lui est transmis. Sans le prompt, l'analyse reste entièrement locale.

L'analyse se fait dans le navigateur, sans envoyer le texte à un service externe. C'est une aide à la saisie : le résultat est à relire, surtout avec un OCR de mauvaise qualité.

## Partager une recette

Chaque recette a un **lien direct** de la forme `https://votre-adresse/recette/123`.

- **Bouton ↗ Partager** (en haut de la page d'une recette, visible même sans compte) : sur iPhone et Android, il ouvre la feuille de partage du téléphone (Messages, WhatsApp, Mail…). Sur ordinateur, ou si le partage natif n'est pas disponible (il exige HTTPS), le lien est **copié** (« ✓ Lien copié ») ; si le navigateur refuse la copie, le lien s'affiche pour être copié à la main.
- **Lien direct** : l'adresse du navigateur suit la recette ouverte (`/recette/123`), on peut donc la copier, l'ajouter aux favoris ou la recharger, et les boutons *précédent* / *suivant* du navigateur fonctionnent. Un lien vers une recette supprimée ouvre la liste avec le message « Cette recette n'existe plus, ou le lien est incorrect ».
- **Aperçu dans les messageries** : pour une adresse `/recette/123`, le serveur ajoute au site le titre, une description (celle de la recette, sinon le temps, le nombre de personnes et les premiers ingrédients) et la photo : la messagerie affiche alors une carte. La vignette neutre des recettes sans photo n'est pas utilisée comme image.

**Bon à savoir**

- Le destinataire voit la recette **en lecture seule**, sans compte, comme n'importe quel visiteur.
- Le lien ne fonctionne que pour les personnes qui **atteignent le serveur** : sur un NAS accessible uniquement depuis la maison, seuls les appareils du réseau local (ou connectés par VPN) peuvent l'ouvrir, et les messageries en ligne (WhatsApp, iMessage…) n'afficheront pas d'aperçu. Pour partager avec l'extérieur, il faut exposer le serveur en HTTPS (voir [Installation sur un Synology](#installation-sur-un-synology)).
- Ce n'est pas un lien « secret » : le numéro de la recette suffit, et toutes les recettes sont de toute façon consultables par quiconque atteint le serveur.

## Imprimer un livret

Le bouton **☰ Menu → Livret imprimable** (comptes connectés) ouvre un écran qui met en page les recettes en petit cahier au format A5, prêt à imprimer.

**Réglages disponibles**

| Réglage | Effet |
|---|---|
| Mise en page | *Cahier* (A4 paysage, deux pages A5 par face, pages dans l'ordre d'imposition) ou *Pages A5 à la suite* |
| Titre | Titre de la couverture |
| Couverture, sommaire | Activables séparément ; le sommaire indique le numéro de page de chaque recette |
| Photo principale, photos des étapes | Activables séparément (sans photos : moins de pages et moins d'encre) |
| Ordre | Alphabétique ou ordre de l'application |
| Recettes | Cases à cocher, filtre par titre, « Seulement une liste… » pour reprendre une liste de préférences |

**Mise en page automatique** : chaque recette commence sur une nouvelle page ; ses blocs (en-tête, ingrédients, étapes) sont répartis sur autant de pages A5 que nécessaire, sans couper une étape en deux. En mode cahier, le nombre de pages est complété à un multiple de 4 avec des pages de **notes** lignées, et la dernière page est le dos. Un message prévient si une étape est trop longue pour tenir sur une page (elle serait coupée) : raccourcissez-la ou désactivez les photos.

**Imprimer en cahier**

1. Choisissez *Cahier*, vérifiez l'aperçu (chaque feuille est montrée en recto puis en verso), cliquez sur **Imprimer**.
2. Dans la fenêtre d'impression du navigateur : papier **A4**, orientation **paysage**, marges **Aucune**, échelle **100 %**, option **Graphiques d'arrière-plan** cochée, recto verso en **retournant sur le bord court**.
3. Empilez les feuilles dans l'ordre d'impression (la feuille 1 au-dessus), pliez l'ensemble en deux et agrafez au pli.

Avec *Pages A5 à la suite*, chaque page est imprimée sur du A5 (ou enregistrée en PDF A5) dans l'ordre normal ; pour en faire un cahier, utilisez la fonction « livret » de l'imprimante ou du lecteur PDF.

> Astuce : « Enregistrer en PDF » dans la fenêtre d'impression donne un fichier à imprimer plus tard ou chez un imprimeur. Faites un premier essai avec 2 ou 3 recettes pour vérifier le sens du recto verso sur votre imprimante.

## Comptes et droits

- **Premier compte** : tant qu'aucun compte n'existe, l'application affiche « Créer le compte administrateur ». Pour ne pas laisser un autre visiteur vous devancer, créez-le immédiatement après un déploiement, ou en ligne de commande (voir plus bas).
- **Gestion** : bouton de compte dans le header (« Connexion », puis votre nom). Un administrateur y crée des comptes (rôle *Utilisateur* ou *Administrateur*), réinitialise des mots de passe et supprime des comptes. Chacun peut changer son propre mot de passe.
- **Mots de passe** : 12 caractères minimum, hachés avec scrypt (sel aléatoire par compte). Sont refusés : les mots de passe qui contiennent le nom d'utilisateur, une suite répétitive ou un fragment courant (« azerty », « password », « 123456 »…). Une phrase de plusieurs mots convient très bien. La règle s'applique à chaque création ou changement de mot de passe (les comptes existants gardent le leur tant qu'il n'est pas changé). Nom d'utilisateur : 3 à 32 caractères (lettres, chiffres, `.`, `-`, `_`), insensible à la casse.
- **Sessions** : cookie `HttpOnly` contenant un jeton aléatoire (le serveur n'en garde que l'empreinte). Une session dure **7 jours au maximum** et se ferme après **48 h sans activité** (réglable : `SESSION_DAYS`, `SESSION_IDLE_HOURS`). Les sessions sont enregistrées dans `data/sessions.json` : elles survivent aux redémarrages et aux mises à jour. Changer ou réinitialiser un mot de passe ferme les sessions ouvertes de ce compte (seule la session qui change son propre mot de passe est conservée). Le cookie est marqué `Secure` quand le site est servi en HTTPS (y compris derrière un proxy inversé qui envoie `X-Forwarded-Proto: https`). Après une mise à jour depuis une version plus ancienne, tout le monde doit se reconnecter une fois.
- **Appareils connectés** : dans *Mon compte → Mes appareils connectés*, chacun voit ses sessions ouvertes (appareil, adresse IP, dernière activité, date de fin), peut en déconnecter une, ou **déconnecter tous les autres appareils** d'un coup. Un administrateur peut aussi déconnecter tous les appareils d'un compte (bouton *Déconnecter* dans la liste des utilisateurs, qui indique aussi la dernière connexion de chacun). Il peut aussi **changer le type d'un compte** (utilisateur ↔ administrateur) avec *Passer admin* / *Passer utilisateur* : le changement est immédiat, on ne peut pas modifier son propre type, et il reste toujours au moins un administrateur.
- **Adresse IP derrière un proxy (Nginx Proxy Manager, Traefik…)** : par défaut, le serveur ne fait confiance qu'à sa propre machine ; l'en-tête `X-Forwarded-For`, falsifiable, est ignoré. Derrière un proxy situé sur une autre machine, le journal et le blocage par IP voient donc toujours l'adresse du proxy. Pour obtenir la vraie adresse des clients : relevez l'adresse affichée dans le journal (c'est celle du proxy), puis mettez-la dans `deploy/config.sh` : `export TRUST_PROXY=192.168.1.20` (plusieurs adresses possibles, séparées par des virgules), et redémarrez. Seules les requêtes venant de ces adresses sont crues. C'est la dernière valeur de `X-Forwarded-For` qui est utilisée, celle que le proxy ajoute lui-même, donc un client ne peut pas se faire passer pour une autre adresse.
- **Journal de connexions** (administrateurs) : *☰ Menu → Administration → Journal d'audit* (fenêtre séparée) liste les 200 derniers événements avec la date, l'adresse IP, l'appareil et **le nom du compte** : connexions réussies, échecs (nom saisi), blocages (par IP ou par compte), déverrouillages, déconnexions, changements ou réinitialisations de mot de passe, création/suppression de comptes, changements de type de compte, appareils déconnectés, recettes créées, modifiées (avec un **lien vers la recette**) ou supprimées (avec leur titre), mises à jour lancées. Les enregistrements répétés de la même recette par le même compte sont regroupés en une ligne pendant 2 minutes, et un enregistrement sans aucun changement n'est pas journalisé. Les filtres combinables (recherche libre, utilisateur, plage de dates, « Échecs seulement ») agissent sur tout le journal, pas seulement sur les derniers événements : la recherche libre ignore la casse et les accents, tous les mots saisis doivent se trouver dans l'événement (libellé, nom, adresse IP, appareil, détail) ; le filtre utilisateur retient les événements faits par le compte ou qui le visent. Le nombre de résultats est affiché (200 plus récents au maximum). Le filtre **Type** sépare les *connexions, comptes et actions sensibles*, les *modifications de recettes* et les **consultations** : chaque visite du site (visiteur anonyme ou membre connecté) est enregistrée, au plus une fois par appareil et par tranche de 30 minutes, ainsi que l'ouverture d'un lien de recette partagé (avec le titre de la recette). Un visiteur sans compte apparaît comme « visiteur anonyme » (on peut le chercher par ce nom). Le site charge toutes les recettes d'un coup : on journalise donc les visites, pas chaque recette ouverte. Le filtre « Échecs seulement » aide à repérer une tentative d'intrusion. Le fichier est `data/auth-log.jsonl` (une ligne JSON par événement, archivé en `auth-log.jsonl.1` au-delà de 3 Mo).
- **Protections** : deux limites se cumulent pour les connexions. **Par adresse IP** : 10 échecs en 10 minutes bloquent temporairement l'adresse. **Par compte** (contre un attaquant qui change d'adresse ou utilise plusieurs machines pour viser un même compte) : les 4 premiers échecs sont tolérés (fautes de frappe), puis le compte est **bloqué 30 secondes, 1 minute, 2, 4, 8… jusqu'à 15 minutes** à chaque nouvel échec ; une connexion réussie remet le compteur à zéro, et il repart aussi de zéro après 24 h sans échec. Pendant un blocage, même le bon mot de passe est refusé (message « Trop d'échecs sur ce compte » avec le temps restant). Les noms inconnus sont comptés de la même façon, pour qu'on ne puisse pas deviner si un compte existe. Le changement de mot de passe est protégé pareillement. Réglages : `LOGIN_FREE_ATTEMPTS`, `LOGIN_LOCK_SECONDS`, `LOGIN_LOCK_MAX_MINUTES`. Les compteurs sont gardés en mémoire : un redémarrage du serveur les remet à zéro. Un administrateur voit les comptes bloqués dans la liste des utilisateurs (« 🔒 Verrouillé … ») et peut les **déverrouiller** tout de suite. Les écritures « inter-sites » sont refusées (`SameSite=Lax` + en-tête `Sec-Fetch-Site`). L'adresse IP des clients est celle fournie par votre proxy de confiance (voir ci-dessus, `TRUST_PROXY`).
- **Session expirée** : si une sauvegarde est refusée, l'interface repasse en lecture seule et un bandeau demande de se reconnecter ; les modifications locales sont alors envoyées automatiquement.

### Gérer les comptes en ligne de commande

Utile pour créer le premier administrateur ou récupérer un accès perdu. Fonctionne serveur allumé ou éteint.

```sh
node server/users-cli.mjs list
node server/users-cli.mjs add <nom> [admin|user]
node server/users-cli.mjs passwd <nom>
```

| Élément | Détail |
|---|---|
| Mot de passe | demandé sans écho (deux fois) ; ou variable `GM_PASSWORD` pour un usage non interactif |
| `DATA_DIR` | doit être le même que celui du serveur (sur le Synology : `. deploy/config.sh` avant la commande) |

## Installation sur un Synology

Le serveur n'a besoin ni de Docker ni de dépendances : seulement Node.js, git (pour la mise à jour depuis l'application) et un dossier.

1. **Node.js** : installez le paquet *Node.js* depuis le Centre de paquets (v20.19+ ou v22.12+ recommandée, nécessaire pour compiler avec Vite 8). Vérifiez avec `node -v` en SSH. À défaut, téléchargez le binaire Linux (x64 ou arm64) sur nodejs.org et renseignez `NODE_BIN` (voir [Configuration](#configuration)).
2. **Git** : installez le paquet *Git Server* (ou tout autre git disponible).
3. **Cloner** le dépôt, par exemple dans `/volume1/web/GrunnaMiam` :
   ```sh
   cd /volume1/web
   git clone <url-du-dépôt> GrunnaMiam
   cd GrunnaMiam
   npm ci
   npm run build
   ```
   Si le dépôt est privé, prévoyez une clé de déploiement ou un jeton dans l'URL du remote : `git pull` doit pouvoir s'exécuter sans saisie de mot de passe.
4. **Test manuel** : `node server/index.mjs`, puis ouvrir `http://IP-DU-NAS:3100` et créer l'administrateur. Arrêt avec Ctrl+C.
5. **Démarrage automatique** : *Panneau de configuration → Planificateur de tâches → Créer → Tâche déclenchée → Script défini par l'utilisateur*.
   - *Général* : nom libre, utilisateur `root` (ou un utilisateur ayant les droits sur le dossier), événement **Démarrage**, tâche activée.
   - *Paramètres de la tâche*, commande à exécuter :
     ```sh
     sh /volume1/web/GrunnaMiam/deploy/start-synology.sh
     ```
   Lancez-la avec « Exécuter » (sans attendre un redémarrage), puis testez un vrai redémarrage du NAS.
6. **Adresse propre en HTTPS (recommandé)** : *Panneau de configuration → Portail de connexion → Avancé → Proxy inversé* : source = votre nom d'hôte en HTTPS (443), destination = `localhost`, port `3100`. Le HTTPS est nécessaire pour installer l'application en PWA et pour que les mots de passe ne circulent pas en clair.

> ⚠️ **N'exposez pas le dossier du projet avec Web Station.** Web Station ne sait servir que des fichiers statiques (l'API n'existerait pas) et rendrait téléchargeables `data/` (recettes, comptes) et `.git/`. Le serveur Node ne sert que `dist/`.

### Ce que fait `deploy/start-synology.sh`

- Charge `deploy/config.sh` s'il existe (réglages locaux, non versionné).
- Détecte `node` (ajoute `/usr/local/bin` et `/usr/bin` au `PATH`, car le Planificateur de tâches n'a pas toujours le bon).
- Définit `GRUNNAMIAM_SUPERVISED=1` pour que le serveur sache qu'il sera relancé.
- Lance le serveur **en boucle** : s'il s'arrête (plantage, mise à jour), il est relancé 3 secondes plus tard ; s'il s'arrête aussitôt après son démarrage (port refusé, erreur de configuration…), le délai double à chaque échec (3, 6, 12… puis 60 secondes maximum).
- Écrit les journaux dans `logs/server.log` (archivé en `server.log.1` au-delà de 5 Mo).
- Quand vous arrêtez la tâche, il arrête proprement le serveur.

## Mise à jour depuis l'application

*Menu → Gestion → Mettre à jour maintenant* (réservé aux administrateurs). Le serveur exécute :

1. `git pull --ff-only`
2. `npm ci --include=dev` — uniquement si `package-lock.json` a changé ou si `node_modules` est absent
3. `npm run build -- --outDir dist-next`, puis remplacement de `dist/` en une fois : le site reste en ligne pendant la compilation
4. redémarrage du serveur

L'écran affiche les étapes et le journal en direct, puis la page se recharge toute seule quand le serveur est revenu. S'il n'y a rien de nouveau (`git pull` ne ramène aucun commit), il n'y a ni compilation ni redémarrage : « Déjà à jour ».

Conditions : `git`, `node` et `npm` disponibles pour l'utilisateur qui lance le serveur, dépôt cloné (pas une simple copie de fichiers), `node_modules` installé au moins une fois, et lancement via `deploy/start-synology.sh` pour le redémarrage automatique. Sans cette boucle de relance (`npm start` à la main), la mise à jour est faite mais le message demande de redémarrer à la main.

Le bouton peut être désactivé avec `DISABLE_UPDATE=1`. Les données (`data/`) ne sont jamais touchées.

## Configuration

### Variables d'environnement du serveur (`server/index.mjs`)

| Variable | Défaut | Rôle |
|---|---|---|
| `PORT` | `3100` | Port d'écoute |
| `HOST` | `0.0.0.0` | Interface d'écoute (`127.0.0.1` pour n'accepter que le proxy inversé local) |
| `DATA_DIR` | `<projet>/data` | Dossier des données (recettes, images, comptes) |
| `DIST_DIR` | `<projet>/dist` | Dossier du site compilé |
| `DISABLE_UPDATE` | *(absent)* | `1` : désactive la mise à jour depuis l'application |
| `SESSION_DAYS` | `7` | Durée maximale d'une session, en jours |
| `SESSION_IDLE_HOURS` | `48` | Une session inactive depuis ce nombre d'heures est fermée |
| `TRUST_PROXY` | *(absent)* | Adresse(s) du proxy inverse de confiance (Nginx Proxy Manager…), séparées par des virgules : l'adresse IP des clients est alors lue dans `X-Forwarded-For`. `1` = toute adresse (à éviter) |
| `LOGIN_FREE_ATTEMPTS` | `4` | Échecs de connexion tolérés avant le premier blocage d'un compte |
| `LOGIN_LOCK_SECONDS` | `30` | Durée du premier blocage, en secondes (elle double à chaque nouvel échec) |
| `LOGIN_LOCK_MAX_MINUTES` | `15` | Durée maximale d'un blocage, en minutes |
| `GRUNNAMIAM_SUPERVISED` | *(absent)* | `1` : le serveur est relancé par une boucle externe ; positionné automatiquement par `start-synology.sh` |

`DATA_DIR` est aussi pris en compte par `npm run dev` / `npm run preview` et par `server/users-cli.mjs`.

### Réglages locaux du Synology : `deploy/config.sh`

Ce fichier est **ignoré par git** (donc jamais écrasé par une mise à jour). Il est lu par `start-synology.sh`. Créez-le à partir du modèle :

```sh
cp deploy/config.example.sh deploy/config.sh
```

```sh
# export PORT=3100
# export DATA_DIR=/volume1/web/grunnamiam-data
# export NODE_BIN=/usr/local/bin/node
# export DISABLE_UPDATE=1
# export SESSION_DAYS=7
# export SESSION_IDLE_HOURS=48
# export TRUST_PROXY=192.168.1.20
```

| Variable | Rôle |
|---|---|
| `PORT` | Port d'écoute (défaut du script : `3100`) |
| `DATA_DIR` | Déplacer les données hors du dossier de l'application |
| `NODE_BIN` | Chemin de `node` si la détection automatique échoue (binaire installé à la main) |
| `DISABLE_UPDATE` | `1` pour désactiver le bouton de mise à jour |
| `SESSION_DAYS`, `SESSION_IDLE_HOURS` | Durée maximale d'une session (7 jours) et délai d'inactivité (48 h) |
| `TRUST_PROXY` | Adresse du proxy inverse (ex. `192.168.1.20`) pour obtenir la vraie adresse IP des clients dans le journal |

Après modification, arrêtez puis relancez la tâche du Planificateur.

## Scripts et commandes

| Commande | Rôle |
|---|---|
| `npm run dev` | Serveur de dev Vite (port 8443) avec l'API intégrée |
| `npm run build` | Compile le site dans `dist/` |
| `npm run preview` | Sert `dist/` avec Vite, API intégrée |
| `npm start` | Serveur de production (`node server/index.mjs`) : `dist/` + API sur le port 3100 |
| `npm run format` | Formatage du code (oxfmt) |
| `node server/users-cli.mjs …` | Gestion des comptes (voir [Comptes et droits](#comptes-et-droits)) |
| `sh deploy/start-synology.sh` | Lancement supervisé (relance automatique) pour le Synology |

## Données et sauvegarde

Tout est dans `data/` (ou `DATA_DIR`) :

| Fichier | Contenu |
|---|---|
| `db.json` | Recettes et listes de préférences |
| `db.json.bak` | Version précédente de `db.json` (copie avant chaque écriture) |
| `images/` | Photos des recettes, nommées par hash (`<sha1>.jpg`…), dédoublonnées ; les photos qui ne sont plus utilisées sont supprimées automatiquement |
| `users.json` | Comptes (mots de passe hachés) |
| `sessions.json` | Sessions ouvertes (empreintes des jetons, appareil, adresse IP, dates) |
| `auth-log.jsonl` | Journal des connexions, des actions sensibles et des consultations (+ `auth-log.jsonl.1`, l'archive) |

- **Sauvegarde** : copiez le dossier `data/` (Hyper Backup, copie planifiée…). L'export ZIP de l'application (*Menu → Gestion → Exporter*) contient les recettes, leurs images et les listes, mais pas les comptes.
- **Écriture atomique** : `db.json` est écrit dans un fichier temporaire puis renommé ; un `db.json` illisible n'est jamais écrasé (le serveur répond en erreur et le journal indique la cause) — restaurez alors `db.json.bak`.
- **Premier démarrage** : si `db.json` n'existe pas, les recettes d'exemple sont enregistrées à la première connexion d'un utilisateur.
- **Import ZIP** : *Menu → Gestion → Importer* — « Remplacer les recettes du même ID » ou « Ajouter comme nouvelles recettes ».

## API

Toutes les routes sont préfixées par `/api`, réponses en JSON.

| Méthode et route | Accès | Rôle |
|---|---|---|
| `GET /health` | public | Test de vie |
| `GET /info` | public | Version, commit, heure de démarrage |
| `GET /data` | public | Recettes et listes |
| `GET /images/<hash>.<ext>` | public | Photo d'une recette |
| `GET /auth/me` | public | Utilisateur courant, et si la création du premier compte est requise |
| `POST /auth/setup` | public, tant qu'aucun compte n'existe | Crée le premier administrateur |
| `POST /auth/login` · `POST /auth/logout` | public | Connexion / déconnexion |
| `POST /auth/password` | connecté | Change son mot de passe (ferme ses autres sessions) |
| `GET /auth/sessions` · `POST /auth/sessions/revoke-others` · `DELETE /auth/sessions/:id` | connecté | Liste ses appareils connectés / déconnecte tous les autres / en déconnecte un |
| `PUT /recipes/:id` | connecté | Crée ou remplace une recette (les images en `data:` sont enregistrées sur disque) |
| `POST /recipes/delete` | connecté | Supprime des recettes (`{ "ids": [...] }`) |
| `PUT /lists` | connecté | Remplace les listes de préférences |
| `GET /users` · `POST /users` | administrateur | Liste / crée des comptes |
| `DELETE /users/:id` · `POST /users/:id/password` · `PUT /users/:id/role` · `POST /users/:id/unlock` · `POST /users/:id/revoke-sessions` | administrateur | Supprime un compte / réinitialise son mot de passe / change son type (`user` ou `admin`) / lève son blocage après échecs de connexion / déconnecte tous ses appareils |
| `GET /auth/log?user=&q=&from=&to=&failures=1&kind=visits&limit=200` | administrateur | Journal d'audit, avec filtres (`kind` : `visits`, `recipes` ou `security`) ; réponse : `{ entries, total }` |
| `GET /update` · `POST /update` | administrateur | État / lancement de la mise à jour |

Limite de taille d'une requête : 40 Mo.

En dehors de `/api` : `GET /recette/<id>` renvoie le site avec les balises d'aperçu (Open Graph) de la recette, pour les liens partagés ; l'application ouvre ensuite elle-même la recette.

## Structure du projet

```
src/
  App.tsx            Application (liste, recherche, détail, formulaire, listes, import/export)
  api.ts             Appels à l'API + état de synchronisation
  auth.tsx           Session côté client, écran de création du premier administrateur
  UserMenu.tsx       Connexion, compte, gestion des utilisateurs
  UpdatePanel.tsx    Mise à jour depuis l'application
  VersionBadge.tsx   Version et heure de démarrage dans le header
  SyncStatus.tsx     Bandeau « Enregistrement… » / erreurs de sauvegarde
  BookletView.tsx    Livret imprimable : pagination A5, couverture, sommaire, imposition cahier
  booklet.css        Styles des pages du livret et de l'impression
  TextImportView.tsx Création d'une recette depuis un texte : saisie puis vérification
  recipeText.ts      Analyse du texte (OCR) : titre, ingrédients, étapes, rapprochement des ingrédients
  geminiPrompt.ts    Prompt de normalisation pour Gemini + fonction de copie dans le presse-papiers
server/
  index.mjs          Serveur de production (site + API + pages de recettes partagées)
  api.mjs            Routes de l'API, stockage des recettes et des images
  auth.mjs           Comptes, mots de passe, sessions, journal de connexions
  update.mjs         git pull + build + redémarrage
  users-cli.mjs      Gestion des comptes en ligne de commande
deploy/
  start-synology.sh  Lancement supervisé pour le Synology
  config.example.sh  Modèle de réglages locaux (à copier en config.sh)
public/              Manifest PWA, icônes, service worker
data/                Données (créé automatiquement, ignoré par git)
```

**Synchronisation côté client** : chaque modification est comparée au dernier état connu du serveur puis envoyée automatiquement (un bandeau signale les erreurs, avec « Réessayer »). Le service worker ne met jamais l'API en cache (seules les images, qui ne changent pas, le sont).

## Dépannage

| Symptôme | Piste |
|---|---|
| « Serveur injoignable » | Le serveur n'est pas démarré, ou le port est incorrect. Voir `logs/server.log`. |
| `EADDRINUSE` au démarrage | Le port est déjà pris : changez `PORT` ou arrêtez l'autre instance (ancien portail Web Station, ancienne tâche…). |
| `EACCES` au démarrage (Windows) | Le port est souvent réservé par le système (Hyper-V, WSL, Docker) : vérifiez avec `netsh interface ipv4 show excludedportrange protocol=tcp`, puis choisissez un autre `PORT` (ex. `3200`). |
| Toutes les adresses IP du journal sont celles du proxy (Nginx Proxy Manager…) | Le serveur ne croit pas `X-Forwarded-For` par défaut : indiquez l'adresse du proxy (celle du journal) dans `TRUST_PROXY` (`deploy/config.sh`), puis redémarrez. Voir [Comptes et droits](#comptes-et-droits). |
| Compte verrouillé (« Trop d'échecs sur ce compte ») | Attendre la fin du délai affiché (15 minutes au maximum) ; un administrateur peut aussi le **déverrouiller** dans *Mon compte → Utilisateurs*. Si tous les administrateurs sont bloqués, redémarrer le serveur remet les compteurs à zéro. |
| Mot de passe refusé (« trop courant », « trop court ») | Voir les règles dans [Comptes et droits](#comptes-et-droits) : 12 caractères minimum, pas de suite prévisible, pas le nom d'utilisateur. |
| Écran « Créer le compte administrateur » alors que vous avez déjà des comptes | `users.json` est introuvable : vérifiez `DATA_DIR` (le serveur et le script de comptes doivent utiliser le même). |
| Mot de passe administrateur perdu | `node server/users-cli.mjs passwd <nom>` en SSH. |
| La mise à jour échoue à l'étape `git pull` | Dépôt privé sans identifiants, ou git signale un « dubious ownership » : `git config --global --add safe.directory /volume1/web/GrunnaMiam`. |
| La mise à jour échoue à l'étape `npm` | Version de Node trop ancienne, ou pas d'accès réseau depuis le NAS. Le journal de l'étape s'affiche dans la fenêtre de mise à jour. |
| Le serveur ne redémarre pas après une mise à jour | Il n'a pas été lancé par `start-synology.sh` : redémarrez-le à la main. |
| « Session expirée » dans un bandeau | La session a été fermée (mot de passe changé, appareil déconnecté, 7 jours ou 48 h d'inactivité écoulés) : reconnectez-vous, les modifications en attente sont alors envoyées. |
| Ancien contenu affiché après un déploiement | Rechargez la page : le service worker se met à jour au chargement suivant. |
| `data/db.json` illisible | Restaurez `data/db.json.bak` (ou une sauvegarde de `data/`). |

## Notes de sécurité

- Il n'y a pas de HTTPS intégré : en dehors d'un réseau de confiance, passez par un proxy inversé HTTPS.
- Tout utilisateur connecté peut modifier toutes les recettes (elles n'ont pas d'auteur).
- Les administrateurs peuvent exécuter `git pull` et une compilation sur le serveur : ne donnez ce rôle qu'à des personnes de confiance, et ne laissez pas le dépôt cloné pointer vers une source que vous ne maîtrisez pas.
