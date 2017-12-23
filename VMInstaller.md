# DESCRIPTION
**VMInstaller** est un script permettant d'installer sur une **machine virtuelle VirtualBox** les éléments suivants :
- Additions Invités VirtualBox
- Serveur de base de données Mariabd, avec autorisation d'accès aux bases depuis tout les hosts
- OpenSSH avec autorisation de connexion en root, avec mot de passe
- Un serveur web au choix : Apache ou Nginx, pré-configuré, avec un certificat TLS auto-signé, mais aussi PHP (7.2 lors lors de la vidéo)

Lors de l'installation, le script demande de partager un dossier, qui sera immédiatement accessible via le serveur Web.

[Voir le tutoriel vidéo](https://www.youtube.com/watch?v=8rURUOjpapE)

# INSTALLATION

### **Votre Machine Virtuelle DOIT être configurée de telle sorte à ce qu'elle accès le réseau par votre carte réseau (accès par pont) et non via un NAT !**

```bash
apt install ca-certificates
wget https://raw.githubusercontent.com/TiCubius/SIO/master/VMInstaller.sh
chmod +x VMInstaller.sh
./VMInstaller.sh
```