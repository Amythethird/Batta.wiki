Für das Deployment wurde Docker als etablierteste Technologie zu Containerisierung gewählt. Dies erleichtert zum einen das Setup auf dem Server selbst und ermöglicht außerdem später eine einfachere Migration zu einem anderen Setting, sollte z. B. ein produktiver Einsatz erfolgen und eine höhere Performance gefragt sein.

Zur Zeit der Entwicklung des Projekts steht dem Projektteam für das Deployment ein privater Ubuntu-Server mit Plesk-Administration zur Verfügung.

Dabei werden jeweils vom Frontend sowie vom Backend lokal Docker-Images gebaut und in dafür vorgesehene Repositories im Docker Hub gepusht. Mit Hilfe von Docker Compose werden anschließend die Images aus dem Docker Hub auf dem Server heruntergeladen, Container auf deren Grundlage gebaut und gestartet. Für die Strapi Datenbank und Media Library wurden zudem Bind Mounts eingerichtet, um diese auch beim Neustart der Container auf dem Server zu persistieren. 

Eine ausführliche Anleitung für das Deployment findet sich in der [README](https://github.com/Amythethird/Batta#deployment).