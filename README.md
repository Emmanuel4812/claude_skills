# claude_skills

Colección personal de skills para Claude (Claude Code / claude.ai). Cada skill vive en su propia carpeta con un `SKILL.md` que define su nombre, descripción y comportamiento.

## Skills disponibles

| Skill | Descripción |
|---|---|
| [seedance-director](seedance-director/SKILL.md) | Convierte a Claude en un director de cine + prompt engineer para el modelo de video Seedance 2.0 de ByteDance. Toma una idea de escena (en español o inglés) y la transforma en un prompt estructurado listo para producción: cámara, sujeto, acción, entorno, iluminación y estilo, con segmentación por timestamps y prompts negativos. |

## Instalación

Para usar un skill en Claude Code, copia su carpeta a tu directorio de skills:

- **Por proyecto:** `.claude/skills/<nombre-del-skill>/SKILL.md`
- **Global (todos los proyectos):** `~/.claude/skills/<nombre-del-skill>/SKILL.md`

El skill se activa automáticamente cuando la conversación coincide con su descripción, o manualmente con `/<nombre-del-skill>`.

## Estructura

```
claude_skills/
├── README.md
└── seedance-director/
    └── SKILL.md
```
