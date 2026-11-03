# Taller de DevSecOps y Despliegue Continuo

**Curso:** Diseño y Arquitectura de Software (DYAS) – Universidad de La Sabana
**Repositorio:** [sofypr/DYAS-DevSecOps](https://github.com/sofypr/DYAS-DevSecOps)

## Integrantes

| Nombre | Correo institucional |
|---|---|
| Sofy Alejandra Prada Murillo | sofyprmu@unisabana.edu.co |
| Juan Camilo Estevez Otalora | juanesot@unisabana.edu.co |

## Propósito del taller

En este taller construimos un pipeline de **CI/CD con seguridad integrada (DevSecOps)** para un servicio de reservas de salas de la biblioteca. Es una API REST en Spring Boot con arquitectura hexagonal y PostgreSQL.

El objetivo es que **ningún cambio llegue a producción si no supera controles automáticos**:

- **Calidad y arquitectura:** compilación, pruebas, cobertura del dominio ≥ 80 % y reglas de ArchUnit.
- **Seguridad:** SAST con CodeQL, SCA con Trivy, secretos con Gitleaks y escaneo de la imagen con Trivy.
- **Cadena de suministro:** la imagen se publica en GHCR con su SBOM y se firma con Sigstore. Solo se despliega una imagen firmada por nuestro workflow.
- **Despliegue continuo:** cada cambio en `main` se despliega en un runner autohospedado y se verifica con una prueba de humo y una prueba de carga (SLO: p95 < 500 ms, errores < 1 %).
- **Reversión:** automática si falla la verificación, o manual eligiendo la versión de la imagen.

## Contenido del Wiki

1. [El pipeline](El-pipeline)
2. [Arquitectura verificada](Arquitectura-verificada)
3. [Controles de seguridad](Controles-de-seguridad)
4. [Despliegue](Despliegue)
5. [Reversión](Reversion)
6. [Cadena de suministro y desempeño (DORA)](Cadena-de-suministro-y-desempeño)
7. [Reflexión final](Reflexion-final)

## Estado actual

| Elemento | Estado |
|---|---|
| CI en cada push y Pull Request | ✅ |
| `main` protegida (ruleset `proteger-main`) | ✅ |
| Ejercicios 1 a 4: Pull Requests bloqueados | ✅ |
| Imagen en GHCR con versión y `sha-…`, firmada | ✅ |
| Tag `v1.0.1` publicado y desplegado | ✅ |
| Despliegue en el runner autohospedado en verde | ✅ |
| Reversión manual a `sha-e06a3cb` verificada | ✅ |
| Métricas DORA | ✅ |
