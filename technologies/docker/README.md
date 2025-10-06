# Docker

Docker è una piattaforma che permette di creare, distribuire ed eseguire applicazioni in container.

## Installazione

### Docker Desktop

Docker Desktop è l'applicazione ufficiale che include tutto il necessario per lavorare con Docker (Docker Engine, Docker CLI, Docker Compose).

#### Download

- **Windows**: [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
- **macOS**: [Docker Desktop for macOS](https://docs.docker.com/desktop/install/mac-install/)
- **Linux**: [Docker Desktop for Linux](https://docs.docker.com/desktop/install/linux-install/)

#### Requisiti di Sistema

- **Windows**: Windows 10 64-bit (Pro, Enterprise, o Education) con WSL 2
- **macOS**: macOS 11 o superiore
- **Linux**: Ubuntu, Debian, Fedora (64-bit)

## Verifica Installazione

Dopo l'installazione, verifica che Docker sia correttamente installato:

```bash
docker --version
docker-compose --version
```

## Risorse Utili

- [Documentazione Ufficiale Docker](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/) - Registry di immagini Docker
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

## Comandi Base

```bash
# Eseguire un container
docker run hello-world

# Listare i container in esecuzione
docker ps

# Listare tutti i container
docker ps -a

# Fermare un container
docker stop <container_id>

# Rimuovere un container
docker rm <container_id>

# Listare le immagini
docker images

# Rimuovere un'immagine
docker rmi <image_id>
```

## Prossimi Passi

Esplora gli altri esempi nella cartella `technologies/` per vedere Docker in azione con:
- Elasticsearch
- Qdrant
