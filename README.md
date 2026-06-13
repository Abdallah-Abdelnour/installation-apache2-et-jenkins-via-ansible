# 🚀 Automatisation d’infrastructure AWS avec Ansible

Ce projet montre une automatisation complète d’infrastructure cloud avec **Ansible** et **AWS EC2 Dynamic Inventory**.

Il permet de déployer et configurer automatiquement des services (Apache et Jenkins) sur des instances EC2 identifiées dynamiquement via des tags AWS.

---

# 📌 Structure du projet

├── ansible.cfg
├── aws_ec2.yml # inventory dynamic
├── group_vars/
├── host_vars/
├── roles/
│ ├── apache
│ └── jenkins
├── site.yml
└── .gitignore

# ☁️ Inventory dynamique AWS

Le projet utilise le plugin **Ansible AWS EC2 Inventory**.

### Fonctionnalités :
- Détection automatique des instances EC2
- Groupement des machines via les tags AWS
- Pas d’inventaire statique nécessaire

### Exemple de tags utilisés :
- `at-devops-host1-abdelnour-abdallah`
- `at-devops-host2-abdelnour-abdallah`

# 🌐 Rôle 1 : Serveur Apache
### Fonctionnalités :
Installation d’Apache2
Déploiement d’une page HTML via Jinja2
Contenu dynamique par machine

### Personnalisation par hôte :
Chaque serveur affiche un message différent grâce à host_vars :

resultat pour Host 1:
![alt text](<apache host1 .png>)

resultat pour Host 2:
![alt text](<apache host2.png>)

# ⚙️ Rôle 2 : Serveur Jenkins CI/CD
### Fonctionnalités :
Installation de Java 21
Installation de Jenkins
Configuration du dépôt officiel Jenkins
Démarrage automatique du service Jenkins

### Important :
Jenkins nécessite Java 21 ou supérieur.

### Fichier de déverrouillage Jenkins : ==> affiche directement dans les logs
/var/lib/jenkins/secrets/initialAdminPassword


# Sécurité: 
1.Clé SSH privée non versionnée (exclue via .gitignore)
2.Utilisation d’Ansible Vault pour les secrets

### Utilisation d’Ansible Vault :
Création :
ansible-vault create group_vars/all/vault.yml


# Déploiement : 

### Déployer toute l’infrastructure :
ansible-playbook -i aws_ec2.yml site.yml

### Déployer uniquement Apache :
ansible-playbook -i aws_ec2.yml site.yml --tags apache

### Exclure Apache :
ansible-playbook -i aws_ec2.yml site.yml --skip-tags apache

lancement playbook avec ansible vault
![alt text](<lancement playbook jenkins avec ansible vault.png>)

resultat de lancement playbook ansible et affichage de cle jenkins pour copier
![alt text](<lancement playbook jenkins avec ansible vault resulta .png>)

interface jenkins sur @ip_Host1:8080
![alt text](<lancement playbook jenkins avec ansible vault resulta 2.png>)

resultat final d'installation jenkins via ansible
![alt text](<jenkins host1.png>)