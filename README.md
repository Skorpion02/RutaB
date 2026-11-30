<div align="center">

# 🛣️ RUTA B

> **EN:** Gamified driving-theory course (Spanish DGT permit B) in a single dependency-free HTML file.

### Aprende el teórico del carnet de conducir **jugando**, no leyendo.

Un curso completo del permiso B convertido en un viaje interactivo por carretera.
Sin registro, sin backend, sin dependencias. **Un solo archivo HTML.**

`18 etapas` · `153 secciones interactivas` · `111 señales dibujadas en CSS` · `0 dependencias`

</div>

---

## 🚦 ¿Qué es esto?

El temario oficial de la DGT es denso, plano y se olvida. **Ruta B** lo convierte en un
recorrido por etapas donde no lees: **tocas, adivinas, arrastras y descubres**.

Te acompaña **Vega**, tu copiloto, que te presenta cada etapa. Vas completando
paradas del camino y cada concepto que desbloqueas se guarda en tu **🎒 mochila**.
Al empezar una etapa nueva, el juego te repasa la anterior en 30 segundos.
Cuando terminas, confeti. 🎉

> Contenido basado en el **manual oficial DGT 2025 (Lectura Fácil)**.

---

## ✨ Lo que hace especial a Ruta B

| | |
|---|---|
| 🗺️ **Mapa de etapas** | 18 temas que se desbloquean uno a uno. ¿Con prisa? Un clic activa el **modo libre** y los abres todos. |
| 🎒 **Mochila de conceptos** | Cada sección superada deposita su idea clave. Consultable en cualquier momento, agrupada por etapa. |
| 🔄 **Repaso espaciado** | Cada etapa arranca recordándote lo esencial de la anterior. La memoria hace el resto. |
| 🚗 **Barra de progreso viva** | Un coche recorre la carretera del header según avanzas. Salida → Meta 🏁 |
| 🌗 **Tema claro / oscuro** | Dos paletas completas, cambio instantáneo, preferencia recordada. |
| 💾 **Progreso persistente** | `localStorage`, con *fallback* en memoria si el navegador lo bloquea. |
| 📱 **Mobile-first** | Pensado para el móvil: fichas grandes, `safe-area-inset`, hojas deslizantes desde abajo. |
| 🎨 **Señales sin imágenes** | Las 111 señales de tráfico están **dibujadas con CSS puro**. Ni un solo PNG. |

---

## 🎮 Los 7 formatos de juego

Ninguna etapa se parece a la anterior. El motor sabe renderizar siete tipos de sección:

| Tipo | Qué hace | Cómo se supera |
|:---|:---|:---|
| 💬 `chat` | Vega te habla mensaje a mensaje, como un WhatsApp | Al leer el último |
| 🔍 `explore` | Rejilla de fichas con pestañas; cada toque abre su definición | Descubriendo un mínimo de fichas |
| ⚖️ `slider` | Deslizador que reclasifica en vivo (peso, velocidad, tasa de alcohol…) | Cruzando el umbral clave |
| 🤔 `predict` | Adivina antes de saber, y luego te explican el porqué | Respondiendo todas |
| 🃏 `flips` | Cartas que giran en 3D para revelar el concepto | Girándolas todas |
| 🔗 `match` | Empareja categorías con su significado (M · N · O, tipos de vía…) | Acertando todas las filas |
| 📜 `reveal` | Línea temporal que se descubre paso a paso | Llegando al final |

Detalle bonito: en `predict` **no hay nota ni penalización**. Fallar es parte del método —
la explicación aparece igual y se recuerda mejor.

---

## 📚 Las 18 etapas

```
 1 · 🚗 Definiciones                       10 · ⏱️  Velocidad y distancias
 2 · 📄 Documentación                      11 · ↔️  Maniobras
 3 · 🧠 El estado del conductor            12 · 🚦 Normas de preferencia
 4 · 🚶 Obligaciones de conductores        13 · 📦 Transportar personas y cargas
 5 · 🛡️  Dispositivos de seguridad         14 · 🛞 Conducir de forma segura
 6 · 🔧 Elementos del vehículo             15 · ⚙️  Mecánica y mantenimiento
 7 · 💡 Sistema de luces                   16 · 🚑 Accidentes de tráfico
 8 · 🛑 Señales de circulación             17 · 🌱 Conducción preventiva y eficiente
 9 · 🛣️  La vía                            18 · 🎯 El permiso por puntos
```

---

## ▶️ Cómo se usa

```bash
git clone https://github.com/Skorpion02/RutaB.git
cd RutaB
open RutaB.html        # macOS · en Linux: xdg-open · en Windows: start
```

Eso es todo. **No hay `npm install`, ni build, ni servidor.** Doble clic al archivo.

¿Lo quieres online? Arrástralo a Netlify, súbelo a GitHub Pages o mándalo por
WhatsApp: funciona igual, incluso sin conexión (solo las tipografías vienen de Google Fonts).

---

## 🧩 Cómo está construido

Un único `RutaB.html` de ~3.700 líneas con tres capas bien separadas:

```
RutaB.html
├── <style>          Sistema de diseño con variables CSS
│                    (dos temas, señales de tráfico, animaciones)
├── <script> datos   window.RUTA_TEMAS — 18 objetos, uno por etapa.
│                    Contenido puro, cero lógica.
└── <script> engine  ~600 líneas: estado, navegación, mochila,
                     progreso y un renderer por tipo de sección.
```

La idea de fondo: **el contenido es datos, no código.** Añadir una etapa nueva
no toca el motor ni una línea.

### Estado guardado

```js
{
  doneTemas: [1, 2, 3],        // etapas completadas
  collected: ["1:2", "1:4"],   // conceptos en la mochila ("tema:sección")
  freeMode:  false,            // ¿todas las etapas desbloqueadas?
  cur:       { n: 4 }          // etapa en curso
}
```

Vive en `localStorage` bajo la clave `rutaB_v1` (el tema, en `rutaB_theme`).
Si el navegador bloquea el almacenamiento, cae a memoria y la sesión sigue funcionando.

---

## 🛠️ Añadir o editar contenido

Cada etapa es un `push` al array global. La estructura mínima:

```js
window.RUTA_TEMAS.push({
  n: 19,                        // orden en el mapa
  em: '🎓',                     // emoji de la etapa
  title: 'Mi etapa nueva',
  sections: [ /* … */ ],        // las paradas del camino
  recapExtra: [                 // conceptos extra para la mochila
    { em:'💡', html:'Algo que <b>no</b> tenía sección propia' }
  ],
  teaser: '<b>Próxima parada…</b> el gancho para seguir.'
});
```

Y una sección cualquiera lleva siempre lo mismo arriba:

```js
{
  type: 'predict',              // uno de los 7 formatos
  kicker: 'Predice y descubre', // etiqueta pequeña
  title: '🏍️ ¿Moto o ciclomotor?',
  sub: 'Texto de apoyo, admite <b>HTML</b>.',
  concept: {                    // ⬅️ esto es lo que cae en la mochila
    em: '🏍️',
    html: 'Moto: <b>>50 cc o >45 km/h</b>'
  },
  // …campos propios del tipo
  questions: [
    { em:'🛵', q:'49 cc y 45 km/h justos.', a:1,
      opts:['Motocicleta','Ciclomotor'],
      x:'Es un <b>ciclomotor</b>: no supera ninguna de las dos cifras.' }
  ]
}
```

<details>
<summary><b>Campos específicos de cada tipo</b> (desplegar)</summary>

| Tipo | Campos |
|:---|:---|
| `chat` | `msgs[]` (HTML), `startLabel`, `endLabel` |
| `explore` | `tabs[{name, items[{em\|sign, nm, t, d, k}]}]`, `minSeen` |
| `slider` | `em`, `unit`, `min`, `max`, `step`, `start`, `mustReach`, `zones[{upTo, label, tone, em}]`, `note` |
| `predict` | `questions[{em, q, opts[], a, x}]` |
| `flips` | `cards[{em, t, b}]` |
| `match` | `rows[{cat, right, wrongs[]}]`, `hint` |
| `reveal` | `cards[{em, t, d, k}]`, `revealLabel` |

**Señales de tráfico** — en lugar de `em` puedes pasar `sign:{shape, inner}`, donde
`shape` es una de: `tri`, `tri-inv`, `circle-red`, `circle-blue`, `circle-end`,
`square-blue`, `prohib`, `diamond`, `octagon`. Se dibuja sola, en ambos temas.

`tone` en las zonas del slider: `good` · `bad` · `warn` · `info`.

</details>

---

## 🧠 El método detrás

Ruta B no es un cuestionario con otra piel. Está construido sobre cuatro ideas:

1. **Predicción antes que explicación.** Adivinar primero deja un hueco en la memoria
   donde la respuesta encaja. Por eso ningún `predict` puntúa.
2. **Repaso espaciado.** Cada etapa reabre la anterior antes de empezar.
3. **Manipulación directa.** Un umbral de 750 kg se entiende mejor moviéndolo con el
   dedo que leyéndolo en una tabla.
4. **Progreso visible.** El coche avanzando, la mochila llenándose y el confeti final
   son el combustible para llegar a la etapa 18.

---

## 🤝 Contribuir

Se agradecen especialmente:

- ✏️ Correcciones de contenido frente al manual oficial de la DGT
- 🧩 Etapas nuevas o secciones que refuercen temas flojos
- ♿ Mejoras de accesibilidad (navegación por teclado, ARIA, contraste)
- 🎨 Señales de tráfico que aún falten por dibujar en CSS

Abre un issue o manda un PR. Y si tocas contenido, **cita la fuente oficial**.

---

<div align="center">

Hecho con ☕ para que aprobar el teórico deje de ser un castigo.

**¡Nos vemos en la meta! 🏁**

</div>
