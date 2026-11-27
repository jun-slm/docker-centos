# Docker sur CentOS : installation, images et conteneurs

**Auteur :** Junaid Saleem , BUT Informatique (1re année).
**Contexte :** SAE « Installation d’un poste pour le développement ».

## Objectif

Installer Docker Engine sur CentOS, utiliser une image existante, puis créer une image personnalisée.

## 1. Installation de Docker Engine

### 1.1 Suppression d’anciennes versions

Les anciens paquets Docker peuvent entrer en conflit avec Docker Engine.

```bash
sudo dnf remove docker \
  docker-client \
  docker-client-latest \
  docker-common \
  docker-latest \
  docker-latest-logrotate \
  docker-logrotate \
  docker-engine
```

### 1.2 Ajout du dépôt officiel

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

### 1.3 Installation et démarrage

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

### 1.4 Vérification

```bash
sudo docker run hello-world
```

## 2. Utilisation d’une image existante

Exemple avec l’image `swift` :

```bash
sudo docker pull swift
sudo docker images
sudo docker run --security-opt seccomp=unconfined -it swift /bin/bash
```

Dans le conteneur, lancer l’interpréteur Swift :

```text
swift repl
let nombre = 7
let carre = nombre * nombre
carre // 49
```

L’option `--security-opt seccomp=unconfined` assouplit les restrictions seccomp du conteneur pour ce scénario de TP.

## 3. Création d’une image personnalisée avec docker commit

Lancer un conteneur :

```bash
sudo docker run -ti --name swift swift
```

Dans le conteneur :

```bash
apt-get update
apt-get install -y python3 python3-numpy nano
exit
```

Créer une image à partir du conteneur :

```bash
sudo docker commit -m "Conteneur swift avec python3, numpy et nano" swift adminetu/test:sae
sudo docker images
sudo docker run -it <ID_de_l_image>
```

Vérification : `docker images` doit afficher `adminetu/test:sae`. Le conteneur lancé depuis cette image doit proposer Python 3 et `swift repl`.

## Compétences travaillées

- Installation de Docker Engine et démarrage du service.
- Téléchargement et lancement d’une image.
- Utilisation d’un conteneur interactif.
- Création d’une image personnalisée avec `docker commit`.

## Auteur

Junaid Saleem - [LinkedIn](https://linkedin.com/in/junaidsaleem-contact)
