# Cadena de suministro y desempeño

## Verificación de la firma de la imagen (Paso 11)

El job **Publicar la imagen en GHCR** firma el **digest** de la imagen con cosign, usando la firma sin llaves de Sigstore. El certificado dice qué workflow, de qué repositorio y desde qué rama o tag firmó. La firma queda registrada en el registro público de transparencia **Rekor**.

Verificamos la firma nosotros mismos, desde la máquina del runner:

```console
$ export GITHUB_REPOSITORY=sofypr/DYAS-DevSecOps
$ scripts/verificar-firma.sh ghcr.io/sofypr/dyas-devsecops:sha-9c9817b
==> Descargando ghcr.io/sofypr/dyas-devsecops:sha-9c9817b para obtener su digest
==> Verificando la firma de ghcr.io/sofypr/dyas-devsecops@sha256:ddd51e21beaa6c433d0f7c7e50325b618f0ef3337b70c6cc313e6e79ba71a5d0
    identidad esperada: ^https://github\.com/sofypr/DYAS-DevSecOps/\.github/workflows/cd\.yml@refs/(heads/main|tags/v[0-9]+\.[0-9]+\.[0-9]+)$

Verification for ghcr.io/sofypr/dyas-devsecops@sha256:ddd51e21... --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates
==> Firma válida: ghcr.io/sofypr/dyas-devsecops@sha256:ddd51e21beaa6c433d0f7c7e50325b618f0ef3337b70c6cc313e6e79ba71a5d0
```

La identidad esperada solo acepta `cd.yml` de **nuestro** repositorio, ejecutado desde `main` o desde un tag `vX.Y.Z`. Una imagen idéntica subida a mano, o firmada por el workflow de otro repositorio, da `FIRMA NO VÁLIDA` y no se despliega.

## Métricas DORA

Ejecutamos `dora.yml` (*Actions → Métricas DORA → Run workflow*):

![Métricas DORA](images/dora.png)

| Métrica | Valor | Interpretación |
|---|---|---|
| **Frecuencia de despliegue** | 2 despliegues exitosos por semana | Cuántas veces llega a producción un cambio verificado. Es baja porque el repositorio es de un taller corto; en un equipo de alto desempeño se despliega varias veces al día. |
| **Tiempo de espera de los cambios** (mediana) | 1.8 h | Tiempo desde el commit hasta que queda desplegado. Incluye la espera de la revisión del PR y la duración del pipeline (unos 7 minutos). |
| **Tasa de fallos de los cambios** | 0 % | El script cuenta el resultado **final** de cada ejecución de *Desplegar y verificar*. Los intentos fallidos que tuvimos (runner caído, puerto ocupado) se resolvieron con un *re-run* en la misma ejecución, que terminó en verde. |
| **Tiempo de restauración** (mediana) | sin datos | Como ningún despliegue quedó fallido, no hubo nada que restaurar. Esta métrica aparecería con el ejercicio 5 (una versión que incumple el SLO y se revierte sola). |

**Para discutir:** si subimos el umbral de cobertura y el pipeline tarda más, **empeora el tiempo de espera de los cambios**. Si la prueba de carga detecta en el pipeline un problema que antes llegaba a producción, **mejora la tasa de fallos de los cambios** y, con la reversión automática, también el **tiempo de restauración**.
