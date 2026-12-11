---
name: humo-detector
description: Audita promesas de marketing de IA (posts, landings, ofertas de cursos, demos) y separa lo verificable del humo antes de pagar tiempo o dinero. Úsala antes de comprar un curso, suscribirte a una comunidad, contratar una consultora "AI-first" o compartir un post con números asombrosos.
phase: evaluate
domains:
  - research
  - due-diligence
stacks:
  - any
---

# Humo Detector

**Propósito:** auditar promesas de marketing de IA y separar lo verificable del humo, antes de que pagues tiempo o dinero.

**Cuándo usarla:** antes de comprar un curso, suscribirte a una comunidad de IA, contratar una consultora "AI-first", o retuitear un post con números asombrosos.

---

## Reglas de ejecución

1. **Nunca especular.** Solo se califica lo que el material muestra. Sin evidencia no es "falso": es "no verificable".
2. **Persona ≠ producto.** Un demo impresionante puede esconder un producto frágil; un producto bueno puede venderlo alguien insoportable. El informe los evalúa en líneas separadas.
3. **Citar siempre.** Cada hallazgo apunta al fragmento textual del material. Sin cita, no hay hallazgo.
4. **Material completo primero.** Si no leíste todo, el puntaje no vale. Nada de puntuar por el titular.

## Checklist (0–2 por criterio)

Anclas de puntaje: **0** = cumple, sin señal · **1** = señal parcial o ambigua · **2** = señal clara · **N/A** = el material no toca el criterio (no suma ni resta).

### A. Evidencia

- **Números propios sin fuente** (resultados, volumen, velocidad del producto): ¿hay muestra, dataset o demo reproducible?
- **Captura como prueba única:** ¿puedes leer el prompt, el modelo y las condiciones detrás de la captura?
- **Comparación sin metodología** ("10x más que X", "mejor que Y"): ¿hay link al benchmark o a la medición?

### B. Urgencia y venta

- **Reloj de arena** ("quedan 7h", "solo hoy"): presión artificial para impedir que pienses.
- **Prueba social cultivada:** comentarios del mismo clon pidiendo "mándamelos". Revisar perfiles: ¿creados el mismo mes? ¿Sin historial?
- **Embudo revelado:** el "regalo" exige registrarse, pagar o asistir a un webinar con upsell.

### C. Contenido

- **Prompts renombrados:** el "skill / protocolo / framework" es un párrafo de instrucciones sin contexto, scripts ni criterios de verificación.
- **Conocimiento gratuito:** lo que promete enseñar está en la documentación oficial, gratis y actualizada.
- **Cero criterio de éxito:** nunca define cómo saber si el resultado funcionó.

## Puntaje

Los criterios N/A cambian el máximo, así que **nunca uses el puntaje crudo contra una tabla fija**:

```
normalizado = puntos / (2 × criterios_aplicables) × 100
```

| Normalizado | Veredicto |
|---|---|
| 0–20% | Material serio. Revisar con ojo fino igual. |
| 21–50% | Humo moderado: hay algo, pero lo están envolviendo pa' vender. |
| 51–75% | Humo puro. Correr. |
| 76–100% | Humo industrial. Denunciar el olor, no comprar nada. |

Si más de la mitad de los criterios son N/A, no puntúes: el veredicto es **"material insuficiente"**.

## Salida

1. **Veredicto y puntaje** crudo y normalizado (ej.: `7/18 = 39% · humo moderado · 2 N/A`).
2. **Persona** (qué se puede verificar de quien vende) y **Producto** (qué se puede verificar de lo que vende), por separado.
3. **Top 3 señales de humo**, cada una con cita exacta y criterio.
4. **Peticiones para limpiar el humo:** demo, metodología, criterio de éxito, fuente de los números.
5. **Pendientes:** qué no se pudo abrir o verificar y por qué.

## Ejemplo mínimo

> "🚀 +600 skills, 10x más rápido que el resto. Solo hoy. Comenta 'YO' y te las mando."

| Criterio | Pts | Por qué |
|---|---|---|
| Números sin fuente | 2 | ni muestra ni demo |
| Captura como prueba | N/A | no hay captura |
| Comparación sin metodología | 2 | "10x más rápido" sin contra qué |
| Reloj de arena | 2 | "solo hoy" |
| Prueba social | 1 | pide comentarios, pero no hay comentarios que revisar |
| Embudo revelado | 1 | comentar → DM antes de entregar |
| Prompts renombrados | N/A | desde el post no se ven las skills |
| Conocimiento gratuito | N/A | no verificable desde el post: va a pendientes |
| Criterio de éxito | 2 | nunca dice qué resultado cuenta |

`10/12 = 83% → humo industrial · 3 N/A`

## Criterio de éxito

El informe sirvió si:

- cada hallazgo tiene cita exacta del material;
- otra persona con el mismo material llega al mismo veredicto;
- las peticiones para limpiar el humo se pueden enviar tal cual a quien vende.

## Qué NO hace

- No evalúa personas ni reputación personal.
- No afirma fraude sin prueba: nombra patrones de marketing, no delitos.
- No reemplaza probar el producto tú mismo con un caso real.
- No verifica lo que no está en el material ni lo que no pudo abrir: eso va a pendientes.
