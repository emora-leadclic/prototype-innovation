# WAM Innovation — Prototipo web

Prototipo navegable de la web de innovación de WAM. Dos páginas HTML standalone que se abren directamente en el navegador, sin framework ni build step.

**Live:** https://emora-leadclic.github.io/prototype-innovation/

---

## Decisiones de diseño

### Posicionamiento
"Ready now. Always ahead." — la innovación de WAM no es investigación de laboratorio: son soluciones ya desplegadas en clientes reales. El always ahead justifica que la función exista de forma continua.

### Identidad visual
| Token | Valor |
|---|---|
| Fondo | `#111111` (dark exclusivo, sin versión light) |
| Acento único | `#FF7EFF` (magenta WAM) |
| Texto principal | `#ffffff` |
| Texto secundario | `#666666` |
| Énfasis en body | `#999999` |
| Borde sutil | `#1a1a1a` / `#1e1e1e` |

**Regla de color:** un solo acento. Sin color-coding por categoría, sin otros colores.

**Tipografía:**
- Display / headings: `TiemposFine`, italic, weight 400
- Body / UI: `Inter`, weights 400 y 500

### Lo que NO va
- Sin precios
- Sin etiquetas de estudio (CRM, Data, etc.) en cabeceras ni fichas
- Sin nombres de personas
- Sin bloques de métricas corporativas ("12+ proyectos", "3 semanas")
- Sin "WAM Data Readiness" como CTA — siempre "Contáctanos"

### Estructura de páginas

**Home (`index.html`)**
1. Hero — "Ready now. Always ahead." con glow rosa y animación de entrada
2. El método — "No construimos nada sin un piloto que lo demuestre"
3. Soluciones — grid 3 columnas navegable por problema de negocio
4. CTA — "¿Quieres saber si esto encaja en tu negocio?"

**Ficha de solución (`solucion.html`)** — secuencia de persuasión fija:
1. Header — badge de madurez + título + deck + CTA inline
2. El problema — el dolor en lenguaje del cliente
3. Qué consigues — resultados, no features
4. Demostración — placeholder de vídeo/demo interactiva
5. La prueba — métrica real + narrativa de caso (solo si existe)
6. Cómo lo aterrizamos — 3 pasos: diagnóstico → piloto → despliegue
7. También para retener tu base — soluciones relacionadas
8. CTA final

---

## Secciones que deben volverse dinámicas

Estas son las partes que el equipo necesitará actualizar sin tocar código. La solución técnica (CMS, JSON, Markdown) se decidirá más adelante.

### 1. Catálogo de soluciones (prioritario)
Cada card en el grid de la home es una solución. Los campos editables son:
- `badge` — "Desplegado en cliente" | "En piloto"
- `title` — nombre de la solución
- `description` — una línea
- `category` — "Retener base" | "Crecer clientes" | "Captar" | "Operar mejor"
- `url` — enlace a la ficha de producto

**Nuevo filtro** se añade automáticamente si se crea una nueva categoría.

### 2. Fichas de solución (prioritario)
Cada solución tiene su propia ficha. Los campos editables son:
- Todos los textos del header (badge, título, deck)
- El problema: heading + body
- Qué consigues: 3 bloques (icono, nombre, descripción)
- Demostración: URL del vídeo o ruta del HTML interactivo
- La prueba: métrica (+22%), narrativa y fuente — **ocultable** si no hay caso real
- Cómo lo aterrizamos: 3 pasos (título + descripción cada uno)
- Relacionadas: 3 fichas del mismo problema de negocio

### 3. Categorías / problemas de negocio
Actualmente hay 4: Retener base · Crecer clientes · Captar · Operar mejor. Deben poder añadirse nuevas categorías y que el filtro de la home las recoja automáticamente.

### 4. Textos del método (baja frecuencia)
El bloque "El método" de la home tiene un heading y un body. Rara vez cambia, pero debería ser editable sin tocar HTML.

### 5. CTA global
La URL y el texto del botón "Contáctanos →" debe poder actualizarse desde un único sitio (actualmente aparece en header de ficha, bloque de prueba y CTA final).

---

## Estructura de ficheros

```
/
  index.html        ← Home
  solucion.html     ← Ficha de solución (plantilla: Reactivación de base)
  styles.css        ← Estilos compartidos
  fonts/
    TiemposFine-Regular.woff2
    TiemposFine-Italic.woff2
    Inter-Regular.woff2
    Inter-Medium.woff2
```

---

## Desarrollo local

```bash
open index.html
```

Sin servidor, sin dependencias. Las fuentes se sirven desde `/fonts/` con `@font-face`.
