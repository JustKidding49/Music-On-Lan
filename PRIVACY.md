# Music On LAN: Privacy policy

*Version of 2026-12-22. English first, [version française plus bas](#politique-de-confidentialité).*

Music On LAN is an application for LG webOS TVs. It plays the music of **your own Music Assistant server** on your local network. This page says what the application keeps, what it sends and to whom.

**In short:** the application has no account, no advertising, no analytics and no tracking. Its developer receives nothing. Your data stays on your TV and goes only to the servers you choose.

## What stays on your TV

Stored in a private folder of the application, only readable by it:

- **Music Assistant server:** its address and ports, the user name used to sign in, and the **access token** that the server gives after sign-in. Your **password is not kept**: it is held in a private file only while the sign-in request is running, then erased as soon as the server answers.
- **Player identity and pairing:** a key pair that identifies this TV as a player to the server, and the pairing key agreed with it.
- **Home Assistant (optional):** its address and a refresh key. Your Home Assistant password is used once to sign in and is never stored.
- **Light scenes (optional):** the scenes you create (names, lights and colors).
- **Settings:** language, display style, screensaver, clock and date options, accessibility choices.
- **Technical information about the TV** (model, webOS version) used to choose how the application runs. It stays on the TV. Your Music Assistant server only receives what any player announces: the player name (with the TV name), the manufacturer and product name ("LG Electronics", "LG webOS TV") and the application version.

**To erase it:** *Settings > Help and maintenance > Reset configuration* erases the server address and the accesses (the player identity, the pairing and the language are kept).

## What the application sends, and to whom

| To | What | Why |
| --- | --- | --- |
| **Your Music Assistant server** (address you enter) | Your user name and password at sign-in, then the access token; player commands; the audio connection (Sendspin); the player name, which starts with `MoL-LG-Player_` followed by the TV name | Sign in, browse and play your music |
| **Your Home Assistant server** (optional, address you enter) | Your sign-in, then the refresh key; light and weather requests | Light scenes and weather |
| **Open-Meteo** (`open-meteo.com`, optional) | The city name you type to search, then the coordinates (about 1 km precision) of the city you choose | Weather on the clock screen. Used only if you choose a city; Home Assistant can provide the weather instead |
| **Servers hosting cover art** | The request for each cover image, from the TV | Show covers. The addresses come from your Music Assistant server |

Communications with your own servers use the address and security you configured: prefer `https://` addresses. A plain `http://` address sends your data, including your sign-in details, unencrypted over the networks it crosses. For Home Assistant, the app accepts `http://` on your home network only. For Music Assistant, it does not restrict it: use `https://` for any server reached outside your home network.

The application does **not** send data to its developer, to LG, or to any advertiser. It has no analytics, crash reporting or tracking. It does not read your contacts, camera, microphone or files.

## Music and content

The application plays what **your** Music Assistant server provides. It hosts no music. The streaming services, their accounts and their terms are those you configured in Music Assistant.

## Local network

To find your server, the application can search your local network (mDNS). It also opens a local audio connection used to send sound to the TV's player. Both stay on your network.

## Children

The application is a general-purpose music player and does not knowingly collect data about children.

## Your rights and contact

Because the developer receives no personal data, there is no account to access, correct or delete on the developer's side. You control your data from the TV (reset) and from your own servers. For a question about this policy, contact the developer through the project page: <https://github.com/JustKidding49/Music-On-Lan>.

## Changes

If the application's data use changes, this policy is updated before the new version is released, with a new date.

---

# Politique de confidentialité

*Version du 22 décembre 2026.*

Music On LAN est une application pour TV LG webOS. Elle lit la musique de **votre propre serveur Music Assistant**, sur votre réseau local. Cette page indique ce que l'application conserve, ce qu'elle envoie et à qui.

**En résumé :** l'application n'a ni compte, ni publicité, ni statistiques, ni suivi. Son développeur ne reçoit rien. Vos données restent sur votre TV et ne vont que vers les serveurs que vous choisissez.

## Ce qui reste sur votre TV

Conservé dans un dossier privé de l'application, lisible par elle seule :

- **Serveur Music Assistant :** son adresse et ses ports, l'identifiant utilisé pour se connecter et le **jeton d'accès** donné par le serveur après la connexion. Votre **mot de passe n'est pas conservé** : il reste dans un fichier privé le temps de la requête de connexion, puis il est effacé dès que le serveur répond.
- **Identité du lecteur et appairage :** une paire de clés qui identifie cette TV comme lecteur auprès du serveur, et la clé d'appairage convenue avec lui.
- **Home Assistant (facultatif) :** son adresse et une clé de renouvellement. Votre mot de passe Home Assistant sert une fois à se connecter et n'est jamais conservé.
- **Scènes lumineuses (facultatif) :** les scènes que vous créez (noms, lumières et couleurs).
- **Réglages :** langue, style d'affichage, veille, options de l'horloge et de la date, choix d'accessibilité.
- **Informations techniques sur la TV** (modèle, version de webOS) servant à choisir le mode de fonctionnement. Elles restent sur la TV. Votre serveur Music Assistant reçoit seulement ce que tout lecteur annonce : le nom du lecteur (avec le nom de la TV), le fabricant et le nom du produit (« LG Electronics », « LG webOS TV ») et la version de l'application.

**Pour effacer :** *Réglages > Aide et maintenance > Réinitialiser la configuration* efface l'adresse du serveur et les accès (l'identité du lecteur, l'appairage et la langue sont conservés).

## Ce que l'application envoie, et à qui

| Vers | Quoi | Pourquoi |
| --- | --- | --- |
| **Votre serveur Music Assistant** (adresse saisie par vous) | Identifiant et mot de passe à la connexion, puis le jeton d'accès ; commandes du lecteur ; la liaison audio (Sendspin) ; le nom du lecteur, qui commence par `MoL-LG-Player_` suivi du nom de la TV | Se connecter, parcourir et lire votre musique |
| **Votre serveur Home Assistant** (facultatif, adresse saisie par vous) | Votre connexion, puis la clé de renouvellement ; demandes de lumières et de météo | Scènes lumineuses et météo |
| **Open-Meteo** (`open-meteo.com`, facultatif) | Le nom de la ville que vous tapez pour chercher, puis les coordonnées (précision d'environ 1 km) de la ville choisie | Météo sur l'écran de l'horloge. Utilisé seulement si vous choisissez une ville ; Home Assistant peut fournir la météo à la place |
| **Serveurs hébergeant les pochettes** | La demande de chaque image de pochette, depuis la TV | Afficher les pochettes. Les adresses viennent de votre serveur Music Assistant |

Les échanges avec vos propres serveurs utilisent l'adresse et la sécurité que vous avez configurées : préférez les adresses `https://`. Une adresse en `http://` simple envoie vos données, identifiants compris, sans chiffrement sur les réseaux traversés. Pour Home Assistant, l'application n'accepte le `http://` que sur votre réseau domestique. Pour Music Assistant, elle ne le restreint pas : utilisez `https://` pour tout serveur joint en dehors de chez vous.

L'application n'envoie **aucune** donnée à son développeur, à LG ni à un annonceur. Elle n'a ni statistiques, ni rapport de plantage, ni suivi. Elle ne lit ni vos contacts, ni la caméra, ni le micro, ni vos fichiers.

## Musique et contenus

L'application lit ce que **votre** serveur Music Assistant fournit. Elle n'héberge aucune musique. Les services de streaming, leurs comptes et leurs conditions sont ceux que vous avez configurés dans Music Assistant.

## Réseau local

Pour trouver votre serveur, l'application peut chercher sur votre réseau local (mDNS). Elle ouvre aussi une liaison audio locale qui envoie le son vers le lecteur de la TV. Les deux restent sur votre réseau.

## Enfants

L'application est un lecteur de musique généraliste et ne collecte pas sciemment de données sur les enfants.

## Vos droits et contact

Le développeur ne recevant aucune donnée personnelle, il n'y a pas de compte à consulter, corriger ou supprimer chez lui. Vous gardez la main depuis la TV (réinitialisation) et depuis vos propres serveurs. Pour une question sur cette politique, contactez le développeur via la page du projet : <https://github.com/JustKidding49/Music-On-Lan>.

## Modifications

Si l'usage des données change, cette politique est mise à jour avant la publication de la nouvelle version, avec une nouvelle date.