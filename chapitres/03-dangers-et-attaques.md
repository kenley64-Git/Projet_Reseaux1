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

## 3.2. L'écoute clandestine du trafic (Sniffing sur un Wi-Fi ouvert)

Sur un réseau Wi-Fi public qui n'utilise pas de chiffrement solide (comme un réseau ouvert sans mot de passe dans un restaurant ou un hôtel), toutes les données envoyées par les appareils circulent dans l'air comme des paroles prononcées à voix haute dans une salle. L'attaque appelée **Sniffing** (ou reniflage de réseau) consiste pour un pirate à écouter discrètement tout ce qui passe sur le réseau sans rien modifier.

Pour faire cela, le pirate utilise un logiciel gratuit d'analyse réseau (comme Wireshark) installé sur son ordinateur portable, et place sa carte Wi-Fi en mode « écoute » (*mode moniteur*). Il peut alors capturer tous les paquets d'informations envoyés par les téléphones connectés autour de lui :
- **Les sites web visités :** Si les sites ne sont pas protégés par le cadenas HTTPS, le pirate voit exactement les pages consultées.
- **Les mots de passe et messages envoyés en clair :** Tout identifiant ou formulaire rempli sur un site non chiffré apparaît directement en texte lisible sur l'écran du pirate.
- **Les informations sur les appareils :** Le pirate voit la liste de tous les téléphones et laptops connectés au même Wi-Fi, avec leur adresse IP et leur adresse MAC.

Le plus grand danger du Sniffing, c'est qu'il est **totalement invisible** pour la victime : la connexion Internet continue de marcher normalement, sans aucune coupure, pendant que le pirate enregistre les données en silence.

## 3.3. L'attaque de l'homme du milieu (Man-in-the-Middle / MITM)

Alors que le Sniffing consiste seulement à écouter passivement, l'attaque de l'**homme du milieu** (*Man-in-the-Middle* ou **MITM**) va beaucoup plus loin : le pirate se place activement entre votre appareil et le routeur Wi-Fi du lieu public. Votre téléphone croit parler directement au routeur, et le routeur croit parler directement à votre téléphone, mais en réalité toutes vos communications passent d'abord par l'ordinateur du pirate.

Sur un Wi-Fi public où les appareils ne sont pas isolés les uns des autres, le pirate utilise souvent une technique appelée **ARP Spoofing** pour tromper les appareils connectés et détourner tout le trafic vers lui. Une fois au milieu de la connexion, il peut :
- **Lire vos échanges privés** en temps réel.
- **Modifier le contenu d'une page web** avant qu'elle ne s'affiche sur votre écran (par exemple pour vous rediriger vers une fausse page de connexion Facebook ou bancaire).
- **Voler vos sessions actives** pour entrer dans vos comptes sans même avoir besoin de connaître votre mot de passe.

Cette attaque montre pourquoi il ne faut jamais faire confiance à un réseau Wi-Fi public par défaut, et pourquoi l'utilisation d'un **VPN** et du protocole **HTTPS** est indispensable pour empêcher le pirate de lire ou de modifier les données interceptées.
