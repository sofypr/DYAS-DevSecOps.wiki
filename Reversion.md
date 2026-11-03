# Reversión

El pipeline tiene dos formas de volver a una versión anterior:

| Tipo | Cuándo ocurre | Qué hace |
|---|---|---|
| **Automática** | Paso *Reversión automática* del job **Desplegar y verificar**, si falla el despliegue, la prueba de humo o el SLO | Ejecuta `scripts/rollback.sh` y vuelve a la última versión que funcionó. El pipeline queda en rojo igual, porque la versión nueva no pasó la verificación. |
| **Manual** | *Actions → CD → Run workflow*, indicando el tag de la imagen | Job **Reversión manual**: valida el tag, **verifica la firma** de esa imagen, la despliega y corre la prueba de humo. |

Las dos verifican la firma: **una reversión también es un despliegue**, así que solo se puede volver a una imagen que haya construido y firmado nuestro `cd.yml`.

## Reversión manual ejecutada

**Antes:** estaba desplegada la versión `1.0.1` (commit `9c9817b`).

```console
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.0.1+sha.9c9817b"}}
```

Confirmamos qué etiquetas existían en GHCR:

```console
$ for t in sha-e06a3cb sha-9c9817b 1.0.1 1.0.0; do docker manifest inspect ghcr.io/sofypr/dyas-devsecops:$t >/dev/null 2>&1 && echo "$t existe"; done
sha-e06a3cb existe
sha-9c9817b existe
1.0.1 existe
1.0.0 existe
```

**Ejecución:** *Run workflow* con el tag `sha-e06a3cb`.

El primer intento falló en el paso **Validar el tag**, porque el valor se pegó con espacios al inicio. Es una protección del workflow: el tag solo puede tener letras, números, `.`, `_` y `-`, y así se evita que alguien inyecte comandos por el formulario.

![Tag rechazado por la validación](images/reversion-tag-invalido.png)

Con el tag bien escrito, el job **Reversión manual** terminó en verde: firma verificada, imagen desplegada y prueba de humo superada.

![Reversión manual en verde (CD #5)](images/reversion-manual-verde.png)

**Después:** quedó desplegada la versión anterior.

```console
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.0.0+sha.e06a3cb"}}
```

## Reversión automática

En los primeros intentos de despliegue, cuando el puerto 8090 estaba ocupado, se ve que el paso **Reversión automática** se disparó solo después de que falló *Desplegar con Docker Compose*. Ver [Despliegue → Problemas que encontramos](Despliegue#problemas-que-encontramos-y-cómo-los-resolvimos).
