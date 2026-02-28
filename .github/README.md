# Pipeline CI/CD - Sistema Universitario

## Estructura del Pipeline
- **Trigger**: Push a rama main
- **Jobs**:
  - `lint`: Análisis estático del código
  - `build`: Compilación y pruebas

## Decisiones de diseño
- Los jobs corren en **paralelo** para optimizar tiempo
- El lint verifica calidad antes de permitir el merge
- Si las pruebas fallan, el pipeline se detiene con error
