# 🏭 Déploiement Automatisé d'une Usine Logicielle (SAE 5.02)

![Status](https://img.shields.io/badge/Status-Success-success)
![Ansible](https://img.shields.io/badge/Ansible-Infrastructure_as_Code-red)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![Gitea](https://img.shields.io/badge/Gitea-VCS-green)
![Drone CI](https://img.shields.io/badge/Drone-CI%2FCD-grey)

**Auteur :** M'DAHOMA Arsene
**Date :** Janvier 2026
**Contexte :** Projet universitaire de fin de module CI/CD & Virtualisation.

---

## 📖 Contexte et Objectifs

Ce projet vise à concevoir une infrastructure de développement complète (**Usine Logicielle**) capable de supporter un cycle de vie applicatif moderne. [cite_start]L'objectif est de passer d'une machine nue à un environnement opérationnel sans intervention humaine manuelle, en respectant les principes **DevOps** et **Infrastructure as Code (IaC)**[cite: 33, 34].

### Le défi technique
Le déploiement doit répondre à des contraintes strictes :
* **Idempotence :** Capacité à relancer le déploiement sans casser l'existant.
* **Isolation :** Tous les services tournent dans des conteneurs Docker.
* **Sécurité :** Gestion des secrets (OAuth2) et communication SSH par clés.

---

## 🗺️ Topologie de l'Infrastructure

[cite_start]L'architecture repose sur un modèle **Maitre-Esclave** (Control Node / Managed Node) communiquant via le protocole SSH (Port 22)[cite: 50, 51].

### 1. Le Poste de Contrôle (Control Node)
* **OS :** Ubuntu (via WSL/VirtualBox).
* **Rôle :** Orchestrateur. Il héberge le code Ansible et les clés privées SSH.
* **Outils :** Ansible Core, Client OpenSSH, Git.

### 2. Le Serveur Cible (Managed Node)
* **OS :** Debian 12 (Bookworm) vierge.
* **IP (Projet) :** `172.20.10.3` (Réseau local/privé).
* **Rôle :** Exécutant. Il héberge le moteur Docker et les conteneurs.
* **Configuration initiale :**
    * Installation du serveur SSH.
    * [cite_start]Ajout de l'utilisateur `arsene` aux `sudoers` pour permettre l'élévation de privilèges requise par Ansible[cite: 42].

### 3. La Couche Applicative (Docker)
Sur le serveur cible, deux services principaux sont déployés et reliés par un réseau bridge interne :
* **Gitea :** Gestionnaire de source (VCS) léger.
* **Drone CI :** Serveur d'intégration continue composé d'un *Server* (Orchestrateur) et d'un *Runner* (Exécuteur Docker).

![Schéma Architecture](screen_architecture.png)

---

## 📂 Arborescence du Projet

Le projet est structuré pour séparer la configuration (Inventaire), l'installation (Playbooks) et le déploiement applicatif (Templates).

```bash
.
├── inventory.ini           # 📍 CARTOGRAPHIE : Définit l'IP cible et l'utilisateur SSH (arsene).
├── install_docker.yml      # 🛠️ PLAYBOOK 1 : Préparation système (Dépendances, Dépôts, Docker Engine).
├── deploy_usine.yml        # 🚀 PLAYBOOK 2 : Déploiement des services (Copie fichiers, Lancement conteneurs).
├── docker-compose.yml.j2   # 📄 TEMPLATE : Fichier de configuration Docker dynamique (Jinja2).
│                           #    -> Injecte les variables (IP, Secrets) au moment du déploiement.
├── .drone.yml              # 🤖 PIPELINE : Définition des étapes de test (Audit, Build, Deploy).
└── README.md               # 📘 DOCUMENTATION : Ce fichier.
