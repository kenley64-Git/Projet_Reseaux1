# Chapitre 1 : Introduction et fonctionnement de base d'un réseau Wi-Fi



## Introduction



Aujourd'hui, presque tout le monde a besoin d'Internet chaque jour. Que ce soit pour suivre des cours en ligne, faire des recherches pour l'université, travailler, envoyer des fichiers ou simplement parler avec sa famille et ses amis sur les réseaux sociaux, être connecté est devenu indispensable. En Haïti, beaucoup d'étudiants et de jeunes travailleurs utilisent un téléphone intelligent ou un ordinateur portable. Mais acheter souvent des plans internet chez Digicel ou Natcom coûte cher, et la connexion mobile n'est pas toujours rapide ni stable dans tous les quartiers.



À cause de cela, beaucoup de gens préfèrent utiliser les réseaux Wi-Fi publics gratuits ou ouverts aux clients. On les trouve un peu partout : dans les universités, les hôtels, les bars, les restaurants, les cybercafés, les salles d'attente, les banques, les aéroports ou même sur certaines places publiques. L'avantage est clair : il suffit d'activer le Wi-Fi sur son téléphone ou son ordinateur pour avoir Internet gratuitement, souvent avec une meilleure vitesse, sans épuiser son forfait internet mobile. Que ce soit pour télécharger des films et des séries ou pour suivre des cours en ligne, le Wi-Fi public aide beaucoup.



Mais cette grande facilité cache un vrai problème que la plupart des utilisateurs ignorent : la sécurité de ces réseaux est souvent très faible, voire absente. Contrairement au Wi-Fi de la maison qui a un mot de passe privé réservé à la famille et aux proches, un Wi-Fi public est fait pour laisser entrer tout le monde rapidement. Souvent, il n'y a pas de mot de passe, ou bien le même mot de passe est écrit sur un mur et utilisé par des dizaines d'inconnus en même temps. Tout le monde se retrouve alors connecté sur le même réseau sans aucune protection entre les appareils.



Cela rend le travail très facile pour les pirates informatiques ou les personnes mal intentionnées. Quelqu'un assis à une table voisine dans un restaurant ou un hôtel peut utiliser des logiciels gratuits pour voir ce qui passe sur le réseau, créer un faux Wi-Fi avec le même nom que celui du lieu, ou voler les informations envoyées par les autres. Sans s'en rendre compte, une personne qui lit ses e-mails, ouvre son compte Facebook ou regarde son compte bancaire sur un Wi-Fi ouvert risque de se faire voler ses mots de passe en quelques secondes.



Face à ce danger, nous devons nous poser une question importante : **comment protéger nos appareils et nos données personnelles quand nous utilisons un Wi-Fi public ?**



Pour répondre clairement à cette question, notre travail est divisé en cinq grandes parties :

* **Dans la première partie**, nous donnerons la liste des abréviations et nous expliquerons avec des mots simples comment marche un réseau Wi-Fi (ondes radio, point d'accès, adresse IP) ainsi que la différence entre un réseau privé et un réseau public.
* **Dans la deuxième partie**, nous verrons comment les systèmes de sécurité Wi-Fi ont évolué, depuis l'ancien système WEP jusqu'aux nouveaux systèmes WPA2 et WPA3.
* **Dans la troisième partie**, nous montrerons les principales attaques que font les pirates sur les réseaux gratuits, comme le faux point d'accès (*Evil Twin*) ou le vol de messages.
* **Dans la quatrième partie**, nous regarderons des cas réels dans les lieux publics en Haïti (bars, restaurants, hôtels, campus universitaires) et nous expliquerons pourquoi les pages d'accueil Wi-Fi ne suffisent pas pour protéger les utilisateurs.
* **Enfin, dans le cinquième chapitre**, nous proposerons des solutions concrètes et des conseils pratiques destinés aussi bien aux utilisateurs qu'aux propriétaires de lieux publics, avant de conclure notre étude.



## 1.2. Comment marche un réseau Wi-Fi et quelle est la différence entre un réseau privé et un réseau public ?



Pour bien comprendre pourquoi un Wi-Fi public peut être risqué, il faut d'abord voir comment passe une connexion sans fil. Contrairement à un ordinateur de bureau branché avec un câble réseau bleu (câble Ethernet), un téléphone ou un laptop connecté en Wi-Fi envoie et reçoit ses données dans l'air grâce à des **ondes radio**. Ces ondes voyagent entre votre appareil et un boîtier appelé **point d'accès** ou **routeur Wi-Fi**, qui est lui-même relié à Internet par un câble ou une antenne d'un opérateur comme Digicel ou Natcom.



Chaque réseau Wi-Fi a un nom visible sur l'écran de votre téléphone : c'est ce qu'on appelle le **SSID** (*Service Set Identifier*), par exemple « WiFi_Restaurant » ou « Hotel_Clients ». Quand vous cliquez sur ce nom pour vous connecter, le routeur reconnaît votre appareil grâce à son numéro unique de fabrication (appelé **adresse MAC**) et lui donne automatiquement une **adresse IP** locale grâce à un système nommé DHCP. C'est cette adresse IP qui permet au routeur de savoir à quel téléphone ou à quel ordinateur il doit envoyer la page web, la vidéo ou le message WhatsApp demandé.



Le point très important à retenir, c'est que les ondes radio ne s'arrêtent pas aux murs d'une salle comme le ferait un câble. Elles partent dans toutes les directions autour du routeur, parfois jusqu'à plusieurs dizaines de mètres dans la rue. Cela veut dire que toute personne qui se trouve dans la zone du signal Wi-Fi peut capter les ondes qui passent dans l'air. Si les informations ne sont pas bien brouillées (chiffrées), n'importe qui avec un logiciel spécial peut les lire.



C'est là que l'on voit la grande différence entre un **réseau Wi-Fi privé** et un **réseau Wi-Fi public** :

- **Le réseau Wi-Fi privé (à la maison ou au bureau) :** Il est protégé par un mot de passe secret que seuls les membres de la famille ou les employés connaissent. Le propriétaire du réseau sait exactement quels appareils sont connectés. Les données qui passent dans l'air sont chiffrées avec une clé privée, ce qui empêche un voisin ou un passant dans la rue de lire ce que vous faites sur Internet.

- **Le réseau Wi-Fi public (dans un bar, un restaurant, un hôtel ou une université) :** Il est ouvert à tout le monde pour permettre aux clients ou aux étudiants de se connecter vite. Soit il n'y a pas de mot de passe, soit le même mot de passe est écrit sur un mur pour tout le monde. Comme des dizaines d'inconnus partagent le même point d'accès en même temps, vos données passent au milieu d'appareils que vous ne connaissez pas. Si le gérant du lieu n'a pas activé de protections spéciales, un pirate connecté au même Wi-Fi peut voir votre appareil sur le réseau et essayer d'intercepter vos messages.



