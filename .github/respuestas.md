# Respuestas a preguntas conceptuales

## ¿Qué pasaría si las pruebas fallan?
- El pipeline marcaría error en el paso "Ejecutar pruebas"
- El job "build" fallaría
- Dependiendo de la configuración, se podría:
  - Enviar notificaciones al equipo
  - Bloquear el merge a main
  - Detener despliegues automáticos

## ¿El job de lint debería correr antes o después?
**Antes**, porque:
1. Detecta errores de sintaxis temprano
2. Ahorra recursos al no compilar código con problemas
3. Mantiene estándares de calidad desde el inicio

## ¿Deberían correr en paralelo o secuencial?
En este caso, **paralelo** porque:
- Son tareas independientes
- El lint no necesita el resultado del build
- Se optimiza el tiempo total del pipeline
