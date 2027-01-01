# Jour 0 : découverte de ma VM Ubuntu

## Informations réseau (ip a)
- IP de la VM : 192.168.1.125/24 (DHCP VirtualBox)
- Réseau : 192.168.1.0, broadcast 192.168.1.255, 254 hôtes utilisables
- Passerelle : default via  192.168.1.1
- DNS : nameserver  127.0.0.53
- Ports en écoute : 53, 323, 5353, 631, 546

## Les 3 commandes
### ip route
- Passerelle par défaut : default via  192.168.1.1

### cat /etc/resolv.conf
- Serveur DNS :   nameserver  127.0.0.53

### ss -tuln
- Ports en écoute : 53, 323, 5353, 631, 546

## Ce que j'ai compris
- Un port ouvert = un service qui écoute = une surface d'attaque.
- sudo ne s'applique qu'à la commande qui le suit : à répéter après chaque &&.
- Le mot de passe par défaut (changeme) doit être changé dès la première connexion.

# Decouverte de ma VM Kali

## Informations réseau (ip a)
- IP de la VM : 192.168.1.124/24 (DHCP VirtualBox)
- Réseau : 192.168.1.0, broadcast 192.168.1.255, 254 hôtes utilisables
- Passerelle : default via  192.168.1.1
- DNS : nameserver  192.168.1.1
- Ports en écoute : 53655, 57321, 5353, 546, 46825, 41649, 1716

## Les 3 commandes
### ip route
- Passerelle par défaut : default via  192.168.1.1

### cat /etc/resolv.conf
- Serveur DNS :   nameserver  192.168.1.1

### ss -tuln
- Ports en écoute : 53655, 57321, 5353, 546, 46825, 41649, 1716
