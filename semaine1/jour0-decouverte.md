# Jour 0 : découverte de ma VM Ubuntu

## Informations réseau (ip a)
- IP de la VM : 10.0.2.15/24 (DHCP VirtualBox)
- Réseau : 10.0.2.0, broadcast 10.0.2.255, 254 hôtes utilisables
- Passerelle : default via  10.0.2.2
- DNS : nameserver  127.0.0.53
- Ports en écoute : (tes ports de ss -tuln)

## Les 3 commandes
### ip route
- Passerelle par défaut : default via  10.0.2.2

### cat /etc/resolv.conf
- Serveur DNS :   nameserver  127.0.0.53

### ss -tuln
- Ports en écoute : 53, 323, 5353, 631

## Ce que j'ai compris
- Un port ouvert = un service qui écoute = une surface d'attaque.
- sudo ne s'applique qu'à la commande qui le suit : à répéter après chaque &&.
- Le mot de passe par défaut (changeme) doit être changé dès la première connexion.
