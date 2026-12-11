---
name: review-doble
description: Revisa código en dos pasadas opuestas —una que busca romperlo y otra que lo defiende— antes de mergear o subir a producción. Úsala antes de un deploy, al revisar un PR propio o ajeno, o cuando el código "funciona en mi máquina" pero nadie sabe por qué.
phase: verify
domains:
  - code-review
stacks:
  - any
---

# Review Doble

**Propósito:** revisar código en dos pasadas opuestas antes de considerarlo terminado. Inspirada en review de producción real, no en review de tutorial.

**Cuándo usarla:** antes de mergear, antes de subir a producción, o cuando el código "funciona en mi máquina" pero nadie sabe por qué.

---

## Reglas de ejecución

1. **Dos pasadas, artefactos separados.** La pasada 1 se escribe completa y se congela antes de empezar la 2. No se edita después: si la pasada 2 descubre algo, se agrega a la 2, no se reescribe la 1.
2. **Sin secuencia no hay hallazgo.** Cada hallazgo trae `archivo:línea` y la secuencia `entrada → estado → resultado`. Si no puedes construirla, va a **sospechas no confirmadas** y no cuenta como bloqueante.
3. **Reproducir antes de reportar.** Cuando sea posible, correr el caso, el test o el comando. Un bug plausible sin reproducir es una hipótesis: se etiqueta como tal.
4. **Prioridad por categoría:** (1) pérdida o corrupción de datos, (2) seguridad, (3) condiciones de carrera, (4) bugs funcionales, (5) mantenibilidad. El estilo solo entra si afecta corrección o mantenimiento.
5. **Alcance declarado.** Qué archivos o diff se revisan y qué queda fuera. Sin alcance, el "listo" no significa nada.

## Pasada 1 — Atacante

Interrogar el código como alguien que quiere romperlo:

- **Concurrencia:** ¿dos llamadas simultáneas pueden corromper estado? ¿locks, idempotencia, reintentos, doble envío del mismo request o mensaje?
- **Límites:** ¿qué pasa con 0 elementos? ¿con 1? ¿con 10 millones? ¿strings vacíos, null, unicode, negativos, fechas de borde (cambio de mes, DST, año bisiesto)?
- **Entrada hostil:** ¿inyección (SQL, shell, path traversal), payloads gigantes, tipos incorrectos, claves de API en logs?
- **Fallos externos:** ¿qué pasa si la red cae a mitad de operación? ¿el tercero devuelve 500 o cambia el formato? ¿existe timeout?
- **Estado residual:** si el proceso muere a la mitad, ¿el sistema queda consistente o a medias?

## Pasada 2 — Constructor

Interrogar el código como alguien que tendrá que mantenerlo:

- **Un solo camino:** ¿la misma regla de negocio vive en un lugar o está repetida en tres?
- **Nombres:** ¿el nombre de cada función o variable dice lo que hace sin leer el cuerpo?
- **Fail-fast:** ¿los errores se detectan en el borde o se propagan en silencio hasta producción?
- **Borrar a prueba:** ¿alguna parte se puede eliminar sin romper nada? (código muerto = deuda)
- **Prueba del recambio:** ¿un dev nuevo entiende esto sin abrir quien lo llama ni preguntar?

## Salida

Tabla única, ordenada por categoría (no por severidad):

| Severidad | Archivo:línea | Categoría | Secuencia que lo dispara | Fix mínimo |
|---|---|---|---|---|

**Severidad:**
- **Bloqueante** — puede perder o corromper datos, abrir un agujero de seguridad, o romper producción con una entrada realista.
- **Mayor** — falla en un caso no trivial o difícil de detectar.
- **Menor** — mantenibilidad, sin riesgo inmediato.

Además:

1. Si hay condiciones de carrera, describir el intercalado exacto (paso A del hilo 1, paso B del hilo 2).
2. Sección **sospechas no confirmadas**: lo que no se pudo reproducir, con qué faltaría para confirmarlo.
3. **Veredicto:** listo pa' merge / listo con fixes / volver a diseñar.
4. Si no hay hallazgos, decirlo explícito ("revisado sin hallazgos") y declarar qué se revisó y qué no.

## Ejemplo de hallazgo

```
Bloqueante | api/orders.ts:88 | carrera
Secuencia: dos POST /orders del mismo carrito leen stock=1, ambos pasan el chequeo,
ambos insertan y descuentan → stock=-1 y dos cargos.
Fix mínimo: UPDATE ... WHERE stock >= qty y verificar filas afectadas; reintentar si 0.
```

## Criterio de éxito

La review sirvió si:

- cada hallazgo bloqueante se reproduce con su secuencia;
- el fix mínimo lo elimina sin romper otra cosa;
- el alcance deja claro qué se revisó y qué quedó fuera.

## Qué NO hace

- No reescribe todo el código: propone el fix mínimo por hallazgo.
- No discute estilo si no afecta corrección o mantenimiento.
- No aprueba por falta de hallazgos: si no encontró nada, se revisa una segunda vez con más malicia; si sigue sin hallazgos, se declara "revisado sin hallazgos" con el alcance.
