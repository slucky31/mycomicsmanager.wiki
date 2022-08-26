##  Installer la dernière version de raspbian

[https://www.raspberrypi.org/downloads/raspberry-pi-os/](https://www.raspberrypi.org/downloads/raspberry-pi-os/)

Pour activer ssh au premier boot, il fat ajouter un fichier vide `ssh` à la racine de la carte mémoire.

## Mise à jour

```
sudo apt update
sudo apt full-upgrade
```

Source: [https://www.raspberrypi.org/documentation/raspbian/updating.md](https://www.raspberrypi.org/documentation/raspbian/updating.md)

## Génération d'une clé SSH

```
ssh-keygen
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

## Installation des logiciels de bases

```
sudo apt-get install -y htop vim git
``` 

## Configuration système

```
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
sudo vi /etc/ssh/sshd_config
```

`#Port 22` devient `Port <Numéro de port>`

```
sudo service ssh restart
netstat -tnl | grep 22
```

Noralement, la dernière commande ne produit pas de résultats.

## Installer docker 

```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker pi
```

## Installer docker-compose

```
sudo apt-get install -y libffi-dev libssl-dev
sudo apt-get install -y python3 python3-pip
sudo apt-get remove python-configparser
sudo pip3 -v install docker-compose
```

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