# Agentic SDD

Proyectos construidos con spec-driven development agéntico: un sistema multiagente de [Claude Code](https://code.claude.com) que convierte especificaciones ([OpenSpec](https://github.com/Fission-AI/OpenSpec)) en código, con puertas humanas y guardias que impiden que nadie se apruebe a sí mismo.

## Proyectos

| Proyecto | Qué es | Sistema de agentes |
|---|---|---|
| [BiciCampusHackathon](https://github.com/Izanobixx/BiciCampusHackathon) | App de préstamo de bicis y patinetes del campus. NTT DATA x UPV Agentic Engineering Hackathon (diciembre 2026), equipo de 5. | Completo: 8 agentes, requisitos con doble análisis independiente y reconciliación, planificación, construcción, cambios de requisitos y telemetría. |

El proyecto está enlazado como submódulo en [proyectos/](proyectos/):

```bash
git clone --recurse-submodules https://github.com/Izanobixx/Agentic-SDD.git
```

## Ideas comunes

- La spec manda. Primero spec sellada, después tests sellados y después código. El código no puede cambiar ni la spec ni los tests.
- Puertas humanas. Solo una persona sella, en su terminal (`node scripts/aprobar.mjs`). Los sellos son hashes: si algo cambia después, se detecta.
- Roles separados con guardias. Quien escribe los tests no escribe el código, quien escribe el código no toca los tests, y el revisor solo puede leer y ejecutar comprobaciones. Lo imponen hooks de Claude Code, no el prompt.
- Revisor independiente. Su veredicto queda sellado con el hash del diff revisado.
- Rutas, no contenido. Los agentes no se hablan: se pasan rutas de ficheros. Menos tokens y trazabilidad completa.
- Lo verificable lo hace código. Scripts Node sin dependencias (0 tokens); el modelo solo trabaja donde hace falta criterio.

## Autoría

- Izan Pinto Fortea ([@Izanobixx](https://github.com/Izanobixx)): arquitecto y specs en BiciCampus.
- Sergio Graciá del Cisne: coautor del sistema de agentes de BiciCampus, responsable de la construcción (agentes autor-tests y programador, comando `/construir`, skill de tests de aceptación), la parte central del sistema.
