# 📄 ft_irc

## 🇬🇧 English

**Project completed on March 3, 2025, at 7:40 PM.**

The goal of this project is to recreate an IRC (Internet Relay Chat) server that is compatible with an IRC client.

## Description

**ft_irc** is a network programming project that consists of implementing an IRC server following the IRC protocol.

This project provides a deeper understanding of:

* Socket programming
* TCP/IP networking
* Client-server architecture
* Multiplexing with `poll()`
* Concurrent client management
* IRC protocol implementation

## Features

* Multiple client connections
* User authentication with a password
* Nickname and username management
* Channel creation and management
* Public and private messaging
* Operator commands
* Channel modes
* Graceful client disconnection

## Compilation

```bash
make
```

## Usage

```bash
./ircserv <port> <password>
```

Example:

```bash
./ircserv 6667 mypassword
```

You can then connect using any IRC client, for example:

```bash
nc localhost 6667
```

or

```bash
irssi
```

## Skills Developed

* C++
* Network programming
* Socket API
* Event-driven programming
* Protocol implementation
* Process and resource management
* Team collaboration

---

# 📄 ft_irc

## 🇫🇷 Français

**Projet terminé le 3 mars 2025 à 19:40.**

Le but de ce projet est de recréer un serveur IRC (Internet Relay Chat) compatible avec un client IRC.

## Description

**ft_irc** est un projet de programmation réseau consistant à implémenter un serveur IRC conforme au protocole IRC.

Ce projet permet de mieux comprendre :

* La programmation réseau
* Les sockets TCP/IP
* L'architecture client-serveur
* Le multiplexage avec `poll()`
* La gestion de plusieurs clients simultanément
* L'implémentation du protocole IRC

## Fonctionnalités

* Connexion de plusieurs clients
* Authentification par mot de passe
* Gestion des pseudonymes et des utilisateurs
* Création et gestion des canaux
* Messages publics et privés
* Commandes d'opérateur
* Gestion des modes de canal
* Déconnexion propre des clients

## Compilation

```bash
make
```

## Utilisation

```bash
./ircserv <port> <mot_de_passe>
```

Exemple :

```bash
./ircserv 6667 monmotdepasse
```

Vous pouvez ensuite vous connecter avec un client IRC, par exemple :

```bash
nc localhost 6667
```

ou

```bash
irssi
```

## Compétences développées

* C++
* Programmation réseau
* API des sockets
* Programmation événementielle
* Implémentation d'un protocole
* Gestion des ressources
* Travail en équipe
