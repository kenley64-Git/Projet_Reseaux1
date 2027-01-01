# Chapitre 5 : Comment se protéger et conclusion

## 

## 5.1. Conseils pratiques pour les utilisateurs sur un Wi-Fi public



Même si les réseaux Wi-Fi publics sont souvent peu sécurisés, il est possible de s'y connecter sans mettre ses informations personnelles en danger, à condition d'adopter quelques bons réflexes simples au quotidien. En Haïti, lorsque l'on utilise le Wi-Fi gratuit d'un restaurant, d'un hôtel, d'une banque ou d'une université pour économiser son plan internet Digicel ou Natcom, chaque utilisateur doit d'abord protéger lui-même son téléphone ou son ordinateur.

La première habitude très efficace est d'utiliser un *VPN* (Virtual Private Network ou réseau privé virtuel). Un VPN est une application que l'on installe sur son téléphone ou son ordinateur et qui crée un tunnel fermé et chiffré entre l'appareil et Internet. Grâce au VPN, même si un pirate est assis à côté et espionne le réseau Wi-Fi du lieu, il ne peut rien lire de ce que vous envoyez ou recevez, car toutes vos données sont brouillées du début à la fin.

Ensuite, il faut toujours vérifier la présence du *petit cadenas (HTTPS)* à côté de l'adresse des sites web que l'on visite dans le navigateur. Lorsque l'adresse commence par https://, cela veut dire que les échanges entre votre appareil et le site sont protégés. Si un site affiche un avertissement de sécurité ou n'a pas de cadenas, il ne faut jamais y entrer son nom d'utilisateur ni son mot de passe sur un Wi-Fi public.

Il est aussi très important de *désactiver la connexion automatique au Wi-Fi* dans les réglages de son téléphone et de son ordinateur. Quand cette option reste activée, l'appareil cherche tout seul des réseaux connus et peut se connecter sans votre accord à un faux Wi-Fi créé par un pirate. De la même façon, il faut désactiver le partage de fichiers et le Bluetooth lorsqu'on est dans un lieu public, afin que personne sur le même réseau ne puisse voir vos dossiers.

Enfin, la règle la plus simple reste la prudence : sur un Wi-Fi gratuit ouvert à tout le monde, il faut *éviter de faire des opérations sensibles*, comme consulter son compte bancaire en ligne, faire des paiements par carte ou changer ses mots de passe importants. Si l'on doit absolument faire une opération confidentielle, il vaut mieux couper le Wi-Fi et utiliser directement ses données mobiles, qui sont beaucoup plus difficiles à espionner.







## 5.2. Ce que doivent faire les propriétaires de lieux publics



La sécurité d'un Wi-Fi public ne dépend pas uniquement des utilisateurs : les gérants de restaurants, d'hôtels, de banques ou d'universités en Haïti ont aussi une grande responsabilité. Même avec un routeur ordinaire acheté sur le marché, quelques réglages simples permettent de rendre le réseau beaucoup plus sûr pour tout le monde :



* Créer un réseau invité séparé :Il ne faut jamais mélanger les clients avec les ordinateurs du bureau, de la caisse ou de l'administration. Le routeur doit diffuser deux réseaux différents : un réseau privé bien caché pour le travail et un réseau invité pour les visiteurs.



* Activer l'isolation des clients (*AP Isolation) :Cette fonction bloque la communication directe entre les téléphones connectés au même Wi-Fi. Ainsi, même si un pirate est connecté au réseau du restaurant, il ne peut pas voir ni attaquer l'ordinateur de son voisin de table.



* Utiliser WPA2 ou WPA3 avec un bon mot de passe :Il faut supprimer les vieux systèmes comme le WEP, changer le mot de passe du Wi-Fi régulièrement (par exemple chaque semaine ou chaque mois) et ne jamais laisser le mot de passe par défaut écrit sous le boîtier du routeur.



* Mettre à jour le routeur :* Installer les mises à jour du fabricant permet de corriger les failles connues que les pirates utilisent pour entrer dans l'appareil.



## Limites de l'étude et Perspectives d'évolution



### Limites de l'étude

Bien que ce travail permette d'analyser en détail les menaces sur les réseaux Wi-Fi publics et de valider une architecture isolée sous Cisco Packet Tracer, il présente certaines limites liées au cadre académique du projet :

- **Simulation logicielle :** Les tests d'isolation et de filtrage ont été effectués dans un environnement virtuel (*Cisco Packet Tracer*) plutôt que sur des routeurs et points d'accès physiques réels.

- **Absence de tests de charge :** La maquette simule un nombre restreint d'appareils clients et ne mesure pas l'impact de plusieurs dizaines de connexions simultanées sur la bande passante.

- **Authentification partagée :** La configuration utilise une clé pré-partagée (*WPA2-PSK*), qui protège bien les données contre l'écoute externe mais ne permet pas encore d'attribuer un identifiant unique à chaque utilisateur.



### Perspectives d'évolution

À partir des résultats obtenus avec la maquette *CK64Tech*, plusieurs améliorations peuvent être envisagées pour déployer cette solution dans un établissement réel en Haïti (université, hôtel ou entreprise) :

- **Authentification individuelle (WPA2 / WPA3-Enterprise) :** Mettre en place un serveur **RADIUS** afin que chaque étudiant ou client se connecte avec son propre identifiant et mot de passe personnel.

- **Découpage avancé en VLANs :** Utiliser des commutateurs administrables et des sous-réseaux virtuels (**VLAN**) pour séparer encore plus finement les invités, le personnel administratif et les équipements sensibles.

- **Détection active des intrusions (WIDS / WIPS) :** Ajouter un système de surveillance radio capable de détecter et bloquer automatiquement les faux points d'accès (*Evil Twin*) à proximité du bâtiment.



# Conclusion



Au terme de ce travail, nous avons vu que les réseaux Wi-Fi publics sont devenus indispensables dans notre quotidien, surtout en Haïti où ils permettent aux étudiants et aux travailleurs d'accéder facilement à Internet sans épuiser leurs plans mobiles. Cependant, cette grande commodité cache de vrais risques : parce que les ondes radio circulent librement dans l'air et que beaucoup de réseaux publics sont mal configurés, un pirate peut facilement créer un faux point d'accès (Evil Twin) ou espionner les données envoyées en clair.



Pour répondre à notre question de départ, la protection sur un Wi-Fi public repose sur deux efforts complémentaires. D'un côté, les responsables d'établissements doivent séparer leur réseau privé du réseau invité, activer l'isolation des clients et utiliser le chiffrement WPA2 ou WPA3. De l'autre côté, chaque utilisateur doit rester prudent en utilisant un VPN, en vérifiant toujours le cadenas HTTPS sur les sites web et en évitant les opérations bancaires sur un réseau ouvert. C'est en appliquant ces règles simples que chacun pourra profiter d'Internet en toute tranquillité.





## Bibliographie / Références


1. Federal Trade Commission (FTC), *Are Public Wi-Fi Networks Safe? What You Need To Know*. Consumer Advice. [En ligne]. Disponible : ftc.gov

2. J. F. Kurose et K. W. Ross, *Computer Networking: A Top-Down Approach*, 8e éd. Boston, MA, USA: Pearson, 2021.

3. Institute of Electrical and Electronics Engineers (IEEE), *IEEE Standard for Information Technology—Telecommunications and Information Exchange between Systems - Local and Metropolitan Area Networks—Specific Requirements - Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE Std 802.11-2020, 2021. [En ligne]. Disponible : ieee.org

4. Wi-Fi Alliance, *Wi-Fi CERTIFIED WPA3™ Security: Highlights and Technical Overview*. Wi-Fi Alliance, 2022. [En ligne]. Disponible : wi-fi.org

5. M. S. Gast, *802.11ac: A Survival Guide: Wi-Fi at Gigabit and Beyond*. Sebastopol, CA, USA: O'Reilly Media, 2013.

6. National Institute of Standards and Technology (NIST), *Guidelines for Securing Wireless Local Area Networks (WLANs)*, NIST Special Publication 800-153, U.S. Department of Commerce, 2012. DOI : 10.6028/NIST.SP.800-153

7. Wireshark Foundation, *Wireshark User's Guide : Capturing Live Network Data (802.11 Wireless)*. Wireshark Documentation. [En ligne]. Disponible : wireshark.org

8. Agence nationale de la sécurité des systèmes d'information (ANSSI), *Les Essentiels : Sécurisation des réseaux Wi-Fi*, v1.0. Secrétariat général de la défense et de la sécurité nationale, 2026. [En ligne]. Disponible : cyber.gouv.fr

9. Cisco Systems, *Cisco Wireless Controller Configuration Guide, Release 8.10 : Chapter WLAN Security*. Cisco Technical Documentation, 2022. [En ligne]. Disponible : cisco.com

10. Cisco Networking Academy, *Cisco Packet Tracer : Documentation et ressources de simulation réseau*. Cisco Systems. [En ligne]. Disponible : netacad.com

