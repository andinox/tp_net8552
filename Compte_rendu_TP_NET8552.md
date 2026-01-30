# Compte rendu — NET8552 Orchestration de Services Reseau
**Nom** : Nicolas Riedel

**Module** : NET8552 — Orchestration de Services Reseau
**Annee** : 2025–2026
**Encadrant** : Pr Walid GAALOUL
**Environnement** : VM Ubuntu 20.04 LTS

---

## 0. Resume express
Ce TP met en place une chaine de VNFs (Firewall -> Load Balancer -> Web Server), deployee avec Docker, decrite via TOSCA et orchestree par xOpera. Un workflow BPMN formalise la sequence de deploiement. Les tests `curl` valident le parcours du flux a travers toute la chaine.

---

## 1. Objectifs du TP
1. Comprendre le principe de VNF chain.
2. Deployer les trois VNFs sous Docker.
3. Decrire les dependances en TOSCA.
4. Orchestrer le deploiement avec xOpera.
5. Modeliser le workflow en BPMN.
6. Verifier le flux reseau de bout en bout.

---

## 2. Environnement et outils
- **OS** : Ubuntu 20.04 LTS
- **Outils** : Docker, Docker Compose, Python 3, xOpera, Camunda Modeler
- **Images** :
  - Firewall : wallarm/api-firewall (remplace ici par un relai TCP pour assurer le flux)
  - Load Balancer : haproxytech/haproxy-alpine
  - Web Server : nginx

**Note technique** : l'image `wallarm/api-firewall` demande une configuration specifique pour relayer du trafic HTTP. Pour garantir un flux de bout en bout, un relai TCP `alpine/socat` est utilise dans les fichiers de deploiement.

---

## 3. Deploiement Docker Compose
Fichier : `rendu_tp_net8552/docker-compose.yml`

- **Firewall (relai TCP)** : point d'entree du trafic.
- **Load Balancer (HAProxy)** : distribue vers le backend.
- **Web Server (NGINX)** : repond aux requetes HTTP.

Commandes de base :
```bash
docker-compose up -d
docker ps
```

**Preuves attendues** :
- Capture `docker ps`.
- Sortie `curl` (8080, 9090, 8081).

---

## 4. Modele TOSCA
Fichier : `rendu_tp_net8552/service-chain.yaml`

La topologie decrit les dependances **Firewall -> Load Balancer -> Web Server**. xOpera respecte l'ordre en executant les playbooks associes a chaque noeud.

---

## 5. Orchestration xOpera
Playbooks : `rendu_tp_net8552/playbooks/*.yaml`

Commandes :
```bash
opera deploy service-chain.yaml
opera undeploy
```

**Preuves attendues** :
- Capture de la console de deploiement.
- `docker ps` apres orchestration.

---

## 6. Workflow BPMN
Fichier : `rendu_tp_net8552/network-service-chain.bpmn`

Le diagramme decrit :
1. Start Event
2. Deploy Firewall
3. Deploy Load Balancer
4. Deploy Web Server
5. Test Connectivity
6. End Event

**Preuves** :
- Capture du diagramme dans Camunda Modeler : `rendu_tp_net8552/screenshots/workflow_bpmn.png`

---

## 7. Verification du flux
Commandes a executer :
```bash
curl http://localhost:8080
curl http://localhost:9090
curl http://localhost:8081
```

Resultats observes (30/01/2026) :
- 8080 : HTTP 200
- 9090 : HTTP 200
- 8081 : HTTP 200

Logs utiles :
```bash
docker logs vnf-firewall
docker logs vnf-lb
docker logs vnf-web
```

**Preuves attendues** :
- Captures des reponses `curl` (HTTP 200).
- Captures des logs confirmant le passage du flux.

---

## 8. Resultats et observations
| Etape | Attendu | Observe | Commentaire |
| --- | --- | --- | --- |
| Docker compose | 3 conteneurs actifs | OK | vnf-firewall, vnf-lb, vnf-web |
| TOSCA + xOpera | Deploiement ordonne | A completer |  |
| BPMN | Enchainement correct | A completer |  |
| Tests reseau | Flux traverse la chaine | OK | HTTP 200 sur 8080/9090/8081 |

---

## 9. Analyse rapide
- **TOSCA** decrit la structure et les dependances des VNFs.
- **BPMN** formalise la sequence de deploiement et l'intervention humaine (test).
- Separation utile : l'orchestration technique reste independante du workflow metier.

---

## 10. Conclusion
Le TP montre l'interet de l'orchestration pour automatiser une chaine de services reseau. Docker fournit l'execution, TOSCA structure la dependance, xOpera orchestre, et BPMN formalise la sequence. Les tests valident le parcours du flux.

---

## 11. Annexes
- `rendu_tp_net8552/docker-compose.yml`
- `rendu_tp_net8552/service-chain.yaml`
- `rendu_tp_net8552/network-service-chain.bpmn`
- `rendu_tp_net8552/playbooks/`
- `rendu_tp_net8552/haproxy.cfg`
