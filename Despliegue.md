# Despliegue

## Runner autohospedado

El despliegue corre en un **runner autohospedado** registrado en la máquina del equipo (Ubuntu en WSL), con las etiquetas `self-hosted`, `linux` y `dyas`. Solo los jobs **Desplegar y verificar** y **Reversión manual** usan este runner. Los Pull Requests corren siempre en runners de GitHub, así que el código de un PR nunca se ejecuta en nuestra máquina.

![Runner ejecutando el despliegue con resultado Succeeded](images/runner-succeeded.png)

## Environment `produccion`

Los valores de configuración del despliegue están en el environment **`produccion`** (*Settings → Environments*). Los valores no sensibles van en **Variables**:

![Variables del environment produccion](images/environment-variables.png)

Las contraseñas van en **Secrets**. GitHub nunca muestra su valor, solo el nombre y la fecha de actualización:

![Secretos del environment produccion](images/environment-secrets.png)

| Tipo | Nombre |
|---|---|
| Variable | `APP_URL`, `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO` |
| Secret | `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` |
| Variable del repositorio | `DESPLIEGUE = activo` (habilita los jobs del runner) |

Antes de activar `DESPLIEGUE`, el CD corría hasta publicar la imagen y el job de despliegue quedaba omitido:

![CD sin despliegue, antes de activar el runner](images/cd-sin-despliegue.png)

## Imagen en GHCR

Cada ejecución de CD publica la imagen en `ghcr.io/sofypr/dyas-devsecops` con dos etiquetas: la **versión** del `pom.xml` y el **SHA** del commit. Nunca se usa `latest`. Etiquetas publicadas:

| Etiqueta | Commit |
|---|---|
| `1.0.0`, `sha-e06a3cb` | "Agrega integrantes del grupo" |
| `1.0.1`, `sha-9c9817b` | Merge del PR #6 (tag `v1.0.1`) |

La imagen se despliega **por digest** (`imagen:sha-9c9817b@sha256:…`). Aunque alguien mueva la etiqueta, se despliega exactamente lo que se firmó.

## Ejecución de CD en verde con el tag `v1.0.1`

Publicamos el tag `v1.0.1` y el pipeline completo terminó en **Success**: verificación de la firma, despliegue con Docker Compose, prueba de humo y prueba de carga del SLO.

![CD v1.0.1 en verde](images/cd-verde-tag-v1.0.1.png)

Verificación de la versión desplegada:

```console
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.0.1+sha.9c9817b"}}

$ curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8090/
401
```

El `401` es correcto: la API está arriba y exige autenticación.

## Problemas que encontramos y cómo los resolvimos

El primer despliegue no salió a la primera. Lo documentamos porque es parte del aprendizaje.

**1. El runner perdió la conexión.** El primer intento falló con *"The self-hosted runner lost communication with the server"* porque el proceso del runner se detuvo a mitad del job. **Solución:** dejar `./run.sh` corriendo en una terminal dedicada y evitar que el equipo se suspenda.

**2. Copia del repositorio corrupta en el runner.** Al reintentar, el checkout falló con `cannot lock ref 'refs/tags/v1.0.1': reference broken`. La interrupción anterior dejó dañado el tag en la carpeta de trabajo del runner.

![Error de referencia de git en el runner](images/problema-ref-git.png)

**Solución:** borrar la carpeta de trabajo para que el runner descargue el código limpio:

```bash
cd ~/actions-runner/actions-runner
rm -rf _work/DYAS-DevSecOps
```

**3. Puerto 8090 ocupado.** El despliegue falló con `failed to bind host port 0.0.0.0:8090/tcp: address already in use`. Vale la pena ver que **la reversión automática sí se ejecutó**, como dice el diseño, aunque también chocó con el mismo puerto.

![Puerto 8090 ocupado y reversión automática](images/problema-puerto-8090.png)

La causa era un contenedor `reservas-app-1` que habíamos levantado a mano en el Docker Desktop de Windows durante los pasos locales del taller. Lo encontramos con `netstat -ano | findstr :8090`, que señalaba a `com.docker.backend.exe`, y luego con `docker ps`. **Solución:** `docker compose down` en la copia local. Desde entonces, la aplicación solo la levanta el pipeline.
