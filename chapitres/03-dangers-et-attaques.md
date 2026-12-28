# Chapitre 03 — Dangers et attaques sur les réseaux Wi-Fi publics

## 3.1. Les faux réseaux Wi-Fi (attaque Evil Twin dans un lieu public)

### Principe de l'attaque
L'attaque **Evil Twin** (« mauvais jumeau ») consiste à déployer un faux point d'accès Wi-Fi (souvent via un ordinateur portable, un routeur de poche ou un micro-ordinateur équipé d'une carte Wi-Fi compatible) qui diffuse exactement le même **SSID** (nom de réseau) qu'un Wi-Fi public légitime (par exemple `Cafe_Centre_Gratuit` ou `Campus_WiFi`).

### Déroulement dans un lieu public
1. **Installation du faux AP :** L'attaquant se place à proximité des victimes et émet un signal plus fort que le routeur légitime.
2. **Connexion des appareils :** Les smartphones et ordinateurs configurés en connexion automatique — ou les utilisateurs attirés par un réseau « gratuit » — se connectent au mauvais point d'accès.
3. **Faux portail captif :** L'attaquant affiche parfois une fausse page d'accueil demandant un e-mail, un mot de passe, un numéro de téléphone ou des identifiants de réseau social.
4. **Relais ou blocage :** Selon l'objectif, le faux point d'accès peut soit rediriger vers Internet tout en observant le trafic, soit couper l'accès après avoir récupéré les informations.

### Signes d'alerte et limites de détection
* Apparition de **deux réseaux identiques** dans la liste Wi-Fi.
* Déconnexion soudaine suivie d'une reconnexion rapide.
* Certificat HTTPS invalide ou demande inhabituelle de reconnexion sur un portail captif.
* *Note :* Un simple changement d'adresse MAC ne suffit pas à empêcher l'attaque ; la détection repose surtout sur la surveillance radio (WIDS/WIPS) et l'utilisation de certificats/protocoles robustes.
