# 🏭 Déploiement Automatisé d'une Usine Logicielle (SAE 5.02)

![Status](https://img.shields.io/badge/Status-Success-success?style=for-the-badge&logo=checkbox)
![Ansible](https://img.shields.io/badge/Ansible-Infrastructure_as_Code-red?style=for-the-badge&logo=ansible)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue?style=for-the-badge&logo=docker)
![Gitea](https://img.shields.io/badge/Gitea-VCS-green?style=for-the-badge&logo=gitea)
![Drone CI](https://img.shields.io/badge/Drone-CI%2FCD-grey?style=for-the-badge&logo=drone)

[cite_start]**Auteur :** M'DAHOMA Arsene [cite: 3]
[cite_start]**Date :** Janvier 2026 [cite: 4]
[cite_start]**Contexte :** Projet de fin de module "Virtualisation & CI/CD"[cite: 2].

---

## 📑 Table des Matières
1. [Contexte et Objectifs](#-contexte-et-objectifs)
2. [Architecture et Topologie](#-architecture-et-topologie)
3. [Structure du Code (IaC)](#-structure-du-code-iac)
4. [Prérequis Techniques](#-prérequis-techniques)
5. [Guide de Déploiement (Workflow)](#-guide-de-déploiement-workflow)
6. [Difficultés Rencontrées & Solutions](#-difficultés-rencontrées--solutions)
7. [Détails du Pipeline CI/CD](#-détails-du-pipeline-cicd)
8. [Perspectives d'Évolution](#-perspectives-dévolution)

---

## 📖 Contexte et Objectifs

[cite_start]Dans le cadre de la SAE 5.02, l'objectif était de concevoir et déployer une **Usine Logicielle** complète capable de gérer le cycle de vie d'une application (DevOps)[cite: 1, 33].

Le défi principal résidait dans l'approche **Infrastructure as Code (IaC)** : aucune installation manuelle n'était permise sur le serveur cible. Tout devait être scripté, versionné et automatisé pour garantir :
* **L'Idempotence :** Capacité à rejouer le déploiement indéfiniment sans erreur.
* [cite_start]**L'Isolation :** Utilisation exclusive de conteneurs Docker[cite: 44].
* [cite_start]**La Reproductibilité :** Déploiement identique sur n'importe quelle machine Debian vierge[cite: 43].

---

## 🗺️ Architecture et Topologie

L'infrastructure repose sur un modèle classique **Maître/Esclave** (Control Node / Managed Node) communiquant via le protocole SSH sécurisé.

![Schéma Architecture Complète](screen_architecture.png)

### [cite_start]1. Le Poste de Contrôle (Control Node) [cite: 36]
* **Système :** Ubuntu (Sous-système Windows WSL ou VM).
* **Rôle :** Orchestrateur. C'est le "cerveau" qui détient le code Ansible et les clés SSH privées.
* **Outils installés :** Ansible Core, Client OpenSSH, Git.

### [cite_start]2. Le Serveur Cible (Managed Node) [cite: 37]
* **Système :** Debian 12 (Bookworm) - *Installation vierge*.
* **Adresse IP :** `172.20.10.3` (Réseau Privé).
* **Rôle :** Exécutant. Il héberge le moteur de conteneurs.
* **Services Hébergés :**
    * **Gitea :** Gestionnaire de source Git (Port 3000).
    * **Drone Server :** Orchestrateur de pipeline (Port 80).
    * **Drone Runner :** Agent d'exécution des tests (Docker-in-Docker).

[cite_start]Les services Gitea et Drone communiquent via un réseau Docker interne (`bridge`) et s'authentifient mutuellement via **OAuth2**[cite: 56].

---

## 📂 Structure du Code (IaC)

Le projet est organisé pour séparer la configuration (Inventaire), l'installation système (Playbooks) et la logique applicative (Templates).

![Arborescence VS Code](screen_vscode_structure.png)



### [cite_start]Détail des fichiers clés[cite: 21, 26, 28, 29]:

| Fichier | Type | Description Détaillée |
| :--- | :--- | :--- |
| `inventory.ini` | **Inventaire** | Cartographie des machines cibles. Définit l'IP `172.20.10.3` et l'utilisateur SSH `arsene`. |
| `install_docker.yml` | **Playbook** | **Phase 1 (Système) :** Met à jour l'OS, installe les dépendances (curl, gnupg), ajoute les clés GPG officielles et installe Docker Engine. |
| `deploy_usine.yml` | **Playbook** | **Phase 2 (Applicatif) :** Crée l'arborescence, transfère les fichiers et lance les conteneurs. |
| `docker-compose.yml.j2` | **Template** | Modèle Jinja2 de la stack Docker. Permet l'injection dynamique des variables (IP, Secrets) au moment de l'exécution. |
| `.drone.yml` | **Pipeline** | Définition des étapes de CI/CD (Audit, Test, Build) qui seront exécutées par le Runner. |

---

## 🔧 Prérequis Techniques

Avant de lancer l'automatisation, une préparation minimale est requise :

1.  **Sur le Serveur Cible (Debian) :**
    * Installation du serveur SSH : `apt install openssh-server`.
    * Ajout de l'utilisateur au groupe sudo : `usermod -aG sudo arsene`.
2.  **Sur le Poste de Contrôle :**
    * Génération des clés SSH : `ssh-keygen -t rsa`.
    * Propagation de la clé publique : `ssh-copy-id arsene@172.20.10.3`.

---

## 🚀 Guide de Déploiement (Workflow)

Le déploiement s'exécute en deux commandes principales depuis le dossier du projet.

### Étape 1 : Provisioning du Système
Cette étape transforme la Debian vierge en hôte Docker.
```bash
ansible-playbook -i inventory.ini install_docker.yml -K
