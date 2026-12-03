---
name: imaginea
description: Construye y publica la imagen Docker del proyecto en GitHub Container Registry (GHCR) con su versión semántica y el tag latest.
---

# Habilidad: Imaginea

Cuando recibas la instrucción "imaginea", debés ejecutar de forma autónoma la siguiente secuencia para construir y publicar la imagen Docker del proyecto en GHCR:

## 1. 🔍 Verificación de `Dockerfile`
Comprobá que exista un `Dockerfile` en la raíz del proyecto.
- Si no existe, informalo al usuario y detené el proceso.

## 2. 🏷️ Nombre de la imagen y versión
1. **Repositorio:** Obtené `<usuario>` y `<repositorio>` en **minúsculas** desde el remoto de GitHub (`git remote get-url origin`). El formato será `ghcr.io/<usuario>/<repositorio>`.
2. **Versión semántica:** Obtené la versión actual (`vMajor.Minor.Patch`) desde el último tag de git (`git describe --tags --abbrev=0`) o desde `package.json` (anteponiendo `v` si hace falta). Si no existe ninguna versión, usá únicamente el tag `latest`.

## 3. 🏗️ Construcción y etiquetado
Construí la imagen con la versión semántica (si existe) y `latest`:
```bash
docker build -t ghcr.io/<usuario>/<repositorio>:vMajor.Minor.Patch -t ghcr.io/<usuario>/<repositorio>:latest .
```

## 4. 🚀 Publicación en GHCR
Subí los tags generados al registro:
```bash
docker push ghcr.io/<usuario>/<repositorio>:vMajor.Minor.Patch
docker push ghcr.io/<usuario>/<repositorio>:latest
```

## 5. 🔐 Manejo de autenticación
Si falla el `docker push` por autenticación:
1. Intentá autenticar automáticamente con:
   ```bash
   gh auth token | docker login ghcr.io -u <usuario> --password-stdin
   ```
   (requiere que `gh` CLI tenga el scope `write:packages`) y reintentá el push.
2. Si sigue fallando, informá al usuario cómo iniciar sesión manualmente con un Personal Access Token con permiso `write:packages`.
