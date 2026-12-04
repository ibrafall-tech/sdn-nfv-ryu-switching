# SDN/NFV — Mininet, ComNetsEmu et contrôleur Ryu

Premiers pas dans les réseaux définis par logiciel : émulation avec Mininet, contrôle OpenFlow avec Ryu, puis hôtes conteneurisés avec ComNetsEmu.

## Contexte
TP1 SDN et NFV, Master 2 SRT (ESP/UCAD), 2025-2026. Encadrant : Mr Sadio.

## Ce qui a été fait
- **Environnement** : VM ComNetsEmu pilotée depuis VS Code (Remote-SSH).
- **Mininet** :
  - topologies simples puis avancées ;
  - anneau avec liens de 10, 100 et 1000 Mbit/s et Spanning Tree pour casser la boucle.
- **Contrôleur Ryu** :
  - application `simple_switch_13` ;
  - analyse des messages `Packet-In` (diffusion ARP, puis réponse) ;
  - installation des règles de flux et comportement en cas de panne.
- **Topology Viewer** : visualisation de la topologie découverte par LLDP.
- **ComNetsEmu** :
  - hôtes remplacés par des conteneurs Docker ;
  - tests de connectivité (0 % de perte) ;
  - mesures iPerf montrant l'effet de l'en-tête TCP et d'un RTT élevé (environ 400 ms) sur le débit.
- **Applications Ryu** : commutateurs de niveau 3 et de niveau 4 (`src/`).

## Exécution
```bash
ryu-manager src/switch_L3_app.py
sudo python3 src/topo.py
```

## Ce que j'en retiens
Le contrôleur SDN apporte la visibilité et l'intelligence au réseau. La NFV, elle, permet de déployer de vrais services dans des conteneurs.

![Capture du TP](captures/1.png)

## Contenu
- `src/` : applications Ryu (L3, L4) et topologie Mininet.
- `docs/` : rapport (43 pages).
- `captures/` : captures du TP.

## Licence
MIT pour le code (voir `LICENSE`) ; rapport : tous droits réservés.
