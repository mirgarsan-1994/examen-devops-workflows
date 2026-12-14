# examen-devops-workflows

Workflow reutilizable de CI para aplicaciones Java/Maven con Docker:
compilar, tests, análisis SAST (CodeQL), construir imagen y publicar en GitHub Packages (ghcr.io).

Uso desde otro repositorio:

```yaml
jobs:
  ci:
    uses: mirgarsan-1994/examen-devops-workflows/.github/workflows/ci-java-docker.yml@main
```

Requisitos del repositorio que lo llama: `pom.xml` y `Dockerfile` en la raíz, y permisos
`contents: read`, `actions: read`, `security-events: write` y `packages: write`.
Este repositorio debe ser público (o dar acceso explícito al otro repositorio).
