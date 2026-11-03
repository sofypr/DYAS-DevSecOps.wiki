# Arquitectura verificada

La arquitectura del servicio es **hexagonal**: el `dominio` (reglas de negocio) está en el centro, la `aplicacion` (casos de uso) se comunica con el exterior por **puertos**, y los `adaptadores` (web, persistencia) implementan esos puertos. Esas fronteras no se dejan a la buena voluntad: se prueban automáticamente.

## Reglas de ArchUnit (`ArquitecturaTest`)

| # | Regla | Por qué |
|---|---|---|
| 1 | `dominioNoDependeDeCapasExternas` | El dominio no puede usar clases de `aplicacion` ni de `adaptadores`: es el centro del hexágono y no debe cambiar cuando cambian las capas externas. |
| 2 | `dominioNoDependeDeFrameworks` | El dominio no puede depender de Spring ni de JPA. Las reglas de negocio deben poder probarse y reutilizarse sin frameworks. |
| 3 | `aplicacionSoloDependeDelDominioYDeSusPuertos` | Los casos de uso hablan con el exterior solo a través de puertos. |
| 4 | `adaptadoresAisladosEntreSi` | Arquitectura de cebolla: los adaptadores no se conocen entre sí. |

Las reglas corren en el job **Build, pruebas, cobertura y arquitectura**. Si una se viola, el pipeline se detiene **aunque el código compile y todas las pruebas de negocio pasen**.

## Evidencia en rojo: Ejercicio 3

En la rama `ejercicio3-arquitectura` cambiamos la validación de `registradaPor` en `Reserva.java` por una utilidad de Spring:

```java
import org.springframework.util.StringUtils;
...
if (!StringUtils.hasText(registradaPor)) {
```

El código es correcto y hace lo mismo, pero **mete Spring dentro del dominio**. ArchUnit lo detectó y falló el job de build (regla 2, `dominioNoDependeDeFrameworks`). El job de imagen quedó omitido porque depende del build:

![Ejercicio 3: job de build en rojo](images/ej3-build-rojo.png)

El Pull Request quedó **bloqueado**: checks requeridos en rojo y sin aprobación, así que *Merging is blocked*. Lo cerramos sin fusionar.

![Ejercicio 3: Pull Request bloqueado](images/ej3-pr-bloqueado.png)

**Recuperación:** como el PR no se fusionó, `main` nunca recibió la violación. Las siguientes ejecuciones de `main` muestran el build y la arquitectura en verde (ver [El pipeline](El-pipeline)).

## SLO con k6

Además de la estructura, verificamos el **desempeño** del sistema desplegado. `perf/slo.js` define el SLO como umbrales de k6:

| Umbral | Valor |
|---|---|
| `http_req_duration` | p95 < **500 ms** |
| `http_req_failed` | < **1 %** de errores |
| `checks` | > 99 % de respuestas correctas |

La carga es de 20 iteraciones por segundo durante 30 s, con creación y consulta de reservas autenticadas. Corre en el paso **Prueba de carga del SLO (k6)** del job *Desplegar y verificar*, **contra el entorno ya desplegado**. Si no se cumple, k6 termina con código 99, el paso falla y se ejecuta la reversión automática. El reporte queda como artefacto **`reporte-slo`** en cada ejecución de CD.

En la ejecución de CD en verde, el paso de la prueba de carga pasó y el artefacto `reporte-slo` quedó publicado:

![CD en verde con la prueba de carga del SLO](images/cd-verde-tag-v1.0.1.png)
