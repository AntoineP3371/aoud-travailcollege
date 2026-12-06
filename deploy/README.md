# Travail collège Gianni : héberger le site sur votre serveur

PocketBase fait tout, avec un seul programme :

- il **sert le site** (le dossier `deploy/pb_public`) ;
- il **garde les données** : comptes (Gianni et parent), cours et cartes, feuilles d'exercices, travaux au Pencil, scores, corrigés ;
- le **tunnel Cloudflare** le rend accessible en HTTPS depuis Internet, sans ouvrir de port sur la box ;
- **GitHub** garde le code : une mise à jour = un `git pull` sur le serveur.

Chaque commande ci-dessous est dans son propre bloc, avec le résultat attendu juste après.
Les commandes sont pour Debian ou Ubuntu (Linux 64 bits). Remplacez `VOTRE_UTILISATEUR` par votre nom de connexion sur le serveur.

---

## 1. Préparer le serveur

Installer les outils nécessaires :

```bash
sudo apt update && sudo apt install -y git curl unzip sqlite3 rsync
```

Résultat attendu : la fin de l'installation, sans ligne `E:` (erreur).

Créer un utilisateur dédié, qui ne peut pas ouvrir de session :

```bash
sudo useradd --system --home /opt/aoud-travailcollege --shell /usr/sbin/nologin pocketbase
```

Résultat attendu : aucune sortie. (Si le message dit que l'utilisateur existe déjà, c'est bon.)

Créer le dossier de travail :

```bash
sudo mkdir -p /opt/aoud-travailcollege && sudo chown pocketbase:pocketbase /opt/aoud-travailcollege
```

Résultat attendu : aucune sortie.

## 2. Récupérer le code depuis GitHub

```bash
sudo -u pocketbase git clone https://github.com/AntoineP3371/aoud-travailcollege.git /opt/aoud-travailcollege/repo
```

Résultat attendu : `Cloning into '/opt/aoud-travailcollege/repo'...` puis `Resolving deltas: 100%`.
Si GitHub répond `Authentication failed`, le dépôt est privé : créez un jeton d'accès (lecture seule) dans GitHub, réglages du compte, puis lancez la commande avec `https://AntoineP3371:LE_JETON@github.com/AntoineP3371/aoud-travailcollege.git`.

## 3. Installer PocketBase

Télécharger le programme (version testée : 0.40.5) :

```bash
sudo -u pocketbase curl -L -o /opt/aoud-travailcollege/pb.zip https://github.com/pocketbase/pocketbase/releases/download/v0.40.5/pocketbase_0.40.5_linux_amd64.zip
```

Résultat attendu : une barre de progression qui finit à 100 %.

Le décompresser :

```bash
sudo -u pocketbase unzip -o /opt/aoud-travailcollege/pb.zip pocketbase -d /opt/aoud-travailcollege
```

Résultat attendu : `inflating: /opt/aoud-travailcollege/pocketbase`.

Vérifier :

```bash
/opt/aoud-travailcollege/pocketbase --version
```

Résultat attendu : `pocketbase version 0.40.5`.

Supprimer l'archive :

```bash
sudo rm /opt/aoud-travailcollege/pb.zip
```

Résultat attendu : aucune sortie.

## 4. Créer le compte administrateur de PocketBase

C'est le compte qui ouvre le tableau de bord (adresse `/_/`). Remplacez l'adresse et le mot de passe (8 caractères minimum) :

```bash
sudo -u pocketbase /opt/aoud-travailcollege/pocketbase superuser upsert votre@adresse.fr UN_MOT_DE_PASSE_LONG --dir=/opt/aoud-travailcollege/pb_data
```

Résultat attendu : `Successfully saved superuser "votre@adresse.fr"!`

## 5. Lancer PocketBase en service

Installer le service :

```bash
sudo cp /opt/aoud-travailcollege/repo/deploy/aoud-travailcollege.service /etc/systemd/system/
```

Résultat attendu : aucune sortie.

Le démarrer, et le faire démarrer avec le serveur :

```bash
sudo systemctl enable --now aoud-travailcollege
```

Résultat attendu : `Created symlink /etc/systemd/system/multi-user.target.wants/aoud-travailcollege.service ...`

Vérifier qu'il tourne :

```bash
sudo systemctl status aoud-travailcollege --no-pager
```

Résultat attendu : une ligne `Active: active (running)`. (Quittez avec `q` si besoin.)

Tester le serveur depuis le serveur lui-même :

```bash
curl http://127.0.0.1:8090/api/health
```

Résultat attendu : `{"message":"API is healthy.","code":200,"data":{}}`

## 6. Créer les comptes, importer les corrigés et les cours

Les **corrigés** ne sont volontairement pas dans GitHub (le dépôt est lisible par tous). Ils sont dans le fichier `corriges-travail-college.zip` que Claude vous a envoyé dans la conversation.
Depuis **votre ordinateur**, copiez ce fichier sur le serveur (adaptez l'adresse du serveur) :

```bash
scp corriges-travail-college.zip VOTRE_UTILISATEUR@ADRESSE_DU_SERVEUR:/tmp/
```

Résultat attendu : une ligne avec le nom du fichier et `100%`.

Sur le serveur, le décompresser dans un dossier réservé :

```bash
sudo mkdir -p /opt/aoud-travailcollege/corriges && sudo unzip -o /tmp/corriges-travail-college.zip -d /opt/aoud-travailcollege/corriges && sudo chown -R pocketbase:pocketbase /opt/aoud-travailcollege/corriges
```

Résultat attendu : une liste de `inflating: .../c-maths-1.jpg` etc. (12 fichiers).

Saisir les secrets dans le terminal. Ils restent en mémoire, jamais dans un fichier. Mot de passe administrateur (celui de l'étape 4) :

```bash
read -rsp "Mot de passe admin PocketBase : " PB_ADMIN_PASSWORD; export PB_ADMIN_PASSWORD; echo
```

Résultat attendu : rien ne s'affiche pendant la saisie, puis un retour à la ligne.

Mot de passe du compte de Gianni (8 caractères minimum, c'est ce que vous saisirez une fois sur son iPad) :

```bash
read -rsp "Mot de passe de Gianni : " GIANNI_PASSWORD; export GIANNI_PASSWORD; echo
```

Résultat attendu : idem.

Code de l'espace parent (celui que vous tapez dans « Espace parent », par exemple 0507) :

```bash
read -rsp "Code parent : " PARENT_CODE; export PARENT_CODE; echo
```

Résultat attendu : idem.

Indiquer l'adresse et l'identifiant de l'administrateur :

```bash
export PB_URL=http://127.0.0.1:8090 PB_ADMIN_EMAIL=votre@adresse.fr
```

Résultat attendu : aucune sortie.

Créer les deux comptes et importer les corrigés :

```bash
python3 /opt/aoud-travailcollege/repo/deploy/bootstrap.py --corriges /opt/aoud-travailcollege/corriges
```

Résultat attendu : `Compte créé : gianni@travail.local`, `Compte créé : parent@travail.local`, douze lignes `Corrigé importé : ...`, puis `Terminé.`

Importer les matières et les cours (cartes, feuilles d'exercices, PDF) :

```bash
python3 /opt/aoud-travailcollege/repo/deploy/seed_courses.py
```

Résultat attendu : `Matière créée : maths` (et 3 autres), cinq lignes `Cours créé : ...` avec `fichiers envoyés`, puis `Terminé.`
Relancer cette commande ne crée pas de doublon et ne touche pas aux cartes que vous auriez modifiées.

Effacer les secrets de la session et le fichier copié :

```bash
unset PB_ADMIN_PASSWORD GIANNI_PASSWORD PARENT_CODE; sudo rm /tmp/corriges-travail-college.zip
```

Résultat attendu : aucune sortie.

## 7. Ouvrir le site sur Internet avec Cloudflare Tunnel

Prérequis : le nom de domaine (par exemple `gmpbordeaux.fr`) est géré dans votre compte Cloudflare. Choisissez l'adresse du site, par exemple `travail.gmpbordeaux.fr`.

1. Dans le tableau de bord Cloudflare, ouvrez **Zero Trust**, puis **Réseaux**, puis **Tunnels**, puis **Créer un tunnel**, type **Cloudflared**. Donnez-lui le nom `aoud-travailcollege`.
2. Cloudflare affiche alors une commande d'installation contenant un long jeton. Copiez uniquement la commande pour **Debian** (64 bits). Elle installe `cloudflared` et lance le tunnel en service.
3. Dans l'étape **Nom d'hôte public**, saisissez le sous-domaine (`travail`), le domaine (`gmpbordeaux.fr`), type **HTTP**, URL `localhost:8090`. Enregistrez.

Vérifier que le service du tunnel tourne :

```bash
sudo systemctl status cloudflared --no-pager
```

Résultat attendu : `Active: active (running)`.

Tester depuis votre ordinateur (adaptez l'adresse) :

```bash
curl https://travail.gmpbordeaux.fr/api/health
```

Résultat attendu : `{"message":"API is healthy.","code":200,"data":{}}`

Le serveur n'écoute que sur `127.0.0.1` : le seul chemin d'entrée est le tunnel. PocketBase lit l'adresse réelle du visiteur dans l'en-tête `CF-Connecting-IP` : la limite de 5 essais de mot de passe par minute s'applique donc à chaque visiteur séparément.

## 8. Premier usage sur l'iPad

1. Ouvrez `https://travail.gmpbordeaux.fr` dans Safari (l'adresse de l'étape 7).
2. Touchez **☁ Se connecter**, saisissez le mot de passe de Gianni (étape 6). La pastille passe à **☁ Synchronisé**.
3. Pour avoir l'icône sur l'écran d'accueil : bouton de partage de Safari, puis **Sur l'écran d'accueil**.
4. Espace parent : touchez **Espace parent**, saisissez le code. Après la saisie, le bouton **✎ Modifier ce cours** apparaît.

### Récupérer les travaux déjà faits sur l'ancienne adresse

Le navigateur garde les travaux **par adresse de site**. Ceux qui ont été faits sur `www.gmpbordeaux.fr/travail-college` ne sont pas visibles sur la nouvelle adresse. Pour les transférer :

1. Sur l'**ancienne** adresse, bouton **Exporter mes travaux** (section Sauvegarde) : un fichier `travaux-gianni-AAAAMMJJ.json` est enregistré dans Fichiers.
2. Sur la **nouvelle** adresse, connectez-vous (étape 8.2), puis bouton **Importer une sauvegarde** et choisissez ce fichier.
3. Les travaux apparaissent et partent aussitôt sur le serveur. Vérifiez que la pastille indique **Synchronisé**.

## 9. Ajouter ou modifier des cours

**Ajouter un cours complet (le plus simple).** Envoyez les photos du cours à Claude dans une conversation, avec la matière et le nom du cours. Claude vous rend un fichier `.zip` qui contient les cartes, la feuille d'exercices, le PDF et le corrigé. Ensuite :

1. Ouvrez le site, touchez **Espace parent** en haut à droite, puis saisissez le code.
2. Touchez **⇪ Importer un cours (zip)** et choisissez le fichier.
3. Attendez le message **Cours importé.** Le cours apparaît tout de suite, et sa matière est créée si besoin.

Le même menu **Espace parent** affiche le **dernier cours ajouté ou mis à jour** (nom, matière, date et heure). Il permet aussi de modifier le cours affiché, de voir son corrigé, de **changer le code parent** (il faut saisir l'ancien code, puis le nouveau deux fois) et de **changer le mot de passe de Gianni** (8 caractères minimum, sans connaître l'ancien : Gianni devra ensuite toucher **☁ Se connecter** sur son iPad et saisir le nouveau).

Ces deux fonctions demandent une mise à jour du serveur (étape 10) : elle ajoute les dates aux cours et le script `pb_hooks` qui change le mot de passe. La date d'un cours n'apparaît qu'après son prochain import ou sa prochaine modification.

Si le cours existe déjà (même clé), le site demande confirmation avant de le remplacer (cartes, feuille, PDF, corrigés). Aucune commande sur le serveur n'est nécessaire.

**Corriger une carte ou un texte.** Espace parent, **✎ Modifier ce cours**, puis modifiez, ajoutez, supprimez ou réordonnez les cartes, et **Enregistrer**. Le bouton **+ Nouveau cours** crée un cours vide.

**Cas particuliers (tableau de bord PocketBase, `/_/`).** Les images de la feuille et le PDF sont dans la collection `courses` (champs `pages`, `pdf`). Les corrigés sont dans la collection `corriges` : un enregistrement par page, avec `sub` = la clé du cours, `page` = 1, 2, 3… et l'image.

## 10. Mettre à jour le site

Quand une nouvelle version est poussée sur GitHub, lancez sur le serveur :

```bash
/opt/aoud-travailcollege/repo/deploy/update.sh
```

Résultat attendu : le résumé du `git pull` (fichiers modifiés), puis `{"message":"API is healthy.","code":200,"data":{}}`.
Les cours, les comptes et les travaux ne sont pas touchés : ils sont dans `/opt/aoud-travailcollege/pb_data`, hors du dépôt.

## 11. Sauvegardes

Le Mac mini a deux disques : utilisez le second. Montez-le (par exemple sur `/mnt/disque2`), puis testez une sauvegarde à la main :

```bash
sudo /opt/aoud-travailcollege/repo/deploy/backup.sh /mnt/disque2/sauvegardes-aoud-travailcollege
```

Résultat attendu : `Sauvegarde faite : /mnt/disque2/sauvegardes-aoud-travailcollege/data-AAAAMMJJ-HHMM.db`.

Programmer une sauvegarde chaque nuit à 3 h :

```bash
echo '0 3 * * * root /opt/aoud-travailcollege/repo/deploy/backup.sh /mnt/disque2/sauvegardes-aoud-travailcollege' | sudo tee /etc/cron.d/travail-college-backup
```

Résultat attendu : la ligne s'affiche en écho.
Les copies de plus de 30 jours sont supprimées automatiquement.
Une sauvegarde sur le même serveur ne protège pas d'un vol ou d'un incendie : copiez de temps en temps le dossier de sauvegarde sur un autre support.

## 12. Dépannage

| Problème | Que faire |
|---|---|
| Le site ne s'ouvre pas | `sudo systemctl status aoud-travailcollege` et `sudo systemctl status cloudflared` : les deux doivent être `active (running)`. |
| « Serveur injoignable » dans la page | Le serveur est éteint ou hors ligne. Les travaux restent sur l'iPad et partiront à la reconnexion. |
| « Trop d'essais » à la connexion | Attendre une minute : la limite est de 5 essais par minute et par visiteur. |
| Voir les messages du serveur | `sudo journalctl -u aoud-travailcollege -n 50 --no-pager` |
| Mot de passe de Gianni oublié | Refaire l'étape 6 (saisie des secrets, puis `bootstrap.py` sans l'option `--corriges`) : le mot de passe est mis à jour. |
| Code parent à changer | Même commande : `PARENT_CODE` avec le nouveau code. |

## 10. Page « Défis de l'équipage » (`/defis/`)

Page séparée de l'appli de révision, servie par le même PocketBase (`deploy/pb_public/defis/index.html`).
Elle lit les cours et les cartes de l'appli principale (aucune donnée en double) et garde la progression de Gianni
(jours de série, Berries, réussites, trésors) dans la collection `quest` (migration `1760000500_quest.js`, appliquée par `update.sh`).
Le bouton « Défis » de l'appli principale y mène. Pour la retirer : supprimer le dossier `pb_public/defis/` et le bouton `#defis-open`.

## 11. Séance du jour, cartes à revoir, coffre de récompenses, pause mouvement, « relis »

Cette mise à jour ajoute une migration (`1760000600_rewards.js`, collections `rewards` et `claims`) : elle s'applique toute seule au redémarrage, donc `sudo bash /opt/aoud-travailcollege/repo/deploy/update.sh` suffit.

- **Ma séance du jour** (page `/defis/`) : 8 questions mélangées, une à la fois, sans chrono, avec un message « Plus que 2 questions ! ». Bonus de 30 Berries la première fois de la journée.
- **Cartes à revoir** : une carte ratée revient 1 jour, puis 3, 7 et 14 jours plus tard (révision espacée). Jusqu'à 3 cartes dues sont glissées dans chaque séance, avec l'étiquette « À revoir ».
- **Pause mouvement** : après chaque paire de défis, un mini-défi physique de 30 secondes (+5 Berries).
- **Coffre de récompenses** : les parents l'alimentent dans *Espace parent → Coffre de récompenses* (icône, nom, prix en Berries). Gianni débloque une récompense depuis la page Défis ; les parents voient la demande et la marquent « Donné ». Dépenser des Berries ne fait pas baisser le rang.
- **Relis** : sur les fiches à l'Apple Pencil, le bouton « Relis ✓ » ouvre une liste de contrôle ; « Enregistrer en PDF » la propose si elle n'est pas complète (on peut enregistrer quand même).

### Page Défis : onglets, traversée du jour, activités avec un parent

- L'accueil n'a plus d'onglets : tous les jeux sont des étiquettes, avec une petite vignette 👪 sur ceux qui se jouent avec un parent, puis le coffre et les réussites.
- **Traversée du jour** : parcours guidé en étapes (échauffement du jour, séance, défi du jour, puis un moment facultatif avec un parent). Terminer les 3 premières étapes donne +25 Berries une fois par jour et la réussite « Capitaine de la traversée ». L'avancement est enregistré par jour (clés `daily` `…v0` à `…v3`) et synchronisé.
- **En famille** : chasse à l'erreur lue à voix haute par le parent, perroquet à deux, duel Trésor ou requin. +15 Berries (« Bonus équipage ») la première fois de la journée.
- Jeux d'échauffement (1 minute) : plafond de 40 Berries par jour.

### Page Défis : jeux d'écriture et de réflexion

Huit jeux, regroupés sous « Écrire et raisonner » sur l'accueil (vignette 👪 = jouable avec un parent). Aucun n'est corrigé par une IA : le site vérifie ce qu'il peut (mots-clés du cours, mot de liaison « parce que / donc », majuscule et point, nombres et unités) et laisse le reste à l'auto-évaluation ou au parent.

- **Explique à ta façon** (👪) : une question du cours, réponse écrite avec ses mots, comparée au cours (mots-clés retrouvés), jugée « claire » par Gianni ou le parent.
- **Le maître de l'équipage** (👪, à deux uniquement) : Gianni invente une question et sa réponse, le parent répond, Gianni juge et explique par écrit.
- **Atelier du problème** : 3 problèmes générés au hasard (nombres différents à chaque partie), en 4 étapes : données utiles, opération, calcul, phrase-réponse. Le niveau de mer change les types de problèmes.
- **Programme de construction** : remettre dans l'ordre les étapes d'une démarche (cercle, perpendiculaire, addition de décimaux, démarche d'investigation, présenter un document…), puis écrire une étape cachée. Banque `PROCS` dans le script.
- **La chaîne de causes** : compléter les maillons manquants puis écrire une phrase avec « donc / parce que ». Banque `CHAINS`.
- **Surligne l'essentiel** : toucher les mots-clés (les mots en gras des explications de cartes) d'un paragraphe, avec un nombre maximum de mots surlignés.
- **Ma fiche de révision** : associer des paragraphes à leurs sous-titres (étiquette « tag » des cartes), donner un titre ; la fiche mise en forme s'affiche à recopier. Nécessite un cours avec au moins 3 cartes ayant un tag court.
- **Le tribunal de l'équipage** (👪) : question d'EMC, choix pour/contre, deux arguments avec « parce que », puis grille Clair / Justifié / Respectueux cochée par Gianni ou le parent. Banque `TRIB`.
- **Déblocage par rang** : les jeux d'écriture apparaissent au fur et à mesure (nombre de Berries gagnés, le rang ne baisse jamais) : Surligne et Atelier du problème dès le départ ; Explique et Programme de construction au rang Matelot (100) ; Chaîne de causes et Tribunal au rang Gabier (300) ; Ma fiche et Le maître de l'équipage au rang Second (600). En attendant, la tuile est affichée verrouillée 🔒 avec le rang à atteindre, et l'écran de fin annonce « 🔓 Nouveau jeu ». Les seuils sont dans `UNLOCK` en haut du script de `defis/index.html`.
- **Jeux visibles (réglage parent)** : Espace parent, bouton « 🎮 Jeux visibles (page Défis) ». Pour chaque jeu, y compris les anciens : **Auto** (selon le rang), **Toujours** (visible tout de suite) ou **Masqué** (caché). Le réglage est enregistré sur le serveur (fiche `config` de la collection `quest`, migration `1760000800_quest_config.js`, appliquée par `update.sh`) et suivi par tous les appareils de Gianni. Si tous les formats ou échauffements sont masqués, la traversée du jour retombe sur la liste complète.
- Points : environ 20 Berries au maximum par partie (+5 si parfait) ; réussite **Plume d'or** après 5 jeux d'écriture.
- Les banques de contenu (`PROCS`, `CHAINS`, `TRIB`, `PBT`) sont des tableaux au début de chaque jeu dans `defis/index.html` : on peut y ajouter des entrées au même format.

### Page Sommaire (page d'ouverture)

- Le site s'ouvre sur le **Sommaire** : une carte par matière (icône, nombre de cours), qui se déplie pour lister ses cours avec le nombre de cartes, la présence d'exercices et de PDF, et le meilleur score. Un cours s'ouvre d'un toucher ; le bouton **Sommaire** de l'en-tête y ramène. Les anciens liens `…/#maths` ouvrent toujours directement le cours.
- Icône d'une matière : champ facultatif `icon` de la collection `subjects` (migration `1760000700_subject_icon.js`, à modifier dans l'interface d'administration de PocketBase). Sans valeur : 📐 maths, 🤝 EMC, 🏺 histoire-géo, 🌍 SVT, 📘 autre matière.

### Difficulté et points de la page Défis

- Sélecteur **Mer** sur l'accueil : Auto (suit le rang : calme jusqu'à Matelot, agitée de Gabier à Second, tempête dès Capitaine), ou Mer calme / agitée / Tempête au choix. Plus la mer est forte : plus de questions, minuteurs plus courts, grilles plus grandes, suites plus longues, moins de vies, plus de phrases à la chasse à l'erreur.
- Points : tout est regroupé dans l'objet `PTS` en haut du script de `defis/index.html` (5 Berries par bonne réponse, +10 parfait, +15 séance et défi du jour, +8 parent, +15 traversée, plafond d'échauffement 20 par jour).
- Rangs : après Amiral de la flotte viennent Commodore (3 500), Seigneur des mers (5 000), Maître des océans (7 500), Gardien des Sept Mers (10 000), Légende vivante (15 000), Roi des pirates (20 000), puis une étoile de plus tous les 5 000 Berries.

## Supprimer un cours / ajouter des pages à un cours

- **Supprimer** : Espace parent → ouvrir le cours → « ✎ Modifier ce cours » → tout en bas « 🗑 Supprimer ce cours… » (confirmation demandée). Le cours, ses corrigés et sa feuille sont supprimés ; réservé au parent.
- **Ajouter des pages sans toucher au reste** : `make_course_zip.py cours.json SORTIE.zip --merge --pages p1.jpg` (`cours.json` = `{"course":{"key":"grandeurs"}}`). L'import du zip ajoute les pages au cours de même clé (cartes, titre, corrigés inchangés). Le même zip peut aussi **ajouter des cartes** : `{"course":{"key":"origines","cards":[...]}}` avec `--merge` (pages facultatives ; une carte dont la question existe déjà est ignorée). Sans `merge`, un zip de cours remplace le cours existant.
