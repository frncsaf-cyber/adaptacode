# AdaptaCode (beta)

Prototipo funcional de una plataforma web para aprender programación en **JavaScript** con ruta adaptativa y tutor por reglas. Proyecto de tesis.

- **Versión:** 0.9.0-beta (prototipo del lado del cliente)
- **Stack:** HTML + CSS + JavaScript puro (sin frameworks, sin backend)
- **Persistencia:** `localStorage` del navegador (clave `adaptacode_v1`)

## Qué incluye

- **Ruta de 6 temas:** Variables y operadores, Condicionales, Ciclos while, Ciclos for, Arreglos, Funciones (18 ejercicios, 3 por tema).
- **Ejercicios reales:** editor de código + ejecución en el navegador (Web Worker, límite 2 s) + validación automática por casos de prueba.
- **Tutor por reglas:** diagnostica errores comunes y da pistas en 3 niveles (no entrega la solución completa).
- **Motor adaptativo:** desbloqueo por tema; repaso si la precisión reciente cae (<50% en últimos 5 intentos, mín. 4); sube dificultad si va bien (≥85%, mín. 3); XP/nivel/racha.
- **Roles:** estudiante (inicio, ruta, ejercicio, progreso) y docente (métricas de grupo, alertas, mapa de calor).
- **Documentación:** ver `Documentacion_AdaptaCode.md` y `Avance_AdaptaCode_explicacion.pdf`.

## Cómo ejecutarlo

1. Abre `AdaptaCode_beta.html` en un navegador moderno (doble clic).
2. Inicia sesión con una cuenta demo o crea una cuenta.

### Cuentas demo

| Rol | Correo | Contraseña |
|---|---|---|
| Estudiante | `alumno@demo.mx` | `demo123` |
| Docente | `docente@demo.mx` | `demo123` |

> El registro/contraseñas son simulados (hash simple en `localStorage`, sin seguridad real).

## Estado actual y limitaciones

- Prototipo **solo cliente**: no hay servidor, base de datos ni JWT real.
- Los ejercicios están en **JavaScript** (Java no se ejecuta en el navegador).
- El tutor funciona con **reglas**, no con un modelo de IA generativa.
- El panel docente muestra alumnos del mismo navegador + datos demo.

## Siguientes pasos (plan)

1. Backend (Spring Boot + MySQL): mover usuarios/historial e implementar auth con JWT.
2. Conectar un modelo de lenguaje al tutor (manteniendo la regla de pistas, no solución completa).
3. Ampliar banco de ejercicios y decidir JS en navegador vs. Java ejecutado en servidor.
4. Recuperación de contraseña y reportes exportables para el docente.
5. Pruebas de usabilidad/accesibilidad con piloto y ajuste de umbrales con datos reales.

## Estructura del repo

- `AdaptaCode_beta.html` — prototipo (app completa en un solo archivo)
- `Documentacion_AdaptaCode.md` — documentación funcional/técnica
- `Avance_AdaptaCode_explicacion.pdf` — explicación del avance
- `capturas_adaptacode/` — capturas de pantalla del prototipo
- `docs/arquitectura.md` — arquitectura del sistema completo, tutor híbrido y diagrama ER
- `docs/schema.sql` — esquema de base de datos en MySQL 8
- `docs/seed.sql` — datos semilla en MySQL (usuarios demo, curso y 18 ejercicios)
- `docs/api-contract.md` — contrato de API REST (`/api/v1`)
- `backend/` — API REST en Spring Boot 3 + MySQL 8 + Flyway + JWT + Tutor Híbrido
