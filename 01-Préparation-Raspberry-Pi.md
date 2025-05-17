##  Installer la dernière version de raspbian

[https://www.raspberrypi.org/downloads/raspberry-pi-os/](https://www.raspberrypi.org/downloads/raspberry-pi-os/)

Pour activer ssh au premier boot, il fat ajouter un fichier vide `ssh` à la racine de la carte mémoire.

## Mise à jour

```
sudo apt update
sudo apt full-upgrade
```
Source: [https://www.raspberrypi.org/documentation/raspbian/updating.md](https://www.raspberrypi.org/documentation/raspbian/updating.md)

## Installation de packages

```
sudo apt install net-tools
```


## Echange de clés SSH

Les termes entre `{}` sont à remplacer par la valeur adéquate.

Sous Windows
```
type $env:USERPROFILE\.ssh\id_rsa.pub | ssh {user}@{IP-ADDRESS-OR-FQDN} "cat >> .ssh/authorized_keys"
```

Source : <https://www.chrisjhart.com/Windows-10-ssh-copy-id/#copy-ssh-key-to-remote-linux-device>

Sous Linux / Mac
```
ssh-copy-id -i ~/.ssh/id_dsa.pub {user}@{IP-ADDRESS-OR-FQDN}
```

## Configuration système

```
sudo apt-get install raspi-config
sudo raspi-config
```

1. Changer le mot de passe : 1. Sytem Options > S3 Password
1. Changer le locale a fr_fr_UTF8 : 5.Localisation Options > L1 Locale
1. Changer le TimeZone : 5.Localisation Options > L2 Timezone
1. Changer le nom de la machine : : 1. Sytem Options > S4 Hostname
1. Expanding the usable space : 6.Advanced Options > A1.Expand FileSystem

## Configuration SSH

Changement du port par défaut

```
 sudo systemctl edit ssh.socket
```

Ajouter le texte suivant dans le fichier :
```
[Socket]
ListenStream=
ListenStream=<PORT>
```

```
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo ufw allow 7880/tcp
netstat -tnl | grep 22
netstat -tnl | grep <PORT>
```

Source : https://lafibre.info/serveur-linux/changer-le-port-de-ssh-ubuntu-24-04/

## Installer Docker

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Source : https://docs.docker.com/engine/install/ubuntu/

## Mise  à jour automatique

```
sudo apt install -y unattended-upgrades

echo 'Unattended-Upgrade::Origins-Pattern {
//      Fix missing Rasbian sources.
        "origin=Debian,codename=${distro_codename},label=Debian";
        "origin=Debian,codename=${distro_codename},label=Debian-Security";
        "origin=Raspbian,codename=${distro_codename},label=Raspbian";
        "origin=Raspberry Pi Foundation,codename=${distro_codename},label=Raspberry Pi Foundation";
};' | sudo tee /etc/apt/apt.conf.d/51unattended-upgrades-raspbian
```

Source : [https://qastack.fr/raspberrypi/38931/how-do-i-set-my-raspberry-pi-to-automatically-update-upgrade](https://qastack.fr/raspberrypi/38931/how-do-i-set-my-raspberry-pi-to-automatically-update-upgrade)

Les logs sont dans `/var/log/unattended-upgrades/unattended-upgrades.log`

## AutoMount du disque dur externe
```
sudo mdkir /mnt/usb
sudo blkid

/dev/mmcblk0p1: LABEL_FATBOOT="boot" LABEL="boot" UUID="592B-C92C" TYPE="vfat" PARTUUID="c7a625b9-01"
/dev/mmcblk0p2: LABEL="rootfs" UUID="706944a6-7d0f-4a45-9f8c-7fb07375e9f7" TYPE="ext4" PARTUUID="c7a625b9-02"
/dev/mmcblk0: PTUUID="c7a625b9" PTTYPE="dos"
/dev/sda1: LABEL="Maxtor" UUID="CE06F06106F04C49" TYPE="ntfs" PTTYPE="atari" PARTUUID="70350cde-01"

```

Récupérer l'identifiant UUID du disque dur

Modifier le fichier fstab

```
sudo vi /etc/fstab
```

Coller la ligne suivante dans le fichier et enregistrer

```
UUID=CE06F06106F04C49 /mnt/usb ntfs defaults,auto,users,rw,nofail,umask=000 0 0
```

```
sudo mount /mnt/usb
```
Création d'un lien symbolique

```
sudo ln -s /mnt/usb/mcm/ mcm-prod
```