# Py4IoT — Entorno Python Contenerizado para IoT (Docker & Docker Hub)

Entorno de desarrollo reproducible basado en **Docker** y **JupyterLab** orientado a prácticas de Internet de las Cosas (IoT), diseñado tras una evaluación multicriterio entre máquinas virtuales y contenedores para laboratorios universitarios con recursos limitados (Ubuntu 24.04 LTS, 8 GB RAM, SSD 256 GB).

- **Imagen pública en Docker Hub:** [`yupe20245288/so-2026_2-551-20245288-py4iot:v1`](https://hub.docker.com/r/yupe20245288/so-2026_2-551-20245288-py4iot)
- **Peso en registro:** ~101 MB comprimida (`python:3.12-slim`)

## Arquitectura

```text
Ubuntu 24.04 LTS (Host, ~/py4iot-taller/workspace)
   └── Docker Engine
         └── Contenedor py4iot-lab [Python 3.12 + JupyterLab + paho-mqtt + pyserial + requests]
               ├── Puerto: 8888:8888
               └── Bind mount: ./workspace:/workspace
   └── Docker Hub (yupe20245288/so-2026_2-551-20245288-py4iot:v1)
```

## Estructura del repositorio

- `Dockerfile` — Imagen ligera sobre `python:3.12-slim` con `JupyterLab` como proceso principal.
- `requirements.txt` — Dependencias mínimas del perfil IoT (`jupyterlab`, `paho-mqtt`, `pyserial`, `requests`).
- `workspace/prueba_iot.ipynb` — Notebook de validación de versiones, cliente MQTT y puertos serie.

## Uso rápido

### Opción A: Ejecutar desde Docker Hub (sin compilar)
```bash
docker pull yupe20245288/so-2026_2-551-20245288-py4iot:v1
mkdir -p workspace
docker run -d --name py4iot-lab -p 8888:8888 -v "$(pwd)/workspace:/workspace" yupe20245288/so-2026_2-551-20245288-py4iot:v1
docker logs py4iot-lab
```

### Opción B: Construir localmente
```bash
docker build -t py4iot:v1 .
docker run -d --name py4iot-lab -p 8888:8888 -v "$(pwd)/workspace:/workspace" py4iot:v1
```

Accede a JupyterLab en `http://127.0.0.1:8888/lab` utilizando el token mostrado por `docker logs py4iot-lab`.

## Validaciones realizadas
- Aislamiento del sistema anfitrión (sin instalar JupyterLab ni librerías IoT en el host).
- Verificación de `Python 3.12.16`, `jupyterlab 4.6.6`, `paho-mqtt 2.2.0`, `pyserial 3.5` y `requests 2.34.2`.
- Inspección del proceso principal (`docker top` y `docker inspect`).
- Eliminación y recreación de contenedor preservando `prueba_iot.ipynb` vía *bind mount* (`-v`).
- Publicación (`docker push`) y recuperación limpia desde cero (`docker pull`).
