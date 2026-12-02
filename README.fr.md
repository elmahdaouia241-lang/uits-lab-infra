> 🇬🇧 [English version](README.md)

# UITS lab.lan : infrastructure sécurisée avec supervision, helpdesk et sauvegarde

> ## ⚠️ Projet académique, pas une infrastructure réelle
> Ce dépôt ne décrit **pas une infrastructure de production**. C'est un **laboratoire virtualisé** (GNS3 + VMware Workstation) que j'ai
> conçu et réalisé comme **projet de stage de fin d'études** (DUT Génie Informatique). Il simule un environnement d'entreprise à des
> fins d'apprentissage et de démonstration : pas d'utilisateurs réels, pas de données réelles, pas de trafic de production.
> Mots de passe, jetons et adressage sont des valeurs de laboratoire.

Le laboratoire couvre les services réseau, la sécurité multicouche, la supervision centralisée, la gestion automatisée des
incidents et la sauvegarde.

> **Statut des fichiers :** configurations reconstituées et documentées à partir du projet réalisé en laboratoire.
> Les fichiers sont des modèles prêts à appliquer ; chaque secret (mot de passe, jeton) est à fournir par variable d'environnement.

## Vidéo de démonstration

🎥 [Voir la démonstration du laboratoire (Google Drive)](https://drive.google.com/file/d/1IeoOh9jaC6JsjV2l3ORIG9CzGoryAJJq/view?usp=sharing)

## Architecture

```mermaid
flowchart TB
    NAT1([NAT1 - Internet]) --- R1[Router-1<br/>Cisco IOSv<br/>NAT / PAT]
    R1 ---|10.0.0.0/30| FG{{FortiGate 7.0<br/>FGT-UITS}}
    FG ---|port3 - VLAN 10<br/>192.168.10.254| SW1[Switch-1]
    FG ---|port2+port5 - VLAN 20<br/>192.168.20.254| SW2[Switch-2]
    CLOUD([Cloud1 - VMnet8<br/>192.168.20.1]) --- FG
    SW1 --- ADMIN[admin<br/>192.168.10.11]
    SW1 --- USER[user<br/>192.168.10.12]
    SW1 --- WEB[webterm-1]
    SW2 --- CORE[srvcore .133<br/>DNS DHCP Proxy Mail NTP<br/>Suricata IDS]
    SW2 --- ZBX[srvzabbix .132<br/>Zabbix 7.0 + Grafana]
    SW2 --- GLPI[srvglpi .141<br/>GLPI Helpdesk]
    SW2 --- BCK[srvbackup .134<br/>Veeam + rsync]
```

| Zone | Réseau | Passerelle | Machines |
|---|---|---|---|
| VLAN 10 Administration | 192.168.10.0/24 | FortiGate port3 (.254) | admin, user, webterm-1 |
| VLAN 20 Serveurs et sauvegarde | 192.168.20.0/24 | FortiGate lan20 (.254) | srvcore .133, srvzabbix .132, srvglpi .141, srvbackup .134 |
| Transit | 10.0.0.0/30 | Router-1 .1 / FortiGate .2 | |

## Services et outils

| Serveur | Rôle | Technologies |
|---|---|---|
| **srvcore** | Services réseau et détection d'intrusion | BIND9, ISC-DHCP, Squid, Postfix/Dovecot/Roundcube, Chrony, UFW, **Suricata IDS** |
| **srvzabbix** | Supervision | Zabbix 7.0 (MySQL, Apache), Grafana (plugin Zabbix), Prometheus + Node Exporter |
| **srvglpi** | Helpdesk | GLPI, API REST, tickets créés automatiquement depuis Zabbix |
| **srvbackup** | Sauvegarde | Veeam Agent for Linux, rsync + cron |
| **Périmètre** | Sécurité réseau | FortiGate 7.0 (politiques, NAT, relais DHCP), Cisco IOSv / IOSvL2 |

## Sécurité en couches

1. **Périmètre** : FortiGate, politiques au moindre privilège, VLAN admin isolé (les serveurs ne peuvent pas initier vers le VLAN admin).
2. **Hôte** : UFW restrictif sur chaque serveur.
3. **Détection** : Suricata IDS sur srvcore (≈ 50 000 règles Emerging Threats Open + règles locales), alertes sur un dashboard Flask et supervisées par Zabbix.
4. **Secrets** : aucun mot de passe ni jeton dans ce dépôt (variables d'environnement, fichiers `.env` ignorés par git).
5. **Traçabilité** : journalisation des politiques FortiGate et UFW, synchronisation NTP (Chrony).

## Contenu du dépôt

```
gns3/            configs Router-1, Switch-1/2, FortiGate, VPCS
srvcore/         réseau, DNS, DHCP, Squid, Postfix, Chrony, UFW, suricata/ (IDS + dashboard)
srvzabbix/       installation Zabbix, agent, glpi_alert.sh (intégration GLPI)
srvglpi/         installation GLPI
srvbackup/       backup-vms.sh (rsync) + cron, notes Veeam
docs/            ordre de déploiement, tests de validation, modèle de menaces et durcissement (securite.md)
scripts/         validate-lab.sh : tests de bout en bout (ICMP, DNS, ports UFW, web, blocage 9999)
docs/ci-workflow.yml  modèle de CI (à copier dans .github/workflows/ci.yml) : shellcheck, yamllint, validation des règles Suricata, détection de secrets (Gitleaks)
```

La CI (à activer : voir docs/ci-workflow.yml) s'exécute à chaque push ; `make lint` et `make validate` reproduisent les contrôles en local.

## Démarrage rapide

Voir [`docs/deploiement.md`](docs/deploiement.md) pour l'ordre complet. En résumé :

1. GNS3 : charger les configurations de `gns3/configs/` dans Router-1, Switch-1, Switch-2 et FortiGate, les fichiers `.vpc` dans les VPCS.
2. Chaque serveur : `netplan` statique, puis `ufw`, puis service (`install-*.sh`).
3. `srvcore/suricata/install-suricata.sh` puis `test-ids.sh`.

## Compétences mises en œuvre

Administration Linux (Ubuntu Server 24.04), réseaux (VLAN, NAT, routage, DHCP relay), pare-feu FortiGate et UFW,
détection d'intrusion Suricata, supervision Zabbix/Grafana, ITSM GLPI, automatisation Bash/Python, sauvegarde.

## Preuves de fonctionnement (captures du laboratoire)

| | |
|---|---|
| ![Topologie GNS3](docs/img/gns3-topology.png) | ![Suricata : alertes](docs/img/suricata-dashboard-alerts.png) |
| Topologie GNS3 complète | Dashboard Suricata (alertes Emerging Threats) |
| ![Zabbix](docs/img/zabbix-hosts.png) | ![Grafana](docs/img/grafana-dashboard.png) |
| Zabbix : 4 hôtes supervisés | Grafana : CPU, RAM, disque, réseau |
| ![GLPI](docs/img/glpi-dashboard.png) | ![Veeam](docs/img/veeam-backup-job.png) |
| GLPI : helpdesk | Veeam Agent for Linux : job « Backup-Infrastructure » |

> Les captures viennent du laboratoire d'origine (réseau VMware NAT 192.168.231.0/24). Les fichiers de ce dépôt suivent le plan
> d'adressage du rapport (192.168.20.0/24) : adapter les IP si votre VMnet8 est différent.

## Photos du stage chez Union IT Services

Pendant le stage, j'ai aussi travaillé sur du matériel réel : ouverture et inspection de serveurs rack, configuration RAID, installation de VMware ESXi, gestion de machines virtuelles avec Hyper-V et inventaire du parc avec GLPI.

| | |
|---|---|
| <img src="docs/img/stage/serveur-rack-ouvert.jpg" width="300" alt="Serveur rack ouvert"> | <img src="docs/img/stage/serveur-carte-mere.jpg" width="300" alt="Carte mère du serveur"> |
| Serveur rack ouvert (processeurs, mémoire, ventilation) | Carte mère et composants du serveur |
| <img src="docs/img/stage/poste-de-travail.jpg" width="300" alt="Poste de travail"> | <img src="docs/img/stage/configuration-raid.jpg" width="300" alt="Configuration RAID"> |
| Poste de travail devant un serveur ouvert | Utilitaire de configuration RAID (volumes logiques) |
| <img src="docs/img/stage/vmware-esxi.jpg" width="300" alt="VMware ESXi"> | <img src="docs/img/stage/hyper-v-manager.jpg" width="300" alt="Hyper-V Manager"> |
| Démarrage de VMware ESXi sur le serveur | Hyper-V Manager : machines virtuelles |
| <img src="docs/img/stage/glpi-inventaire.jpg" width="300" alt="Tableau de bord GLPI"> | |
| Tableau de bord GLPI (inventaire du parc) | |

## Auteur et licence

Aicha El Mahdaoui, DUT Génie Informatique. Licence [MIT](LICENSE).
