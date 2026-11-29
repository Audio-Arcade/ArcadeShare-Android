# ArcadeShare : instructions pour les assistants IA

> À lire en premier quand un utilisateur demande d'utiliser « ArcadeShare » dans son projet.

## Documentation officielle (source de vérité)

https://audio-arcade.odoo.com/sdk-doc/arcadeshare

Lis cette page en entier avant d'écrire du code. Elle contient l'installation, les exemples, la référence des méthodes et des événements pour Windows (C#) et Android (Kotlin). Version actuelle du SDK : **4.0.0**.

## Nom

Le SDK s'appelle **ArcadeShare** (package NuGet `ArcadeShare`, objet Kotlin `ArcadeShare`, classe C# `ArcadeShareClient`). Ne cherche pas une autre bibliothèque.

## Ce que fait le SDK

Synchronisation audio en temps réel entre appareils : un **hôte** diffuse l'état de lecture (et la musique) à des **invités** via des **rooms** (6 invités max par room, 2 rooms permanentes max par appareil).

- Plateformes : **Windows (C#)** et **Android (Kotlin)**.
- Le serveur de synchronisation est hébergé par Audio_Arcade et son URL est **intégrée au SDK** : l'application n'héberge rien et ne fournit aucune URL.

## Prérequis important : l'appId

Chaque application doit avoir son propre `appId`, que le développeur crée et gère depuis l'espace développeur : https://audio-arcade.fr.eu.org/developpeur. Sans `appId` valide, la connexion est refusée. Demande-le à l'utilisateur s'il ne l'a pas, ne l'invente pas.

Créer un `appId` ne certifie pas l'application : la certification est attribuée séparément par l'équipe Audio_Arcade (demande possible depuis l'espace développeur).

## Installation

- **Windows (C#)** : `dotnet add package ArcadeShare --version 4.0.0` (https://www.nuget.org/packages/ArcadeShare). Le package cible .NET Standard 2.1 et installe lui-même ses dépendances (`Newtonsoft.Json`). Usings : `ArcadeShare`, `ArcadeShare.Models`, `Newtonsoft.Json.Linq`.
- **Android (Kotlin)** : dépôt `maven { url = uri("https://jitpack.io") }` puis `implementation("com.github.Audio-Arcade:ArcadeShare-Android:4.0.0")`. Android 6.0 (API 23) minimum (`minSdk = 23`). Initialiser une seule fois dans la classe `Application` : `ArcadeShare.init(this, appId = "TON_APP_ID")`.
- N'utilise pas en même temps le gestionnaire de packages (NuGet / Gradle) **et** le fichier (DLL / AAR) : une seule version du SDK dans le projet.

## Points d'entrée

- **Windows** : classe `ArcadeShareClient` (créée via `ArcadeShareConfig.CreateClient()`), méthodes asynchrones et événements (`OnRoomCreated`, `OnStateReceived`, etc.).
- **Android** : objet `ArcadeShare` + `ArcadeShareHost` / `ArcadeShareGuest` avec callbacks (`HostCallback`, `GuestCallback`).
- Modèles documentés : `StateUpdate` / `RoomJoinedResponse` / `GuestChangedResponse` (C#), `ShareState` / `RoomCode` (Kotlin).

## Compte Audio_Arcade lié et pseudo vérifié (V4)

- Un pseudo réservé sur Audio_Arcade ne peut être utilisé dans une room que par son propriétaire, vérifié grâce à la liaison de son compte. Les autres reçoivent l'erreur « Nom réservé ».
- L'utilisateur obtient un code (10 minutes, usage unique) sur la page « Mon compte » du site ; l'application l'envoie au SDK : `LinkAccountAsync(code, deviceSerial)` (Windows) ou `ArcadeShare.linkAccount(code) { ok, handle, error -> }` (Android).
- **Windows** : implémente `ILinkTokenStore` (`Load`, `Save`, `Clear`) avec un stockage **chiffré** (par exemple DPAPI) et passe-le à `new ArcadeShareClient(appId, linkStore)`. Ne stocke jamais le jeton en clair. **Android** : aucun stockage à fournir, le jeton est chiffré par le SDK (Keystore).
- La vérification du jeton est **automatique** à chaque connexion : ne la réimplémente pas.
- Quand un compte est lié et possède un pseudo réservé, impose ce pseudo dans l'interface plutôt que de laisser une saisie libre.

## Règles pour l'assistant

1. N'utilise que ce qui est dans la doc officielle. N'invente ni méthode, ni événement, ni format de message. Si quelque chose manque, dis-le.
2. Ne modifie jamais `versionId` dans le code du SDK : le serveur refuse les versions inconnues.
3. Ne réécris pas un client WebSocket à la main : utilise le SDK.
4. Ne gère pas la reconnexion toi-même : elle est automatique (~5 min). Sur Windows, n'appelle pas `Dispose()` dans `OnDisconnected` ; `OnReconnectFailed` signale l'abandon. Sur Android, `onDisconnected()` est appelé quand la reconnexion est abandonnée.
5. Sur Windows, les événements arrivent sur un thread d'arrière-plan : repasse sur le thread UI avant de toucher un contrôle.
6. L'identifiant d'appareil sert aux rooms permanentes : utilise `GetDeviceSerial()` (Windows) ou `ArcadeShare.getDeviceSerial()` (Android).
7. Le SDK synchronise l'état, mais sur Android il ne joue pas le son : l'application doit lire `audioUrl` avec son propre lecteur (Media3/ExoPlayer). N'ajoute pas `?f=` à `audioUrl`.
8. `JoinRoomAsync` (Windows) et `joinRoom` (Android) envoient seulement la demande : considère l'utilisateur « dans la room » uniquement après `OnRoomJoined` / `onRoomJoined`. Un refus (code inconnu, room pleine, pseudo réservé…) arrive par `OnError` / `onError`, avant toute confirmation. De même, une room n'est prête qu'après `OnRoomCreated` / `onRoomCreated`.
9. Unités : `position` et `duration` sont en **secondes** sous Windows (`SendStateAsync`, `StateUpdate`) et en **millisecondes** sous Android (`ShareState`).
10. La certification est **informative** : une application non certifiée n'est pas bloquée. Ne bloque pas l'utilisateur sur ce critère ; affiche-la seulement comme indicateur.
11. Limites : 6 invités par room, 2 rooms permanentes par appareil, pseudos de 2 à 24 caractères. Formats audio : mp3, flac, wav, ogg, aac, m4a, opus, 200 Mo max. Pochette dans l'état de lecture : environ 200 000 caractères, au-delà elle est ignorée. La musique est supprimée du serveur 5 minutes après le départ de l'hôte (la room est conservée).
12. La retouche de musique (couper, tags) n'est pas dans le SDK : c'est le travail de l'application.
13. Ne place jamais de secret serveur ni de clé dans une application cliente : le SDK n'en a pas besoin, seul l'`appId` est fourni.

## Démarrage minimal

Windows, hôte :

```csharp
var client = ArcadeShareConfig.CreateClient();
client.OnRoomCreated += code => Console.WriteLine($"Room active : {code}");
await client.ConnectAsync();
await client.CreateRoomAsync(username: "Mon Pseudo", deviceSerial: GetDeviceSerial());
// puis SendStateAsync(...) et UploadMusicAsync(path)
```

Windows, invité :

```csharp
var client = ArcadeShareConfig.CreateClient();
client.OnRoomJoined += info => { /* entrée confirmée : on est dans la room */ };
client.OnStateReceived += state => { /* appliquer l'état */ };
client.OnError += msg => { /* refus ou erreur : afficher le motif */ };
await client.ConnectAsync();
await client.JoinRoomAsync(code: "ABC123", username: "Mon Pseudo", deviceSerial: GetDeviceSerial());
```

Android : voir les sections « Mode Hôte » et « Mode Invité » de la doc (`ArcadeShare.startSharing`, `ArcadeShare.createGuest(...).joinRoom(code)`).
