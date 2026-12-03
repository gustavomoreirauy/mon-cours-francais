# Mon cours de français

Sitio estático de apoyo para un curso de francés: fichas de gramática,
vocabulario y situaciones, con audio y ejercicios interactivos.

**Sitio:** https://gustavomoreirauy.github.io/mon-cours-francais/

---

## Contenido

| Sección | Páginas |
|---|---|
| **Phonétique** | `cheatsheet` · `presentation` · `analyzer` · `recognizer` |
| **Grammaire** | `être` · `avoir` · pronoms · `un/une/des` · `le/la/les` · la négation · `à/au/aux/en/chez` · `venir de` · Révisions chap. 1 · Test 1 |
| **Vocabulaire** | lexique |
| **Situations** | petit-déjeuner · raconter son week-end |

La portada ([index.html](index.html)) es el índice: cada página nueva necesita
su tarjeta ahí.

## Cómo funciona

No hay build, ni servidor, ni dependencias. Son archivos HTML sueltos que se
abren directamente en el navegador o se sirven como estáticos.

- [shared.css](shared.css) — sistema visual común (tipografías Fraunces /
  Spectral / JetBrains Mono, paleta, tarjetas, ejercicios).
- [shared.js](shared.js) — audio en francés: usa la voz nativa del sistema
  (Web Speech API) y cae a Google TTS si no hay ninguna instalada.
- Los datos de cada lección (vocabulario, ejercicios, respuestas) van **inline**
  en su propio HTML. No se cargan por fetch.

Cada página incluye además:

- links de vuelta a la portada arriba **y** abajo;
- scroll-spy en el índice lateral;
- botón **ES** con la glosa en español de consignas y explicaciones (nunca de
  las frases de ejemplo en francés);
- el contador de GoatCounter.

### Desarrollo local

```bash
python -m http.server 8000     # http://localhost:8000
```

Abrir el archivo con `file://` también funciona para casi todo; conviene el
servidor para que el audio y las fuentes se comporten como en producción.

## Agregar una página

1. Copiar la lección más parecida (las de `grammaire/` son la referencia
   estética) y reemplazar el contenido.
2. Dejar los datos inline y revisar las claves de respuesta: aceptar **todas**
   las respuestas válidas, tolerar apóstrofes rectos y curvos, y dar pista del
   sustantivo cuando el ejercicio pide reemplazarlo.
3. Agregar la tarjeta en [index.html](index.html).
4. Verificar en el navegador: links arriba y abajo, scroll-spy, botón ES,
   contador, audio.

## Archivos fuente

Los PDF y PPT originales del curso viven en `sources/`, que está en
[.gitignore](.gitignore) y **no se sube al repositorio**. Solo se publican los
HTML generados a partir de ellos. Lo mismo vale para `credentials.txt`.
