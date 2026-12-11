# skills-de-regalo

Dos skills de agente, gratis. Sin registro, sin countdown, sin upsell.

| Skill | Qué hace |
|---|---|
| **humo-detector** | Audita promesas de marketing de IA (posts, landings, cursos, demos) y separa lo verificable del humo antes de que pagues. Puntaje normalizado y veredicto. |
| **review-doble** | Review de código en dos pasadas opuestas: una busca romperlo, la otra lo defiende. Hallazgos con línea y secuencia reproducible. |

## Instalar

Con el CLI de skills:

```bash
npx skills add fdelpinoconstanzo-ai/skills-de-regalo
```

O a mano: copia `skills/<nombre>/` a la carpeta de skills de tu agente.
En opencode:

```bash
cp -r skills/humo-detector skills/review-doble ~/.config/opencode/skills/
```

## Qué las hace distintas

Cada `SKILL.md` trae las tres cosas que casi ninguna skill de regalo incluye:

- **Criterio de éxito** — cómo saber si el resultado sirvió.
- **Qué NO hace** — límites explícitos, no letra chica.
- **Formato de salida** — para que dos personas obtengan el mismo tipo de informe.

Si la skill que te venden no trae eso, es un prompt renombrado.

## La prueba

Pásale el Humo Detector a cualquier post que prometa 600 de algo.

## Licencia

MIT. Haz lo que quieras, sin garantías.
