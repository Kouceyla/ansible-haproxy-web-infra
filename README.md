# 🚀 Infrastructure Web Automatisée avec Ansible et HAProxy

## 📌 Contexte

Ce projet a pour objectif de mettre en place une **infrastructure web industrialisée**, entièrement automatisée grâce à **Ansible**.

L’infrastructure déployée comprend :
- **2 serveurs web** hébergeant la même application web
- **1 serveur HAProxy** jouant le rôle de **load balancer**
- **1 machine de contrôle Ansible** (WSL Ubuntu)

Le déploiement est :
- reproductible
- idempotent
- sans configuration manuelle sur les serveurs

---

## 🏗️ Architecture

Client
|
| HTTP (80)
v
HAProxy (lb1)
|
| Round-robin + health checks
v
web1 -------- web2

### Machines utilisées (AWS EC2)

| Rôle | Nom | OS |
|----|----|----|
| Load Balancer | lb1 | Ubuntu 24.04 |
| Web Server | web1 | Ubuntu 24.04 |
| Web Server | web2 | Ubuntu 24.04 |

---

## 🛠️ Choix techniques

- **Automatisation** : Ansible
- **Load balancer** : HAProxy
- **Serveur web** : Nginx
- **Application web** : React (Vite)
- **Cloud** : AWS EC2
- **OS** : Ubuntu Server 24.04

---

## 📁 Structure du projet

DrinkwithZayy-ansible-project/
├── app/ # Application React (build Vite)
├── inventories/
│ └── production/hosts
├── group_vars/all.yml
├── playbooks/
│ ├── site.yml
│ ├── common.yml
│ ├── web.yml
│ └── lb.yml
├── roles/
│ ├── common/
│ ├── webserver/
│ └── haproxy/
├── ansible.cfg
└── README.md


---

## 📦 Inventaire Ansible

`inventories/production/hosts`

```ini
[loadbalancers]
lb1 ansible_host=13.62.227.252

[webservers]
web1 ansible_host=13.60.223.175
web2 ansible_host=13.48.71.22

[all:vars]
ansible_user=ubuntu
ansible_become=true

⚙️ Rôles Ansible
🔹 common

Mise à jour des paquets

Installation des outils de base (curl, git, vim…)

🔹 webserver

Installation de Nginx

Déploiement du build React (dist/)

Configuration Nginx via template

Création d’un fichier server.txt pour tester le load balancing

🔹 haproxy

Installation de HAProxy

Configuration frontend (port 80)

Configuration backend (web1, web2)

Load balancing round-robin

Health checks HTTP

🚀 Déploiement
1️⃣ Build de l’application (sur le contrôleur)
cd app
npm install
npm run build
cd ..

Vérifier que le dossier existe :
ls app/dist

2️⃣ Déploiement complet de l’infrastructure :

ansible-playbook playbooks/site.yml

🧪 Tests de validation
✅ Accès HTTP via le load balancer
curl -I http://13.62.227.252/


Résultat attendu :

HTTP/1.1 200 OK

🔄 Test du load balancing
curl http://13.62.227.252/server.txt
curl http://13.62.227.252/server.txt
curl http://13.62.227.252/server.txt


Résultat observé :

web1
web2
web1

❌ Test de tolérance à la panne

Arrêt de Nginx sur web1 :

ssh ubuntu@13.60.223.175
sudo systemctl stop nginx
exit


Test via HAProxy :

curl http://13.62.227.252/server.txt


Résultat :

web2


Redémarrage de web1 :

ssh ubuntu@13.60.223.175
sudo systemctl start nginx
exit

♻️ Idempotence

Le playbook peut être relancé sans erreur :

ansible-playbook playbooks/site.yml


Les services ne sont redémarrés que si nécessaire (handlers).

🔒 Sécurité (AWS)

SSH (22) ouvert uniquement depuis l’IP de l’administrateur

HTTP (80) ouvert :

public sur lb1

uniquement depuis lb1 vers web1 et web2

Distinction IPv4 (0.0.0.0/0) et IPv6 (::/0 dans les règles AWS)

📌 Conclusion

Ce projet démontre la mise en place d’une infrastructure web :

automatisée

scalable

tolérante aux pannes

conforme aux bonnes pratiques DevOps

