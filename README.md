# Agentic SDD

Proyectos construidos con **spec-driven development agéntico**: un sistema multiagente de [Claude Code](https://code.claude.com) que convierte especificaciones ([OpenSpec](https://github.com/Fission-AI/OpenSpec)) en código, con puertas humanas y guardias que impiden que nadie se apruebe a sí mismo.

## Proyectos

| Proyecto | Qué es | Sistema de agentes |
|---|---|---|
| [BiciCampusHackathon](https://github.com/Izanobixx/BiciCampusHackathon) | App de préstamo de bicis y patinetes del campus. NTT DATA x UPV Agentic Engineering Hackathon (diciembre 2026), equipo de 5. | Completo: 8 agentes, requisitos con doble análisis independiente y reconciliación, planificación, construcción, cambios de requisitos y telemetría. |
| [asistente-productividad](https://github.com/Izanobixx/asistente-productividad) | Asistente de IA (local o nube) para estudiantes: correo, entregas de la universidad, planificación y automatizaciones. | Versión ligera derivada de la anterior: 4 agentes y 3 comandos, más **evals** para el comportamiento del LLM. |

Los dos están enlazados como submódulos en [proyectos/](proyectos/):

```bash
git clone --recurse-submodules https://github.com/Izanobixx/Agentic-SDD.git
```

## Ideas comunes

- **La spec manda.** Primero spec sellada, después tests sellados y después código. El código no puede cambiar ni la spec ni los tests.
- **Puertas humanas.** Solo una persona sella, en su terminal (`node scripts/aprobar.mjs`). Los sellos son hashes: si algo cambia después, se detecta.
- **Roles separados con guardias.** Quien escribe los tests no escribe el código, quien escribe el código no toca los tests, y el revisor solo puede leer y ejecutar comprobaciones. Lo imponen hooks de Claude Code, no el prompt.
- **Revisor independiente.** Su veredicto queda sellado con el hash del diff revisado.
- **Rutas, no contenido.** Los agentes no se hablan: se pasan rutas de ficheros. Menos tokens y trazabilidad completa.
- **Lo verificable lo hace código.** Scripts Node sin dependencias (0 tokens); el modelo solo trabaja donde hace falta criterio.

## Qué cambia entre uno y otro

| | BiciCampus | Asistente |
|---|---|---|
| Entrada | Épicas de una wiki | Peticiones escritas por el equipo |
| Requisitos | 2 analistas + reconciliador + historiador | El arquitecto lee la petición directamente |
| Producto | Sin IA (backend determinista) | Con LLM: tests para lo determinista y evals (con inyección de prompt y privacidad) para el modelo |
| Revisión de seguridad | Validación, SQL, roles | Permisos de conectores, secretos, datos personales, inyección de prompt |
| Equipo | 5 personas | 2 personas |

## Autoría

- **Izan Pinto Fortea** ([@Izanobixx](https://github.com/Izanobixx)): arquitecto y specs en BiciCampus; diseño y adaptación del sistema para el asistente.
- **Sergio Graciá del Cisne**: coautor del sistema de agentes de BiciCampus, responsable de la construcción (agentes autor-tests y programador, comando `/construir`, skill de tests de aceptación), la parte que más se ha reutilizado en el asistente.
