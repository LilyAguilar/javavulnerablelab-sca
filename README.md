# JavaVulnerableLab SCA

Laboratorio académico de análisis de composición de software (SCA) sobre JavaVulnerableLab, una aplicación web Java con dependencias vulnerables usadas para el ejercicio.

## Informe del laboratorio

[Informe final en PDF](docs/reporte.pdf)

El informe reúne los resultados del análisis local, las capturas de GitHub Actions y Code scanning, y la verificación de la corrección de Log4Shell al actualizar Log4j.

## Herramientas

- **OWASP Dependency-Check** analiza las dependencias y genera los reportes del escaneo.
- **CycloneDX** genera el inventario de componentes (SBOM) que se analiza en **Dependency-Track**.
- **DefectDojo** importa el reporte XML de Dependency-Check para revisar y comparar los hallazgos.
- **GitHub Actions** ejecuta el [workflow de SCA](.github/workflows/sca-dependency-check.yml), publica los resultados en **Code scanning** y guarda los reportes y el SBOM como artefactos.

Proyecto base: [JavaVulnerableLab](https://github.com/CSPF-Founder/JavaVulnerableLab). Consulta la [licencia](LICENSE).
