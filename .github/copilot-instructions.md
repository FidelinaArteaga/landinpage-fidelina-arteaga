<!-- Instrucciones concisas para agentes de IA que contribuyan con esta web estática -->
# Copilot Instructions — Sitio Estático "Fidelina Arteaga"

## Propósito
Sitio web estático personal de Fidelina Arteaga (desarrolladora web, migrante venezolana). HTML/CSS/JS puro, sin build system ni dependencias Node.

## Arquitectura
```
index.html          → página principal (hero + foto + descripción)
about.html          → página "Mi Historia" (biografía + galería de fotos)
styles.css          → estilos globales (grid/flex responsivos)
index.js            → placeholder vacío (línea 1: `let barnav = "nome";` — limpiar)
asses/              → imágenes (nota: nombre es "asses", no "assets")
```

## Componentes CSS clave
- `.nav` — header con `grid: 2 cols` en desktop, centrado + enlaces flexibles
- `.photo-container` → imagen centrada + texto descriptivo (50% ancho en desktop)
- `.about-wrapper` → grid 2-col: texto izq + fotos derecha (responsivo a 1-col en <760px)
- `.about-photos` → grid 2-col con `.photo-card` (sombra, padding, `border-radius: 8px`)
- `.site-footer` → grid 2-col de enlaces sociales, fondo `#252526`, hover verde oscuro (`#006400`)

Todos los componentes son **100% responsive** con breakpoint principal en `760px`.

## Navegación inconsistente (⚠️ crítico)
Ambas páginas (`index.html`, `about.html`) tienen enlaces a `projects.html` y `contact.html` **que no existen**. 
**Acción recomendada**: crear ambas páginas (copiar `about.html` como plantilla) O eliminar enlaces si no se planea desarrollarlas.

## Patrones de código
- **HTML**: `<div nav class="nav">` (nota: atributo incorrecto `nav`, debería ser `class="nav"` solamente)
- **Imágenes**: siempre en `asses/`, rutas relativas (ej: `src="asses/Fidelina.png"`)
- **Clases reutilizables**: `.photo-title`, `.caption`, `.col a` (footer links)
- **Sin dependencias JS**: `index.js` está vacío; evitar agregar complejidad sin necesidad

## Flujo de trabajo

### Servir localmente
```bash
npx http-server . -p 3000        # opción 1: Node
python -m http.server 3000       # opción 2: Python
# o simplemente abrir index.html en el navegador
```

### Editar
1. Cambios HTML/CSS → guardar y refrescar navegador (no requiere build)
2. Si agregas JS interactivo → limpiar `index.js` primero (eliminar `let barnav = "nome";`)
3. Nuevas páginas → copiar estructura de `about.html`, actualizar navegación en TODAS las páginas

## Prioridades detectadas
1. **Páginas faltantes**: crear `projects.html` y `contact.html` O quitar del menú
2. **Limpiar `index.js`**: está vacío, la línea de `barnav` no tiene propósito
3. **Revisar footer**: links de contacto (`tel:`, `mailto:`) tienen placeholders genéricos
4. **Considerar renombrar `asses/`**: probablemente typo por `assets/` (revisar intención con owner)

## Convenciones clave
- ✅ CSS global en `styles.css` (sin inline styles ni `<style>`)
- ✅ Nombres de clases semánticas (`.photo-card`, `.about-wrapper`, etc.)
- ✅ Padding/gap consistentes: `1rem`, `1.5rem`, `2rem`
- ✅ Colores fijos: texto `#222` / `#444`, hover verde `#006400`, footer fondo `#252526`
- ✅ Tipografía: `Arial, Helvetica, sans-serif` en todas las páginas
