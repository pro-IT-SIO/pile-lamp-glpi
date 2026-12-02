# 🎫 Pile LAMP + GLPI sur Debian

> Mise en place d'un serveur **Linux · Apache · MariaDB · PHP** puis de **GLPI 11** (gestion de parc et de tickets), avec l'agent d'inventaire.

![BTS SIO](https://img.shields.io/badge/BTS%20SIO-SISR-15131f) ![GLPI](https://img.shields.io/badge/GLPI-11.0.2-ffc933) ![LAMP](https://img.shields.io/badge/Pile-LAMP-d9261f)

📄 **Fiche complète (PDF)** : [`docs/r1-glpi.pdf`](docs/r1-glpi.pdf)

## 🎯 Objectif
Installer un outil de support et de gestion de parc (GLPI) sur un serveur Debian : préparer la pile LAMP, déployer GLPI, créer des profils utilisateurs, tester un ticket de bout en bout et remonter un poste dans l'inventaire.

## 🛠️ Environnement
| | |
|---|---|
| Serveur | Debian, nom `anis.marzouk.lan` |
| Pile | Apache 2 · MariaDB · PHP |
| Application | GLPI 11.0.2 + plugin GLPI Inventory 1.6.5 |
| Agent | GLPI Agent 1.7 (Linux) |
| Contexte | TP BTS SIO SISR, H3 Hitema, février 2026 |
| Compétences | 1.1 · 1.3 Gérer le patrimoine · 2.1 Traiter des demandes · 5.1 · 5.2 Mettre à disposition un service |

## 🧭 Étapes
| # | Étape | Détail |
|---|---|---|
| 1 | Apache 2 | Installation, test sur `http://localhost` (page par défaut Debian) |
| 2 | Nom du serveur | `/etc/hostname` et `/etc/hosts` → `anis.marzouk.lan` |
| 3 | MariaDB | Installation, `mysql_secure_installation`, base + utilisateur dédiés à GLPI |
| 4 | PHP | Installation des modules, redémarrage Apache et MariaDB |
| 5 | GLPI | Téléchargement, extraction dans `/var/www/glpi`, plugin inventaire |
| 6 | Site Apache | VirtualHost `glpi.conf`, `a2ensite`, `a2enmod rewrite`, droits `www-data` |
| 7 | Prérequis PHP | `php-intl php-bcmath php-bz2 php-zip php-mysql` |
| 8 | Assistant web | Connexion à la base, installation, compte super-admin |
| 9 | Utilisateurs | 4 profils : super-admin, technicien, utilisateur, observateur |
| 10 | Test ticket | Création → solution du technicien → validation par l'utilisateur |
| 11 | Test parc | GLPI Agent configuré vers le serveur, le poste remonte dans l'inventaire |

## ⌨️ Commandes clés
```bash
# GLPI + plugin inventaire
wget https://github.com/glpi-project/glpi/releases/download/11.0.2/glpi-11.0.2.tgz
tar -xzvf glpi-11.0.2.tgz && mv glpi /var/www/
tar -xjf glpi-glpiinventory-1.6.5.tar.bz2 && mv glpiinventory /var/www/glpi/plugins/

# Site Apache
a2dissite 000-default.conf && a2ensite glpi.conf && a2enmod rewrite
chown -R www-data:www-data /var/www/glpi && chmod -R 775 /var/www/glpi
apt install php-intl php-bcmath php-bz2 php-zip php-mysql -y
systemctl restart apache2

# Agent d'inventaire
./glpi-agent-1.7-linux-installer.pl
vim /etc/glpi-agent/conf.d/00-install.cfg   # server = http://anis.marzouk.lan/front/inventory.php
systemctl restart glpi-agent
```

## ✅ Résultat
- GLPI accessible sur `http://anis.marzouk.lan`, tous les prérequis au vert.
- Cycle de vie d'un ticket validé avec les 4 profils.
- Le poste apparaît dans le parc informatique grâce à l'agent.

## 💡 À retenir
- Une base et un utilisateur MariaDB **dédiés** à GLPI, jamais root.
- Les fichiers web appartiennent à `www-data` pour qu'Apache puisse les lire.
- Les profils GLPI séparent les droits : qui demande, qui résout, qui observe.

## 👥 Équipe
| Membre | GitHub |
|---|---|
| Anis Marzouk | [@Anismk077](https://github.com/Anismk077) |

---
Projet de l'organisation [pro-IT-SIO](https://github.com/pro-IT-SIO) · BTS SIO 2026-2027
