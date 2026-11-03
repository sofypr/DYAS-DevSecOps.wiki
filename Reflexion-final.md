# Reflexión final

### 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

Cada uno mira una capa distinta de lo que desplegamos:

- **SAST (CodeQL)** analiza **nuestro propio código** sin ejecutarlo y busca patrones inseguros que escribimos nosotros. *Ejemplo en el proyecto:* H-01, la protección CSRF desactivada en `SeguridadConfig.java`.
- **SCA (Trivy sobre `pom.xml`)** analiza **el código de terceros** que declaramos como dependencia y lo compara con bases de CVE conocidos. El problema no está en lo que escribimos, sino en lo que importamos. *Ejemplo:* `commons-text` 1.9 con CVE-2022-42889 (ejercicio 1), o H-03 y H-04 con Tomcat y Jackson.
- **El escaneo de la imagen (Trivy sobre la imagen)** analiza **todo lo que viaja al servidor**: el sistema operativo base (Ubuntu en `eclipse-temurin`), la JVM y el `.jar` final. Encuentra vulnerabilidades en paquetes del sistema que nunca aparecen en el `pom.xml`. *Ejemplo:* H-05, las vulnerabilidades MEDIUM y LOW de paquetes de Ubuntu sin corrección publicada.

En nuestro proyecto de curso aplicaríamos lo mismo: SAST para los controladores y la lógica que escribimos, SCA para las librerías de Spring y de terceros, y escaneo de imagen para la imagen base que elijamos.

### 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque **git no olvida**. Cualquiera con acceso al repositorio puede ver un commit antiguo y leer la llave aunque el archivo actual ya no la tenga. Lo comprobamos en el ejercicio 2: borramos la línea en un segundo commit y Gitleaks siguió fallando, porque el primer commit seguía ahí. Si solo revisara los archivos actuales, daría una falsa sensación de seguridad: el secreto seguiría expuesto en el historial, en los *forks* y en las copias locales. Por eso la respuesta correcta ante un secreto filtrado es **rotarlo** y, si hace falta, reescribir el historial.

### 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

El umbral de dependencias bloquea **HIGH y CRITICAL con corrección**, mientras que el de la imagen solo bloquea **CRITICAL con corrección**. La diferencia es de **control**: las dependencias las elegimos y actualizamos nosotros con una línea del `pom.xml`. Los paquetes del sistema operativo base dependen de que el mantenedor de la imagen (`eclipse-temurin`/Ubuntu) publique una versión corregida, y suelen tener muchos hallazgos HIGH. Un umbral igual de estricto dejaría el pipeline en rojo por cosas que el equipo no puede arreglar de inmediato, y la gente terminaría ignorándolo.

En nuestro proyecto **sí lo endureceríamos a HIGH** si usamos una imagen base mínima (*distroless* o Alpine con JRE), que tiene muchos menos paquetes y por tanto menos hallazgos. Lo acompañaríamos de Dependabot para actualizar la imagen base y de un registro de excepciones justificadas, como el de `docs/seguridad.md`.

### 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

El runner **ejecuta código del repositorio en nuestra propia máquina**, con acceso a Docker (y Docker equivale a root) y a la red local. Si alguien logra ejecutar un workflow malicioso en él, por ejemplo con un Pull Request desde un *fork*, puede tomar control del equipo, robar secretos o moverse a otras máquinas de la red (amenaza A7 de `docs/seguridad.md`).

Mitigaciones aplicadas:

- **Los Pull Requests nunca usan el runner:** corren en runners de GitHub, y `cd.yml` no se dispara con `pull_request`.
- **Solo dos jobs usan `self-hosted`** (desplegar y revertir), y solo desde `main`, tags `vX.Y.Z` o la reversión manual, dentro del environment `produccion`.
- **`main` protegida:** todo lo que llega ahí pasó por PR, aprobación y los cinco checks.
- **Se despliega solo una imagen firmada** por nuestro workflow, verificada por digest.
- **El contenedor corre endurecido:** usuario sin privilegios (UID 10001), `cap_drop: ALL`, `no-new-privileges` y sistema de archivos de solo lectura.
- **Permisos mínimos del `GITHUB_TOKEN`** en cada job (`packages: read` en el despliegue).

También aprendimos que el runner es infraestructura que hay que cuidar: se cayó, dejó la copia de git corrupta y chocó con un contenedor manual (ver [Despliegue](Despliegue)).

### 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Hoy tenemos **despliegue continuo**: todo lo que llega a `main` y pasa los controles se despliega en producción sin intervención humana. En la **entrega continua**, cada cambio queda **listo** para desplegar (construido, probado, firmado y publicado), pero la puesta en producción la decide una persona.

El cambio sería pequeño gracias a cómo está armado el pipeline: agregar **revisores obligatorios** (*Required reviewers*) al environment `produccion`. Así el job *Desplegar y verificar* queda en espera hasta que alguien lo apruebe. Otra opción es desplegar automáticamente solo a un environment `staging` y dejar `produccion` para los tags `vX.Y.Z` con aprobación manual.

### 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

El escaneo de la imagen responde a la pregunta *"¿esta imagen tiene vulnerabilidades conocidas?"*. La firma responde a otra: *"¿esta imagen la construyó nuestro pipeline?"*.

El ataque que solo evita la firma es la **suplantación de la imagen en el registro**. Alguien con una credencial filtrada de GHCR construye su propia imagen, con una puerta trasera hecha por él mismo que no es ningún CVE conocido, y la sube con una etiqueta que parece legítima, como `sha-manual` o incluso moviendo `1.0.1`. Trivy la aprobaría, porque no tiene vulnerabilidades *conocidas*. Pero no tiene una firma de `cd.yml` de `sofypr/DYAS-DevSecOps`, así que `verificar-firma.sh` la rechaza con `FIRMA NO VÁLIDA` y no se despliega. Como desplegamos **por digest**, mover la etiqueta tampoco sirve: se despliega exactamente el contenido que se firmó.
