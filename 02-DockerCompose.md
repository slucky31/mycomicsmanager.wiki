## Configuration pour Caddy

```
docker network create caddy
docker volume create --name=caddy_data
```

pour lister les networks existants

`docker network ls`

## Fichier docker-compose

```
cd
vi docker-compose.yml
```

Tips : dans vi, pour empecher autoindent lors du coller, il faut saisir : `:set paste`

Source : <https://stackoverflow.com/questions/2514445/turning-off-auto-indent-when-pasting-text-into-vim>

```
version: '2.1'

services:
  portainer:
    image: portainer/portainer
    container_name: portainer
    command: -H unix:///var/run/docker.sock
    restart: unless-stopped
    ports:
      - 9000:9000
      - 8000:8000
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /data/portainer:/data

  duckdns:
    image: linuxserver/duckdns
    container_name: duckdns
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Paris
      - SUBDOMAINS=ndtmcm
      - TOKEN=97af1639-a333-46b9-9274-4d2ad1554bb4
      - LOG_FILE=true
    volumes:
      - /data/duckdns/config:/config
    restart: unless-stopped

  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --interval 30
    restart: unless-stopped

  mycomicsmanager:
    image: slucky31/mycomicsmanager-web:latest
    container_name: mycomicsmanager
    restart: unless-stopped
    ports:
      - 8080:80

  mycomicsmanager-api:
    image: slucky31/mycomicsmanager-api:latest
    container_name: mycomicsmanager-api
    restart: unless-stopped
    ports:
      - 5000:80
```

## Tester la création  et le lancement des containers

```
sudo docker-compose up
```

Portainer doit être accessible à l'adresse <http://[IP]:9000/>

## Lancer en mode daemon

```
sudo docker-compose up -d
```