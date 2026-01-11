# DrinkwithZayy — Infra DevOps automatisée (Ansible + HAProxy + 2 Web)

Ce dépôt contient :
- une application **React/Vite** (le projet `DrinkwithZayy-main` que tu as fourni)
- une infrastructure **automatisée via Ansible** :
  - `web1` et `web2` : Nginx servant la même app (build Vite)
  - `lb1` : HAProxy en load balancing (round-robin) + health checks

## 1) Architecture

Flux :
Client → `lb1:80` → (`web1:80`, `web2:80`)

Health check HAProxy :
- HTTP GET `/server.txt` (renvoie 200 si le backend est OK)

## 2) Prérequis

### Machines
- `ansible-controller` : Ansible + Node.js/npm (pour builder Vite)
- `lb1`, `web1`, `web2` : Ubuntu/Debian, accès SSH, `sudo`

### Accès SSH
Depuis le controller :
```bash
ssh ubuntu@192.168.56.11
ssh ubuntu@192.168.56.12
ssh ubuntu@192.168.56.10
```

## 3) Configuration inventaire

Fichier : `inventories/production/hosts`

Modifie :
- IP (`ansible_host=...`)
- utilisateur SSH (`ansible_user=...`)

## 4) Build de l’application (sur le controller)

Dans le dossier `app/` :
```bash
cd app
npm ci
npm run build
```

Le build doit générer : `app/dist/`.

## 5) Déploiement automatique (un seul playbook)

Depuis la racine du projet :
```bash
ansible-playbook -i inventories/production/hosts playbooks/site.yml
```

## 6) Tests

### 6.1 Accès via HAProxy
```bash
curl http://192.168.56.10/
```

### 6.2 Vérifier le load balancing
Le fichier `/server.txt` est différent sur `web1` et `web2`.
```bash
curl http://192.168.56.10/server.txt
curl http://192.168.56.10/server.txt
curl http://192.168.56.10/server.txt
```
Tu dois voir alterner `web1` et `web2`.

### 6.3 Tolérance à la panne
Arrête Nginx sur un backend :
```bash
ssh ubuntu@192.168.56.11
sudo systemctl stop nginx
```

Puis :
```bash
curl http://192.168.56.10/server.txt
```
Ça doit continuer à répondre (via l’autre serveur).  
Relance :
```bash
sudo systemctl start nginx
```

## 7) Idempotence et bonnes pratiques
- Templates Jinja2 : Nginx + HAProxy
- Handlers : reload Nginx / restart HAProxy uniquement si config modifiée
- Relancer `site.yml` ne doit pas casser l’infra

## 8) Notes
Si tu veux afficher directement le hostname dans l’UI React (pas seulement via `/server.txt`), on peut ajouter :
- un endpoint JSON,
- ou une injection Nginx (sub_filter),
- ou un petit reverse proxy Node.
