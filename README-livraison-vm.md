# Mettre Mboa Market en production sur ta VM, avec GitHub Actions

**Le guide pas à pas : la VM, la clé du livreur, puis GitHub.**

Ce guide se suit en classe, tous ensemble. Le formateur fait chaque étape sur sa VM (`centrale`), et
chaque élève fait la même chose sur la sienne, avec son propre compte GitHub. Pour chaque commande, tu
trouves ce qu'elle fait, ce que tu dois voir, et quoi faire si ça ne marche pas. Pas besoin de tout
comprendre du premier coup : suis les étapes dans l'ordre et lis les explications en chemin.

**À la fin :**

- ta VM a un compte `livreur`, et une clé qui ne sait faire qu'une chose : mettre une version de la
  boutique en production ;
- tu as livré une version à la main, avec cette clé, exactement comme le fera GitHub ;
- GitHub a tout ce qu'il lui faut : un environnement `production`, un secret et deux variables ;
- à l'étape 14, une version poussée sur GitHub arrive toute seule sur ta VM, après ton accord.

**Sommaire**

- [L'idée, en une image](#lidée-en-une-image)
- [Les mots à connaître](#les-mots-à-connaître)
- [Avant de commencer](#avant-de-commencer)
- Sur la VM :
  [1. Les deux fichiers du dépôt](#étape-1--les-deux-fichiers-du-dépôt--deploiement) ·
  [2. Le compte livreur](#étape-2--le-compte-livreur) ·
  [3. sudo install, c'est quoi ?](#étape-3--sudo-install-cest-quoi-) ·
  [4. La règle sudo](#étape-4--la-règle-sudo) ·
  [5. Le script à sa place](#étape-5--le-script-à-sa-place) ·
  [6. Le dossier de production](#étape-6--le-dossier-de-la-production--srvmboa-market) ·
  [7. La clé du livreur](#étape-7--la-clé-du-livreur) ·
  [8. AllowUsers](#étape-8--ssh-laisse-t-il-entrer-livreur--allowusers) ·
  [9. La preuve à la main](#étape-9--la-preuve-à-la-main) ·
  [10. La signature de la VM](#étape-10--la-signature-de-ta-vm--sa-clé-dhôte)
- Sur GitHub :
  [11. L'environnement](#étape-11--github--lenvironnement-production) ·
  [12. Le secret et les variables](#étape-12--github--le-secret-et-les-deux-variables) ·
  [13. Le bilan](#étape-13--le-bilan) ·
  [14. GitHub livre tout seul](#étape-14--la-suite--github-livre-tout-seul)
- [Si ça coince](#si-ça-coince)

---

## L'idée, en une image

```text
 GitHub : une machine neuve, dans un centre de données
 le job « production », après TON accord
      │
      │   ssh livreur@centrale.formationdevops.xyz v1.5.0
      │   ① GitHub vérifie que c'est bien ta VM ...... grâce à la variable HOTE_CONNU
      │   ② ta VM vérifie que c'est bien GitHub ...... grâce au secret CLE_DEPLOIEMENT
      ▼
 Ta VM
   sshd : « cette clé ne lance QUE mboa-deployer »           verrou 1 : authorized_keys
    └─ sudo : « livreur lance mboa-deployer en root,
                avec une version vX.Y.Z, et rien d'autre »    verrou 2 : la règle sudo
        └─ mboa-deployer v1.5.0 : le code du tag,
           les images de ghcr.io, docker compose up           verrou 3 : le script revérifie
```

- **GitHub entre sur ta VM par SSH, comme toi.** Mais pas avec ton compte ni avec ta clé : avec un
  compte à lui, `livreur`, et une clé qui ne sait faire qu'une chose.
- **Deux vérifications, une dans chaque sens** : ① GitHub vérifie la VM, ② la VM vérifie GitHub.
- **Trois verrous derrière la porte.** Si la clé fuit un jour, le voleur ne peut que remettre en
  production une version qui existe déjà sur GitHub. C'est tout.

## Les mots à connaître

| Mot | Ce que c'est |
|---|---|
| **VM** | ta machine dans le cloud : `centrale` pour le formateur, `<prénom>` pour chaque élève |
| **root** | le compte qui a tous les droits sur la VM |
| **sudo** | « lance cette commande en root ». Il demande ton mot de passe et note qui a fait quoi |
| **sshd** | le serveur SSH de la VM : il accueille les connexions, sur le port 22 |
| **clé SSH** | une paire : la clé **privée** (on la garde, elle prouve qui on est) et la clé **publique** (on la donne, elle reconnaît la privée) |
| **authorized_keys** | sur la VM, dans un compte : les clés publiques qui ont le droit d'entrer dans ce compte |
| **known_hosts** | chez celui qui se connecte : les machines qu'il connaît, et la clé de chacune |
| **clé d'hôte** | la paire de clés de la VM elle-même : sa carte d'identité (étape 10) |
| **empreinte** | un résumé court d'une clé (`SHA256:…`), pour la comparer à l'œil |
| **secret, variable** | des valeurs rangées dans GitHub : le secret est caché, la variable est lisible (étape 12) |

## Avant de commencer

**Où tu tapes**

- **[VM]** : ton terminal, connecté à ta VM en SSH. Presque tout le guide se tape ici.
- **[GitHub]** : ton navigateur, sur la page de ton dépôt `mboa-market`.

**[VM] Tes deux valeurs.** Tape-les en premier, et de nouveau chaque fois que tu ouvres un nouveau
terminal :

```bash
COMPTE=donaldte                     # ton compte GitHub, en minuscules
VM=centrale.formationdevops.xyz     # le nom de ta VM ; élève : <prénom>.formationdevops.xyz
cd ~/mboa-market && git pull
```

Ce sont deux variables du terminal. Les commandes du guide écrivent `$COMPTE` et `$VM`, et le
terminal les remplace par tes valeurs : tu peux donc copier les commandes telles quelles.

**Les petits signes des commandes**

| Signe | Ce qu'il fait | Exemple dans le guide |
|---|---|---|
| `sudo …` | lance la commande en root | `sudo useradd …` |
| `# …` | un commentaire : le terminal l'ignore | `# ton compte GitHub` |
| `$NOM` | la valeur de la variable `NOM` | `$COMPTE` → `donaldte` |
| `$(…)` | remplacé par ce qu'affiche la commande entre parenthèses | `$(cat ~/cle-livreur.pub)` |
| `a \| b` | un tuyau : ce qu'affiche `a` entre dans `b` | `echo … \| sudo install …` |
| `a && b` | `b` seulement si `a` a réussi | `visudo -cf … && sudo install …` |
| `a \|\| b` | `b` seulement si `a` a échoué | `… \|\| echo "❌ …"` |
| `'…'` et `"…"` | guillemets **simples** : rien n'est remplacé ; **doubles** : `$NOM` est remplacé | la bride, étape 7 |
| `~` | ton dossier personnel, `/home/<toi>` | `~/cle-livreur` |
| `>` et `>>` | écrit (`>`) ou ajoute à la fin (`>>`) dans un fichier | `>> .env` |

**nano**, l'éditeur : pour coller, clic droit (ou `Ctrl+Shift+V`) ; pour enregistrer, `Ctrl+O` puis
`Entrée` ; pour quitter, `Ctrl+X`.

**[VM] Ce qu'il te faut déjà :**

```bash
ls compose.prod.yml
sudo docker compose ps --format 'table {{.Service}}\t{{.Status}}'
git fetch --tags && git tag --sort=-v:refname | head -3
sudo --version | head -1
```

Tu dois voir :

```text
compose.prod.yml
SERVICE      STATUS
backend      Up 2 hours (healthy)
…            (six services en tout, tous healthy)
v1.4.3
v1.4.2
v1.4.1
Sudo version 1.9.15p5
```

- `compose.prod.yml` : le compose de la production, celui qui prend les images de `ghcr.io`. S'il
  manque, finis d'abord la livraison (les images et la release).
- six services `healthy` : ta boutique tourne (projet 2).
- tes versions : au moins un tag `vX.Y.Z` dont les images sont sur `ghcr.io`.
- sudo 1.9.10 ou plus : la règle de l'étape 4 en a besoin. Ubuntu 24.04 a la 1.9.15.

**[GitHub] Tes images sont publiques.** Ouvre `https://github.com/<ton-compte>?tab=packages` :
`mboa-api`, `mboa-frontend` et `mboa-sauvegarde` doivent être marqués **Public**. Sinon, clique sur
le paquet → **Package settings** (en bas à droite) → **Danger Zone** → **Change visibility** →
**Public**. Pourquoi : la VM télécharge les images sans mot de passe.

---

## Étape 1 · Les deux fichiers du dépôt : `deploiement/`

**D'où vient `deploiement/mboa-deployer` ?** De toi. Ce n'est pas un programme qu'on installe : c'est
un petit script qu'on écrit nous-mêmes, dans le dépôt, avec sa règle sudo (`deploiement/sudoers`).
Tant que tu ne les as pas créés, ils n'existent pas.

Pourquoi dans le dépôt : comme le reste du code, ils sont relus en pull request, gardés dans
l'historique et vérifiés par la CI. Sur la VM, on en posera une copie (étapes 4 et 5).

**[VM] Regarde s'ils existent :**

```bash
ls deploiement/
```

- `ls: cannot access 'deploiement/': No such file or directory` : c'est normal la première fois.
  Crée-les ci-dessous.
- `mboa-deployer  sudoers` : ils existent déjà. Passe directement à « Vérifie, et envoie sur
  GitHub ».

**[VM] Crée le script :**

```bash
mkdir -p deploiement
nano deploiement/mboa-deployer
```

Colle tout ce qui suit, puis `Ctrl+O`, `Entrée`, `Ctrl+X` :

```bash
#!/usr/bin/env bash
# mboa-deployer : met une version de Mboa Market en production, sur cette VM.
#
#   sudo mboa-deployer v1.5.0
#
# GitHub Actions le lance par ssh, sous le compte livreur. Trois verrous :
#   1. authorized_keys : la clé de livreur ne lance que ce script, rien d'autre ;
#   2. sudoers : livreur ne le lance en root qu'avec une version vX.Y.Z ;
#   3. ce script : il revérifie la version, et ne fait que livrer.
# Posé sur la VM par : sudo install -m 755 deploiement/mboa-deployer /usr/local/sbin/mboa-deployer
set -euo pipefail

PRODUCTION=/srv/mboa-market # le dossier de la production : personne n'y modifie rien à la main
COMPOSE=compose.prod.yml    # le compose de la production : les images de ghcr.io
version=${1:-}

erreur() {
  echo "mboa-deployer : $*" >&2
  exit 1
}

[[ "$version" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || erreur "il faut une version, comme v1.5.0 (reçu : « $version »)"
[ "$(id -u)" -eq 0 ] || erreur "lance-le avec sudo"
[ -f "$PRODUCTION/.env" ] || erreur "il manque $PRODUCTION/.env"
grep -q '^ACTOR=.' "$PRODUCTION/.env" || erreur "il manque ACTOR=<ton compte GitHub> dans $PRODUCTION/.env"
cd "$PRODUCTION"

echo "1. Le code de $version, depuis GitHub"
git fetch --quiet --tags origin
git rev-parse --quiet --verify "refs/tags/$version" > /dev/null || erreur "le tag $version n'existe pas sur GitHub"
git -c advice.detachedHead=false checkout --quiet --force "refs/tags/$version"
[ -f "$COMPOSE" ] || erreur "la version $version n'a pas de $COMPOSE"

echo "2. Le numéro de version, dans .env"
sed -i '/^MBOA_VERSION=/d' .env
echo "MBOA_VERSION=$version" >> .env

echo "3. Les trois images $version, depuis ghcr.io"
docker compose -f "$COMPOSE" pull --quiet backend frontend sauvegarde

echo "4. Les services qui changent redémarrent (les autres ne bougent pas)"
docker compose -f "$COMPOSE" up --detach --no-build --remove-orphans --wait --wait-timeout 180

echo "Fait : $version est en production."
docker compose -f "$COMPOSE" ps --format 'table {{.Service}}\t{{.Image}}\t{{.Status}}'
```

**Ce que fait le script**

| Lignes | Ce qu'elles font |
|---|---|
| `#!/usr/bin/env bash` | « ce fichier se lance avec bash » |
| `set -euo pipefail` | à la moindre erreur, on s'arrête : jamais de livraison à moitié |
| `PRODUCTION=…`, `COMPOSE=…` | où est la production, et son fichier compose |
| `version=${1:-}` | la version demandée : le premier mot après le nom du script (`v1.5.0`) |
| les quatre contrôles (`… \|\| erreur`) | une version de la forme `vX.Y.Z` ; lancé en root ; le `.env` de production présent, avec `ACTOR`. Sinon, un message clair, et on s'arrête |
| 1. `git fetch`, `git checkout` | le code de cette version (son tag), depuis GitHub, dans `/srv/mboa-market` |
| 2. `sed`, `echo … >> .env` | écrit `MBOA_VERSION=v1.5.0` dans le `.env` : `compose.prod.yml` prend les images de ce numéro |
| 3. `docker compose pull` | télécharge les trois images de ce numéro depuis `ghcr.io` |
| 4. `docker compose up --wait` | redémarre les services qui changent et attend qu'ils soient `healthy`. Les données restent : mêmes volumes |
| `docker compose ps` | affiche ce qui tourne, avec le numéro des images |

**[VM] Crée la règle sudo :**

```bash
nano deploiement/sudoers
```

```text
# La règle sudo du livreur. Sur la VM, vérifiée puis posée :
#   sudo visudo -cf deploiement/sudoers && sudo install -m 440 deploiement/sudoers /etc/sudoers.d/mboa-deployer
# livreur lance mboa-deployer en root, sans mot de passe, avec une version vX.Y.Z, et rien d'autre.
livreur ALL=(root) NOPASSWD: /usr/local/sbin/mboa-deployer ^v[0-9]+[.][0-9]+[.][0-9]+$
```

Les lignes qui commencent par `#` sont des commentaires. La règle elle-même, mot par mot :

| Morceau | Sens |
|---|---|
| `livreur` | qui : le compte livreur |
| `ALL=` | sur quelle machine : toutes (donc celle-ci) |
| `(root)` | en tant que qui : root |
| `NOPASSWD:` | sans mot de passe (livreur n'en a pas) |
| `/usr/local/sbin/mboa-deployer` | quelle commande : ce script-là, par son chemin complet |
| `^v[0-9]+[.][0-9]+[.][0-9]+$` | avec quel argument : un `v`, des chiffres, un point, des chiffres, un point, des chiffres, et rien d'autre (`^` veut dire le début, `$` la fin) |

**[VM] Vérifie, et envoie sur GitHub :**

```bash
chmod +x deploiement/mboa-deployer
bash -n deploiement/mboa-deployer && echo "syntaxe OK"
sudo visudo -cf deploiement/sudoers
git add deploiement
git commit -m "deploiement: le script du livreur et sa règle sudo"
git push
```

Tu dois voir `syntaxe OK`, puis `deploiement/sudoers: parsed OK`, puis le commit et le push.

- `chmod +x` : le fichier devient exécutable, c'est-à-dire un programme qu'on peut lancer.
- `bash -n` : bash lit le script sans le lancer, et signale les fautes de syntaxe.
- `visudo -cf` : vérifie (`-c`) la règle sudo de ce fichier (`-f`), sans rien installer.

**Conseillé : la CI vérifie ces deux fichiers à chaque push.** Dans `.github/workflows/ci.yml`, ajoute
cette étape juste après l'étape « no secrets in this repo », au même niveau que les autres `- name:` :

```yaml
            - name: le script et la règle sudo de la VM
              run: |
                shellcheck deploiement/mboa-deployer
                visudo -cf deploiement/sudoers
```

```bash
git commit -am "ci: vérifier le script et la règle sudo du livreur"
git push
```

`shellcheck` est un correcteur de scripts bash. Il est déjà installé sur les machines de GitHub.

## Étape 2 · Le compte `livreur`

**[VM]**

```bash
sudo useradd --create-home --shell /bin/bash livreur
sudo passwd -S livreur
id livreur
```

Tu dois voir (les numéros et la date peuvent changer) :

```text
livreur L 2026-12-02 0 99999 7 -1
uid=1001(livreur) gid=1001(livreur) groups=1001(livreur)
```

`useradd` n'affiche rien quand tout va bien.

| Morceau | Pourquoi |
|---|---|
| `useradd … livreur` | crée le compte |
| `--create-home` | lui crée son dossier, `/home/livreur` : sa clé ira dans `/home/livreur/.ssh/` |
| `--shell /bin/bash` | obligatoire : sshd lance la commande de la clé avec le shell du compte. Avec `/usr/sbin/nologin`, la clé entrerait, mais rien ne tournerait |
| `passwd -S` → `L` | `L` veut dire *locked*, verrouillé : aucun mot de passe ne marche. On n'entre que par la clé |
| `id` | ses groupes : le sien, et aucun autre |

**À ne pas faire** : lui donner un mot de passe, ou l'ajouter au groupe `sudo` ou au groupe `docker`. Le
groupe docker, c'est root : qui lance des conteneurs peut lire et modifier tout ce qui est sur la
machine. Les seuls droits de livreur viendront de la règle sudo (étape 4).

Si tu vois `useradd: user 'livreur' already exists`, le compte existe déjà : continue.

## Étape 3 · `sudo install`, c'est quoi ?

Les étapes suivantes copient des fichiers avec `install`, pas avec `cp`. `install` fait trois choses
en une seule commande : il **copie** le fichier, lui donne ses **droits** (`-m`) et son
**propriétaire** (`-o` pour le compte, `-g` pour le groupe). Avec `-d`, il crée un **dossier** au lieu
de copier un fichier.

| La commande du guide | C'est pareil que |
|---|---|
| `sudo install -m 440 deploiement/sudoers /etc/sudoers.d/mboa-deployer` | `sudo cp deploiement/sudoers /etc/sudoers.d/mboa-deployer`, puis `sudo chmod 440 /etc/sudoers.d/mboa-deployer` |
| `sudo install -m 755 deploiement/mboa-deployer /usr/local/sbin/mboa-deployer` | `sudo cp …`, puis `sudo chmod 755 …` |
| `sudo install -m 600 .env /srv/mboa-market/.env` | `sudo cp …`, puis `sudo chmod 600 …` |
| `sudo install -d -m 700 -o livreur -g livreur /home/livreur/.ssh` | `sudo mkdir -p /home/livreur/.ssh`, puis `sudo chmod 700 …`, puis `sudo chown livreur:livreur …` |
| `echo "…" \| sudo install -m 600 -o livreur -g livreur /dev/stdin …/authorized_keys` | `echo "…" \| sudo tee …/authorized_keys`, puis `sudo chmod 600 …`, puis `sudo chown livreur:livreur …` |

- Avec `sudo`, le propriétaire est root, sauf si `-o` et `-g` disent autre chose.
- `/dev/stdin`, c'est « ce qui arrive par le tuyau `|` ».

**Pourquoi `install` plutôt que `cp` ?** Une commande au lieu de deux ou trois, donc pas d'oubli. Et le
fichier n'existe jamais, même une seconde, avec de mauvais droits : une règle sudo modifiable, ou un
`.env` lisible par tout le monde.

**Les chiffres des droits.** Il y a trois chiffres : le premier pour le propriétaire, le deuxième pour
son groupe, le troisième pour tous les autres. Chaque chiffre est une somme : 4 pour lire (`r`), 2 pour
écrire (`w`), 1 pour lancer (`x`). Par exemple, 7 = 4 + 2 + 1 : tout.

| Droits | En lettres | Pour quoi |
|---|---|---|
| `755` | `rwxr-xr-x` | un programme : le propriétaire le modifie ; tout le monde le lit et le lance |
| `700` | `rwx------` | un dossier privé (`.ssh`) : le propriétaire seul |
| `600` | `rw-------` | un fichier secret (clé privée, `.env`, `authorized_keys`) : le propriétaire seul le lit |
| `644` | `rw-r--r--` | un fichier public (une clé publique) : tout le monde le lit |
| `440` | `r--r-----` | une règle sudo : root la lit, personne ne la modifie |

**[VM] Essaie** (sans danger, dans `/tmp`) :

```bash
install -m 600 /etc/hostname /tmp/essai-install && ls -l /tmp/essai-install && rm /tmp/essai-install
```

Tu dois voir `-rw------- 1 <toi> <toi> … /tmp/essai-install` : le fichier est copié, et déjà en 600.

## Étape 4 · La règle sudo

**[VM]**

```bash
sudo visudo -cf deploiement/sudoers && sudo install -m 440 deploiement/sudoers /etc/sudoers.d/mboa-deployer
sudo -l -U livreur
```

Tu dois voir :

```text
deploiement/sudoers: parsed OK
Matching Defaults entries for livreur on centrale:
    env_reset, mail_badpass,
    secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin,
    use_pty

User livreur may run the following commands on centrale:
    (root) NOPASSWD: /usr/local/sbin/mboa-deployer ^v[0-9]+[.][0-9]+[.][0-9]+$
```

- `/etc/sudoers.d/` : le dossier où sudo trouve les règles en plus de `/etc/sudoers`. On n'écrit
  jamais directement dans `/etc/sudoers`.
- **`visudo -cf … &&`** : d'abord vérifier, ensuite poser. Une règle sudo cassée, et plus personne ne
  peut utiliser sudo sur la machine. Si `visudo` trouve une faute, le `&&` empêche `install` de se
  lancer.
- `440` : sudo refuse une règle que n'importe qui pourrait modifier.
- `sudo -l -U livreur` : ce que livreur a le droit de faire, tel que sudo le comprend.

## Étape 5 · Le script, à sa place

**[VM]**

```bash
sudo install -m 755 deploiement/mboa-deployer /usr/local/sbin/mboa-deployer
ls -l /usr/local/sbin/mboa-deployer
```

Tu dois voir : `-rwxr-xr-x 1 root root … /usr/local/sbin/mboa-deployer`.

- `/usr/local/sbin/` : là où l'administrateur range les programmes qu'il installe lui-même, pour root.
- Le script appartient à root, et livreur ne peut pas le modifier. **C'est essentiel** : sinon,
  livreur écrirait n'importe quoi dedans, et sudo le lancerait en root.
- La règle sudo vise ce chemin exact. Si tu modifies le script dans le dépôt plus tard, refais cette
  commande.

## Étape 6 · Le dossier de la production : `/srv/mboa-market`

Deux dossiers, deux rôles :

- `~/mboa-market` : ton dossier de travail. Tu y codes, tu commits, tu pousses.
- `/srv/mboa-market` : la production. C'est un clone de GitHub, au tag livré, qui appartient à root.
  Personne n'y touche à la main : seul `mboa-deployer` le fait.

**[VM]**

```bash
sudo git clone "https://github.com/$COMPTE/mboa-market.git" /srv/mboa-market
sudo install -m 600 .env /srv/mboa-market/.env
echo "ACTOR=$COMPTE" | sudo tee -a /srv/mboa-market/.env
sudo grep -E '^(DOMAINE|ACTOR)=' /srv/mboa-market/.env
```

Tu dois voir :

```text
Cloning into '/srv/mboa-market'...
ACTOR=donaldte
DOMAINE=boutique.centrale.formationdevops.xyz
ACTOR=donaldte
```

- `git clone … /srv/mboa-market` : la copie de ton dépôt GitHub pour la production. Ton dépôt est
  public : pas besoin de clé pour le lire.
- `install -m 600 .env` : le `.env` de ta boutique d'aujourd'hui, en 600, lisible par root seul (il
  contient les mots de passe). On reprend **le même** : la base de données a été créée avec ce mot de
  passe-là. Avec un autre, l'API ne pourrait plus y entrer.
- `ACTOR` : `compose.prod.yml` prend ses images à `ghcr.io/${ACTOR}/…`. Sur GitHub, c'est le workflow
  qui donne `ACTOR` ; sur la VM, c'est ce `.env`. `tee -a` ajoute la ligne à la fin du fichier (`-a`),
  avec les droits de root. Un simple `>>` ne marcherait pas : c'est toi qui écrirais, pas root.
- `DOMAINE` doit être le vrai nom de ta boutique, pas `localhost`.

Si ça coince :

- `fatal: destination path '/srv/mboa-market' already exists` : il est déjà cloné, continue. Vérifie
  juste que c'est ton dépôt : `sudo git -C /srv/mboa-market remote -v`.
- `DOMAINE=localhost` : corrige avec
  `sudo sed -i "s|^DOMAINE=.*|DOMAINE=boutique.$VM|" /srv/mboa-market/.env`.

## Étape 7 · La clé du livreur

Une clé SSH est une **paire**, comme un cadenas et sa clé :

- la clé **publique** (`.pub`), c'est le cadenas. On le pose chez livreur, sur la VM. Tout le monde
  peut le voir ;
- la clé **privée**, c'est la clé qui ouvre ce cadenas. Elle ira dans GitHub, en secret. Personne
  d'autre ne doit l'avoir.

**[VM] Crée la paire :**

```bash
ssh-keygen -t ed25519 -N "" -C "github-actions@mboa-market" -f ~/cle-livreur
ls -l ~/cle-livreur ~/cle-livreur.pub
```

Tu dois voir :

```text
Generating public/private ed25519 key pair.
Your identification has been saved in /home/<toi>/cle-livreur
Your public key has been saved in /home/<toi>/cle-livreur.pub
…
-rw------- 1 <toi> <toi> 419 … /home/<toi>/cle-livreur
-rw-r--r-- 1 <toi> <toi> 108 … /home/<toi>/cle-livreur.pub
```

| Morceau | Sens |
|---|---|
| `-t ed25519` | le type de clé : moderne, courte et sûre |
| `-N ""` | pas de phrase de passe, parce que GitHub ne pourrait pas la taper. C'est le secret GitHub qui protège la clé |
| `-C "github-actions@mboa-market"` | un commentaire, pour reconnaître la clé plus tard |
| `-f ~/cle-livreur` | le nom des deux fichiers : `cle-livreur` (la privée) et `cle-livreur.pub` (la publique) |

**[VM] Pose le cadenas chez livreur, avec sa bride :**

```bash
sudo install -d -m 700 -o livreur -g livreur /home/livreur/.ssh
bride='restrict,command="sudo -n /usr/local/sbin/mboa-deployer \"$SSH_ORIGINAL_COMMAND\""'
echo "$bride $(cat ~/cle-livreur.pub)" | sudo install -m 600 -o livreur -g livreur /dev/stdin /home/livreur/.ssh/authorized_keys
sudo cat /home/livreur/.ssh/authorized_keys
```

Tu dois voir **une seule ligne** :

```text
restrict,command="sudo -n /usr/local/sbin/mboa-deployer \"$SSH_ORIGINAL_COMMAND\"" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI… github-actions@mboa-market
```

- `/home/livreur/.ssh`, en 700, appartenant à livreur : sshd refuse une clé rangée dans un dossier
  que d'autres peuvent modifier.
- `authorized_keys` : la liste des clés publiques qui ouvrent le compte livreur. Ici, il n'y en a
  qu'une.
- **La bride**, devant la clé, c'est le verrou 1 :
  - `restrict` : pas de terminal, pas de tunnel, pas de transfert. Rien d'autre qu'une commande ;
  - `command="…"` : **quoi qu'on demande**, sshd lance cette commande-là, et rien d'autre ;
  - `$SSH_ORIGINAL_COMMAND` : ce qui a été demandé (par exemple `v1.5.0`). sshd le remplace à chaque
    connexion. Il sert seulement d'argument au script, et la règle sudo n'accepte que `vX.Y.Z` ;
  - `sudo -n` : sudo ne demande jamais de mot de passe. Si la règle ne le permet pas, il refuse tout
    de suite.
- Les guillemets **simples** autour de la bride : `$SSH_ORIGINAL_COMMAND` doit arriver tel quel dans
  le fichier. Avec des guillemets doubles, le terminal le remplacerait tout de suite… par rien.
- `$(cat ~/cle-livreur.pub)` : le contenu de la clé publique, mis juste après la bride.

## Étape 8 · SSH laisse-t-il entrer livreur ? (AllowUsers)

Le serveur SSH (sshd) peut avoir une liste d'accès : `AllowUsers` (les seuls comptes qui peuvent
entrer) ou `AllowGroups` (les seuls groupes). Si cette liste existe et que livreur n'y est pas, GitHub
sera refusé (`Permission denied`), même avec la bonne clé.

**[VM] Regarde :**

```bash
sudo sshd -T | grep -Ei '^(pubkeyauthentication|authorizedkeysfile|allowusers|allowgroups|denyusers|denygroups) '
```

`sshd -T` affiche toute la configuration de sshd, telle qu'il la comprend (tous ses fichiers réunis).
`grep` ne garde que les lignes qui nous intéressent.

Tu dois voir, dans le cas normal sur Ubuntu :

```text
pubkeyauthentication yes
authorizedkeysfile .ssh/authorized_keys .ssh/authorized_keys2
```

- `pubkeyauthentication yes` : les clés sont acceptées ;
- `authorizedkeysfile .ssh/authorized_keys …` : sshd lit bien `/home/livreur/.ssh/authorized_keys` ;
- **aucune ligne `allowusers` ni `allowgroups`** : tous les comptes peuvent entrer, avec une clé
  valable. **Rien à faire : passe à l'étape 9.**

**Si tu vois des lignes `allowusers`** (par exemple `allowusers donald`), mais pas
`allowusers livreur`, ajoute livreur à la liste.

1. Trouve le fichier qui contient la liste :

   ```bash
   sudo grep -rniE '^\s*AllowUsers' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
   ```

   Tu vois, par exemple, `/etc/ssh/sshd_config.d/50-acces.conf:3:AllowUsers donald` : le fichier, le
   numéro de la ligne, puis la ligne.

2. **Garde ce terminal ouvert pendant toute la suite** : c'est ta bouée. Si sshd se met à tout
   refuser, cette session reste ouverte. Ouvre le fichier trouvé, et ajoute ` livreur` **à la fin de
   la ligne**, sans rien enlever :

   ```bash
   sudo nano /etc/ssh/sshd_config.d/50-acces.conf      # le fichier trouvé au point 1
   ```

   La ligne devient `AllowUsers donald livreur`.

3. Vérifie, puis applique :

   ```bash
   sudo sshd -t && sudo systemctl reload ssh
   sudo sshd -T | grep -i '^allowusers'
   ```

   - `sshd -t` (avec un petit `t`) teste la configuration sans rien changer. Il n'affiche **rien** si
     tout va bien ; sinon, il dit quelle ligne est fausse, et le `&&` empêche de recharger.
   - `systemctl reload ssh` : sshd relit sa configuration. Les sessions ouvertes ne sont pas coupées.
   - Tu dois voir `allowusers livreur` parmi les lignes.

4. Depuis ton ordinateur, ouvre une **nouvelle** connexion à ta VM : elle doit marcher. Seulement
   ensuite, tu peux fermer l'ancienne.

**Si tu vois `allowgroups`** : fais pareil sur la ligne `AllowGroups`, en ajoutant `livreur` à la fin
(c'est aussi le nom du groupe de livreur). Pour ça, n'ajoute jamais livreur au groupe `sudo`.

**[VM] Et le pare-feu :**

```bash
sudo ufw status
```

`Status: inactive`, ou une ligne `22/tcp ALLOW Anywhere` (ou `OpenSSH ALLOW Anywhere`) : c'est bon.
Les machines de GitHub n'ont pas d'adresse fixe, alors le port 22 doit être ouvert à tout Internet. Ce
qui protège, c'est la clé et sa bride, pas l'adresse. Si ton hébergeur a son propre pare-feu, il faut
aussi que le port 22 y soit ouvert.

## Étape 9 · La preuve, à la main

On fait exactement ce que fera GitHub : se connecter comme livreur, avec sa clé. On se connecte à
`localhost`, c'est-à-dire à la VM elle-même.

**[VM] D'abord, sans rien livrer :**

```bash
ssh -i ~/cle-livreur -o IdentitiesOnly=yes livreur@localhost id
```

La première fois, ssh pose une question :

```text
The authenticity of host 'localhost (127.0.0.1)' can't be established.
ED25519 key fingerprint is SHA256:Xb3…
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

C'est known_hosts (étape 10) : ssh ne connaît pas encore cette machine. Dans un autre terminal, tape
`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. Si tu y vois le même `SHA256:…`, réponds `yes`.

Tu dois voir :

```text
sudo: a password is required
```

**C'est la bonne réponse.** La clé est entrée (sinon, tu verrais `Permission denied (publickey)`),
sshd a lancé la bride, et la règle sudo a refusé `id`, parce que ce n'est pas une version. Si tu vois
`uid=…(livreur)`, la bride manque : refais l'étape 7.

- `-i ~/cle-livreur` : la clé à utiliser.
- `-o IdentitiesOnly=yes` : celle-là seulement, pas tes autres clés.
- `livreur@localhost id` : le compte, la machine, puis la commande demandée (`id`).

**[VM] Ce que la clé refuse.** Essaie, c'est le verrou en action :

```bash
ssh -i ~/cle-livreur -o IdentitiesOnly=yes livreur@localhost 'v1.0.0; id'
ssh -i ~/cle-livreur -o IdentitiesOnly=yes livreur@localhost
```

La première demande une version, suivie d'une autre commande ; la seconde demande un terminal. Tu
dois voir :

```text
sudo: a password is required
PTY allocation request failed on channel 0
sudo: a password is required
Connection to localhost closed.
```

**[VM] Maintenant, la vraie livraison**, avec ta dernière version :

```bash
DERNIERE=$(git tag --sort=-v:refname | head -1) && echo "$DERNIERE"
ssh -i ~/cle-livreur -o IdentitiesOnly=yes livreur@localhost "$DERNIERE"
```

Tu dois voir (ici, la version `v1.4.3`) :

```text
v1.4.3
1. Le code de v1.4.3, depuis GitHub
2. Le numéro de version, dans .env
3. Les trois images v1.4.3, depuis ghcr.io
 Image ghcr.io/donaldte/mboa-frontend:v1.4.3 Pulled
 Image ghcr.io/donaldte/mboa-api:v1.4.3 Pulled
 Image ghcr.io/donaldte/mboa-sauvegarde:v1.4.3 Pulled
4. Les services qui changent redémarrent (les autres ne bougent pas)
 Container mboa-market-redis-1 Running
 Container mboa-market-db-1 Recreate
 Container mboa-market-frontend-1 Recreate
 Container mboa-market-traefik-1 Recreate
 …   (puis, service par service : Recreated, Started, Healthy)
 Container mboa-market-backend-1 Healthy
 Container mboa-market-sauvegarde-1 Healthy
Fait : v1.4.3 est en production.
SERVICE      IMAGE                                     STATUS
backend      ghcr.io/donaldte/mboa-api:v1.4.3          Up 6 seconds (healthy)
db           postgres:18-alpine                        Up 12 seconds (healthy)
frontend     ghcr.io/donaldte/mboa-frontend:v1.4.3     Up 11 seconds (healthy)
redis        redis:8.10-alpine                         Up 2 hours (healthy)
sauvegarde   ghcr.io/donaldte/mboa-sauvegarde:v1.4.3   Up 6 seconds (healthy)
traefik      traefik:v3.7                              Up 12 seconds (healthy)
```

- `git tag --sort=-v:refname | head -1` : tes tags, du plus récent au plus ancien. On garde le
  premier.
- `Recreate` : seuls les services qui changent redémarrent. La base garde ses données, qui sont dans
  un volume.
- `Healthy` : `docker compose` a attendu que chaque service soit en bonne santé avant de dire
  « Fait ».

**[VM] Une dizaine de secondes plus tard**, la boutique répond, par son adresse publique :

```bash
curl -s "https://boutique.$VM/api/sante"
```

Tu dois voir :

```text
{"etat":"ok","base":"ok","cache":"ok"}
```

Si tu vois une page `404 Not Found` de nginx, Traefik n'a pas encore la route de l'API : elle arrive
quelques secondes après le redémarrage. Attends un peu, et relance le `curl`.

Ouvre ta boutique dans le navigateur : tes produits sont toujours là. Elle tourne maintenant depuis
`/srv/mboa-market`, avec les images de `ghcr.io`.
- **À partir de maintenant, ne lance plus `docker compose up` dans `~/mboa-market`** : ça remplacerait
  la production par tes images locales. La production, c'est `mboa-deployer`, et bientôt GitHub.

## Étape 10 · La signature de ta VM : sa clé d'hôte

Au point ① du dessin, GitHub doit vérifier qu'il parle bien à **ta** VM, et pas à une machine qui se
fait passer pour elle. Pour ça, SSH utilise la **clé d'hôte** de la VM : sa carte d'identité.

**known_hosts, c'est quoi ?** La première fois que tu te connectes à une machine, ssh affiche son
empreinte et demande `yes/no` (tu l'as vu à l'étape 9). Quand tu réponds `yes`, il écrit une ligne
dans ton fichier `~/.ssh/known_hosts` : « ce nom-là, c'est cette clé-là ». Les fois suivantes, il
compare. Si la clé a changé, il refuse de se connecter.

La machine de GitHub est **neuve à chaque run**, et personne n'est là pour répondre `yes`. Alors on lui
donne la ligne à l'avance : c'est la variable **`HOTE_CONNU`**. Tu ne crées aucun fichier known_hosts
toi-même : le job l'écrit, sur la machine de GitHub (étape 14).

**[VM] Regarde les clés d'hôte de ta VM :**

```bash
ls -l /etc/ssh/ssh_host_*
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Tu dois voir :

```text
-rw------- 1 root root  492 … /etc/ssh/ssh_host_ecdsa_key
-rw-r--r-- 1 root root  169 … /etc/ssh/ssh_host_ecdsa_key.pub
-rw------- 1 root root  399 … /etc/ssh/ssh_host_ed25519_key
-rw-r--r-- 1 root root   89 … /etc/ssh/ssh_host_ed25519_key.pub
-rw------- 1 root root 2590 … /etc/ssh/ssh_host_rsa_key
-rw-r--r-- 1 root root  561 … /etc/ssh/ssh_host_rsa_key.pub
256 SHA256:Xb3… root@centrale (ED25519)
```

**[VM] Les deux valeurs pour GitHub.** Rien de secret ici : tu peux les afficher.

```bash
echo "$VM"
echo "$VM $(cut -d' ' -f1-2 /etc/ssh/ssh_host_ed25519_key.pub)"
```

Tu dois voir :

```text
centrale.formationdevops.xyz
centrale.formationdevops.xyz ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI…
```

- La première ligne ira dans la variable **`SERVEUR`**.
- La deuxième ira dans la variable **`HOTE_CONNU`**. C'est une seule ligne, d'environ 110 caractères,
  en trois morceaux : le nom de la VM, le type de clé, la clé publique de la VM. C'est exactement une
  ligne de known_hosts.
- `cut -d' ' -f1-2` : le fichier `.pub` contient `ssh-ed25519 AAAA… root@centrale`. `cut` le coupe
  aux espaces (`-d' '`) et garde les morceaux 1 et 2 (`-f1-2`) : le type et la clé, sans le
  commentaire.

**Tes questions sur cette clé**

- **Existe-t-elle sur toutes les machines ?** Oui, sur toute machine qui a un serveur SSH, donc sur
  toutes vos VM, puisque vous vous y connectez en SSH. Ubuntu la crée tout seul, quand le serveur SSH
  est installé (et, sur une VM du cloud, à son premier démarrage). Il y en a trois sortes (`ed25519`,
  `ecdsa` et `rsa`) ; on prend `ed25519`, la plus moderne.
- **Est-ce la même partout ?** Non : chaque VM a la sienne. Chaque élève a donc **son** `HOTE_CONNU`,
  comme il a son `SERVEUR`.
- **Change-t-elle ?** Non, tant que la VM n'est pas réinstallée (ou que quelqu'un ne la recrée pas
  exprès). Si elle change un jour, ton ordinateur affiche
  `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`, et GitHub `Host key verification failed`.
  Comprends d'abord pourquoi elle a changé, puis refais la ligne et remplace `HOTE_CONNU`.
- **Et si elle manque ?** C'est très rare. `sudo ssh-keygen -A` crée celles qui manquent (sans toucher
  aux autres), puis `sudo systemctl reload ssh`.
- **Pourquoi parle-t-on de signature ?** À chaque connexion, la VM **signe** la conversation avec sa
  clé d'hôte **privée** (`/etc/ssh/ssh_host_ed25519_key`, en 600, à root : elle ne quitte jamais la
  VM). Celui qui se connecte vérifie cette signature avec la clé **publique** qu'il connaît (son
  known_hosts). Une autre machine ne peut pas imiter la signature : il lui faudrait la clé privée de
  ta VM. C'est pour ça que la clé publique peut être montrée à tout le monde.
- **Pourquoi ne pas la demander par le réseau, avec `ssh-keyscan` ?** Parce que la réponse viendrait
  du réseau : si une machine se faisait passer pour ta VM à ce moment-là, tu enregistrerais **sa**
  clé. Sur la VM, tu lis la vraie, dans son fichier.

---

## Étape 11 · [GitHub] L'environnement `production`

Un **environnement**, c'est un coffre dans GitHub, avec ses règles : qui doit approuver, quels tags
peuvent y livrer. Il a aussi ses propres secrets et variables. Seul un job qui dit
`environment: production` peut l'ouvrir, et seulement après ton accord.

Sur la page de ton dépôt `mboa-market` :

1. **Settings** → **Environments** (dans le menu de gauche) → **New environment** → nom :
   `production` → **Configure environment**.
2. **Required reviewers** : coche, puis ajoute ton compte (`donaldte` pour le formateur ; chaque élève
   ajoute le sien). Laisse **Prevent self-review** décoché : tu es seul à approuver.
3. **Deployment branches and tags** : choisis **Selected branches and tags** → **Add deployment branch
   or tag rule** → **Ref type : Tag** → `v*` → **Add rule**.
4. Clique sur **Save protection rules**.

- **Required reviewers** : le job attend ton accord avant de livrer, et avant de recevoir le secret.
- **La règle `v*`** : seuls les tags de version peuvent livrer en production. Une branche ne le peut
  pas, même `main`.
- Ton dépôt doit être **public** : sur un compte gratuit, les approbations n'existent que sur les
  dépôts publics.

## Étape 12 · [GitHub] Le secret et les deux variables

**Secret ou variable : la règle.** Pose-toi la question : « Si quelqu'un lit cette valeur, peut-il
faire quelque chose qu'il ne pouvait pas faire avant ? »

- **Oui, c'est un secret.** Par exemple, la clé privée du livreur : avec elle, on entre sur ta VM.
- **Non, c'est une variable.** Le nom de ta VM est déjà public : n'importe qui peut lui envoyer un
  `ping`. Sa clé d'hôte publique est envoyée à quiconque se connecte au port 22. Les connaître ne donne
  aucun pouvoir.

| Nom | Type | Sa valeur | Pourquoi ce type |
|---|---|---|---|
| `CLE_DEPLOIEMENT` | **secret** | la clé **privée** `~/cle-livreur`, tout le fichier | elle ouvre ta VM |
| `SERVEUR` | variable | `centrale.formationdevops.xyz` | le nom de ta VM, déjà public |
| `HOTE_CONNU` | variable | `centrale.formationdevops.xyz ssh-ed25519 AAAA…` | la clé **publique** de ta VM, publique par nature |

**Ce que GitHub fait de chacun**

| | Un secret | Une variable |
|---|---|---|
| Une fois enregistré, peux-tu le relire ? | **jamais**, même toi : tu peux seulement le remplacer | oui, en clair |
| Dans le journal d'un run | remplacé par `***` | affichée |
| Dans le workflow, on écrit | `${{ secrets.CLE_DEPLOIEMENT }}` | `${{ vars.SERVEUR }}` |

**Pourquoi ne pas tout mettre en secret, « par sécurité » ?** Ça marcherait, mais tu ne pourrais plus
relire tes valeurs pour trouver une erreur. Et GitHub remplacerait le nom de ta VM par `***` partout
dans les journaux, même dans l'adresse de ta boutique. Un secret, on le garde pour ce qui donne un
pouvoir.

**Pourquoi dans l'environnement, et pas dans Settings → Secrets and variables → Actions ?** Rangés là,
ils seraient donnés à tous les jobs du dépôt, sur toutes les branches. Dans l'environnement
`production`, ils ne sortent que pour le job de production, pour un tag `v*`, et après ton accord.

**[GitHub] Crée-les**, sur la page de l'environnement (Settings → Environments → `production`) :

1. **Environment secrets** → **Add environment secret** :
   - **Name** : `CLE_DEPLOIEMENT` ;
   - **Value** : coupe d'abord le projecteur (élève : ne montre pas ton écran). Sur la VM, tape
     `cat ~/cle-livreur` et copie **tout**, de `-----BEGIN OPENSSH PRIVATE KEY-----` à
     `-----END OPENSSH PRIVATE KEY-----` compris (7 lignes). Colle ;
   - **Add secret**. Tu peux rallumer le projecteur.
2. **Environment variables** → **Add environment variable** :
   - **Name** : `SERVEUR` ; **Value** : la première ligne de l'étape 10 ; **Add variable**.
3. Encore **Add environment variable** :
   - **Name** : `HOTE_CONNU` ; **Value** : la deuxième ligne de l'étape 10, en entier ; **Add
     variable**.

Tu dois voir, sur la page de l'environnement : un secret (sans sa valeur) et deux variables (avec leur
valeur).

- **Les noms** : exactement comme ça, en majuscules. Le workflow les cherche par leur nom.
- **La clé privée ne va nulle part ailleurs** : ni dans un message, ni dans un fichier du dépôt, ni sur
  une capture d'écran. Et ne mets pas le `.pub` dans le secret : ce serait le cadenas, pas la clé.
- **Tu t'es trompé ?** Un secret ne se relit pas, mais il se remplace : clique sur le crayon à côté de
  son nom, et recolle.

## Étape 13 · Le bilan

**[VM]** Colle ce bloc. Chaque ligne doit commencer par ✅ ; une ligne ❌ te dit à quelle étape
revenir.

```bash
id livreur > /dev/null 2>&1 && echo "✅ le compte livreur existe" || echo "❌ pas de compte livreur (étape 2)"
sudo passwd -S livreur | grep -q ' L ' && echo "✅ livreur n'a pas de mot de passe" || echo "❌ livreur a un mot de passe (étape 2)"
id -nG livreur | grep -qwE 'sudo|admin|docker' && echo "❌ livreur est dans sudo ou docker (étape 2)" || echo "✅ livreur n'est ni dans sudo ni dans docker"
sudo -l -U livreur | grep -q 'mboa-deployer \^v' && echo "✅ la règle sudo est posée" || echo "❌ pas de règle sudo (étape 4)"
[ "$(stat -c '%U %a' /usr/local/sbin/mboa-deployer 2> /dev/null)" = "root 755" ] && echo "✅ le script est à sa place" || echo "❌ le script n'est pas à sa place (étape 5)"
[ "$(stat -c '%U %a' /srv/mboa-market/.env 2> /dev/null)" = "root 600" ] && echo "✅ le .env de production est en 600" || echo "❌ pas de .env de production en 600 (étape 6)"
sudo grep -q '^ACTOR=.' /srv/mboa-market/.env && echo "✅ ACTOR est dans le .env de production" || echo "❌ il manque ACTOR (étape 6)"
sudo grep -q '^restrict,command=' /home/livreur/.ssh/authorized_keys && echo "✅ la clé du livreur est bridée" || echo "❌ pas de clé bridée (étape 7)"
ssh -i ~/cle-livreur -o IdentitiesOnly=yes -o BatchMode=yes livreur@localhost id 2>&1 | grep -q 'password is required' && echo "✅ sshd laisse entrer la clé, et la bride refuse « id »" || echo "❌ la clé du livreur (étapes 7 à 9)"
sudo docker compose -f /srv/mboa-market/compose.prod.yml ps --format '{{.Service}} {{.Image}}' | grep -q '^backend .*mboa-api:v' && echo "✅ la production tourne avec les images de ghcr.io" || echo "❌ la production ne tourne pas depuis /srv (étape 9)"
```

Tu dois voir :

```text
✅ le compte livreur existe
✅ livreur n'a pas de mot de passe
✅ livreur n'est ni dans sudo ni dans docker
✅ la règle sudo est posée
✅ le script est à sa place
✅ le .env de production est en 600
✅ ACTOR est dans le .env de production
✅ la clé du livreur est bridée
✅ sshd laisse entrer la clé, et la bride refuse « id »
✅ la production tourne avec les images de ghcr.io
```

Côté GitHub, vérifie à l'œil sur la page de l'environnement `production` : **Required reviewers** avec
ton compte, la règle de tag `v*`, le secret `CLE_DEPLOIEMENT`, et les variables `SERVEUR` et
`HOTE_CONNU`.

## Étape 14 · La suite : GitHub livre tout seul

Il reste à écrire le job qui utilise tout ça. **[VM]** Dans `.github/workflows/cd.yml`, ajoute ce job
**à la fin du fichier**, au même niveau que `images:` et `release:` (deux espaces avant `production:`) :

```yaml
  production:
    name: production
    needs: release
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    environment:
      name: production                 # ton approbation d'abord ; ses secrets ne sortent qu'ici
      url: https://boutique.${{ vars.SERVEUR }}
    permissions:
      contents: read                   # lire le dépôt (pour notre action), et rien d'autre
    steps:
      - name: cloner le code (pour notre action)
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: la clé du livreur et l'empreinte de la VM
        env:
          CLE: ${{ secrets.CLE_DEPLOIEMENT }}
          HOTE_CONNU: ${{ vars.HOTE_CONNU }}
          SERVEUR: ${{ vars.SERVEUR }}
        run: |
          if [ -z "$CLE" ] || [ -z "$HOTE_CONNU" ] || [ -z "$SERVEUR" ]; then
            echo "::error::Dans l'environnement production, il manque le secret CLE_DEPLOIEMENT, ou les variables SERVEUR et HOTE_CONNU."
            exit 1
          fi
          install -d -m 700 ~/.ssh
          printf '%s\n' "$CLE" | tr -d '\r' > ~/.ssh/livreur
          chmod 600 ~/.ssh/livreur
          printf '%s\n' "$HOTE_CONNU" > ~/.ssh/known_hosts

      - name: livrer la version sur la VM
        env:
          SERVEUR: ${{ vars.SERVEUR }}
          VERSION: ${{ github.ref_name }}
        run: ssh -i ~/.ssh/livreur -o IdentitiesOnly=yes -o BatchMode=yes "livreur@$SERVEUR" "$VERSION"

      - name: la boutique répond, sur Internet
        uses: ./.github/actions/attendre-response
        with:
          addresse: https://boutique.${{ vars.SERVEUR }}/api/sante
          contient: '"etat":"ok"'
```

**D'où vient chaque valeur du job**

| Dans le job | Vient de | Ce qu'elle devient |
|---|---|---|
| `secrets.CLE_DEPLOIEMENT` | ton secret (étape 12) | le fichier `~/.ssh/livreur` sur la machine de GitHub, en 600 |
| `vars.HOTE_CONNU` | ta variable (étape 12) | le fichier `~/.ssh/known_hosts` sur la machine de GitHub : le point ① |
| `vars.SERVEUR` | ta variable (étape 12) | l'adresse : `ssh livreur@SERVEUR`, et `https://boutique.SERVEUR` |
| `github.ref_name` | automatique : le tag poussé | la version demandée à la VM, par exemple `v1.5.0` |
| `github.token` | automatique : un jeton créé pour ce run, qui expire à la fin | sert à `ghcr.io` et à la release (jobs images et release) |

- `needs: release` : la production attend que les images et la release soient faites.
- `environment: production` : c'est ce qui ouvre le coffre de l'étape 11, après ton accord.
- `permissions: contents: read` : ce job peut seulement lire le dépôt (pour notre action). Il n'a rien
  d'autre que la clé du livreur.
- `BatchMode=yes` : ssh ne pose jamais de question. Si quelque chose ne va pas, il échoue tout de
  suite, au lieu d'attendre une réponse que personne ne donnera.
- La dernière étape, c'est notre action : elle vérifie depuis Internet que la boutique répond.

**[VM] Envoie, puis crée une version :**

```bash
git add .github/workflows/cd.yml
git commit -m "cd: la livraison va jusqu'à la production"
git push
git tag -a v1.5.0 -m "Mboa Market v1.5.0 : livrée jusqu'à la VM"
git push origin v1.5.0
```

**[GitHub]** Va dans **Actions**, puis ouvre le run `livraison continue` de `v1.5.0` : `build images`,
puis `create release`, puis `production` en jaune, avec **Waiting for review**. Clique sur **Review
deployments**, coche `production`, puis **Approve and deploy**. Le journal de « livrer la version sur la
VM » montre les quatre temps de `mboa-deployer`, sur ta VM. Ensuite, « la boutique répond » se termine
par `reponse recue: {"etat":"ok","base":"ok","cache":"ok"}`.

**[VM] Quand tout est vert**, la clé privée n'a plus rien à faire sur la VM :

```bash
shred -u ~/cle-livreur
```

`shred` écrase le fichier avant de l'effacer (`-u`). La clé n'existe plus que dans GitHub. La clé
publique, elle, reste : c'est le cadenas.

**Revenir à une version d'avant ?** Sur la VM : `sudo mboa-deployer v1.4.3` (toi, tu as sudo). Ou, à
partir de `v1.5.0`, relance le job `production` d'un run plus ancien : **Actions** → le run → **Re-run
jobs**. Seules les versions dont `compose.prod.yml` désigne les bonnes images peuvent être livrées
(chez le formateur, `v1.4.1` et les suivantes).

---

## Si ça coince

| Ce que tu vois | La cause, et le remède |
|---|---|
| `ls: cannot access 'deploiement/'` | normal la première fois : étape 1 |
| `git push` refusé sur `main` (*Changes must be made through a pull request*) | `main` est protégée : `git switch -c deploiement && git push -u origin deploiement`, ouvre une pull request sur GitHub, fusionne-la, puis `git switch main && git pull` |
| `visudo` : *syntax error* | une faute dans `deploiement/sudoers`. Rien n'a été posé (c'est le rôle du `&&`) : corrige le fichier |
| `useradd: user 'livreur' already exists` | le compte existe déjà : continue |
| `fatal: destination path '/srv/mboa-market' already exists` | déjà cloné : continue |
| `Permission denied (publickey)`, à l'étape 9 | les droits de `/home/livreur/.ssh` (`sudo ls -la /home/livreur/.ssh` doit montrer `livreur`, 700 et 600), une autre clé que `~/cle-livreur`, ou une liste `AllowUsers` sans livreur (étape 8) |
| `id` répond `uid=…(livreur)` | la bride manque devant la clé : refais l'étape 7 |
| `sudo: a password is required` avec une **version** | la règle n'est pas posée (`sudo -l -U livreur`, étape 4), ou le script n'est pas à `/usr/local/sbin/mboa-deployer` (étape 5) |
| `mboa-deployer : il manque ACTOR…` | étape 6 : `echo "ACTOR=$COMPTE" \| sudo tee -a /srv/mboa-market/.env` |
| `mboa-deployer : le tag … n'existe pas sur GitHub` | le tag n'a pas été poussé (`git push origin v1.5.0`), ou `/srv` clone un autre dépôt (`sudo git -C /srv/mboa-market remote -v`) |
| `unauthorized` ou `denied` au point 3 | tes paquets sur `ghcr.io` sont privés : rends-les publics (« Avant de commencer ») |
| `manifest unknown` ou `not found` au point 3 | il n'y a pas d'images pour cette version : le job images de son run a échoué. Prends une version dont les images existent |
| `repository name must be lowercase` | `ACTOR` contient des majuscules : écris ton compte en minuscules dans `/srv/mboa-market/.env` |
| `port is already allocated` | un autre programme tient le port 80 ou 443 : `sudo ss -ltnp '( sport = :80 or sport = :443 )'` |
| `curl` : une page `404 Not Found` de nginx | Traefik n'a pas encore la route de l'API, juste après une livraison : attends quelques secondes, et recommence |
| GitHub : *Host key verification failed* | `HOTE_CONNU` : il faut `nom ssh-ed25519 AAAA…`, avec le même nom que `SERVEUR`, et la ligne entière |
| GitHub : *Load key "…/livreur": invalid format* | le secret a été collé sans sa première ou sa dernière ligne : remplace-le, en entier |
| GitHub : *Permission denied (publickey)* | le secret n'est pas la clé privée de `~/cle-livreur` (par exemple, c'est le `.pub`) |
| GitHub : *Connection timed out* | le port 22 est fermé depuis Internet (pare-feu, étape 8), ou la VM est éteinte |
| GitHub : *Tag "v1.5.0" is not allowed to deploy to production* | la règle de tag `v*` manque (étape 11) |
| GitHub : le job ne s'arrête pas pour ton accord | **Required reviewers** n'est pas coché, ou pas enregistré (**Save protection rules**) |
| GitHub : *::error::Dans l'environnement production, il manque…* | un nom mal écrit (`CLE_DEPLOIEMENT`, `SERVEUR`, `HOTE_CONNU`, en majuscules), ou rangé ailleurs que dans l'environnement `production` |
