---
name: dockerizar
description: Crea un Dockerfile optimizado y un compose.yml con límites de recursos para el despliegue del proyecto.
---

# Habilidad: Dockerizar

Cuando recibas la instrucción "dockerizar", debés ejecutar de forma autónoma los siguientes pasos en el proyecto:

## 1. 🐳 Creación del Dockerfile
Creá un archivo `Dockerfile` en la raíz del proyecto con el siguiente contenido base:
- **Base:** Imagen oficial `node:22-alpine` o más nueva.
- **Directorio de trabajo:** `/app`.
- **Dependencias:** Copiar `package.json` y `package-lock.json` si existe, y ejecutar `npm install --omit=dev`.
- **Código:** Copiar todos los archivos excepto los ignorados por `.dockerignore`.
- **Puerto:** Exponer el puerto `3000`.
- **Comando:** `CMD ["node", "app.js"]`.

## 2. 🎛️ Creación del compose.yml
Creá un archivo `compose.yml` en la raíz del proyecto que declare los servicios. Debe incluir de forma estricta los límites de recursos:
```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
    volumes:
      - ./musictracker.db:/app/musictracker.db
      - ./public/images:/app/public/images
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
    restart: unless-stopped
```

## 3. 📑 Documentación en el Proyecto
Actualizá el archivo `README.md` del proyecto en español (es_AR) agregando una sección numerada sobre cómo compilar y arrancar el contenedor con Docker Compose.
