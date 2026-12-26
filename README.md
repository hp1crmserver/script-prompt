# 🎬 Prompt Studio Audiovisual · v1.0

Generador de prompts optimizados para modelos de vídeo con IA (Sora, Veo 3, Runway Gen-3, Pika, Kling, Luma, Hailuo/MiniMax, Midjourney Video).

Diseñado para creadores, directores y equipos de marketing que producen Reels, Shorts y vídeos con IA y necesitan prompts precisos, estructurados y listos para producción.

---

## ✨ Características

### 🧠 Importación inteligente
- Pega un brief, guion, tema de investigación o descripción y la app detecta automáticamente:
  - **Idioma** (ES / EN)
  - **Género** (15 categorías)
  - **Tipo de pieza** (tutorial, ad, demo, vlog, testimonial…)
  - **Tono** y **emoción objetivo**
  - **Plataforma** y **audiencia**
  - **Estilo visual**, **música** sugerida
  - **Sujeto**, **acción**, **escenario** y **duración**
- Las sugerencias muestran un **nivel de confianza** (alta / media / baja) y puedes aplicar solo las que quieras.

### 🎛️ 12 secciones configurables
1. Proyecto & Plataforma
2. Formato & Especificaciones técnicas
3. Tipo de contenido & Género
4. Estilo visual & Color
5. Cámara & Cinematografía
6. Ritmo & Edición
7. Audio & Sonido
8. Texto en pantalla & CTA
9. Sujeto & Escena
10. Narrativa & Estructura
11. Audiencia & Tono
12. Restricciones & Extras

### 📤 3 vistas de salida
- **Prompt estructurado** — secciones numeradas, ideal para modelos que aceptan prompts largos.
- **Prompt compacto** — un solo párrafo, ideal para modelos con límite de tokens.
- **JSON** — configuración completa + prompts, para integraciones / pipelines.

### 🎨 Tema y UX
- Tema **claro / oscuro / sistema** con persistencia (`localStorage`).
- Sliders sincronizados bidireccionalmente con campos numéricos.
- **Responsive** real: móvil, tablet, escritorio.
- **Accesibilidad**: `aria-label`, `role="tab"`, `role="status"`, focus visible, `prefers-reduced-motion`.
- **Sin dependencias**: HTML + CSS + JS en un único archivo.

### 📦 Exportación
- ⧉ **Copiar** al portapapeles.
- ↓ **.TXT** con el prompt actual.
- ↓ **.JSON** con config + prompts (structured + compact).
- ↺ **Reset** a valores por defecto.

---

## 🚀 Uso

1. **Importa** un texto en el panel *"Importación inteligente"* y pulsa **Analizar texto** (o `Ctrl/⌘ + Enter`).
2. **Revisa** las sugerencias detectadas y aplica las que quieras.
3. **Completa** o ajusta manualmente las 12 secciones (los *chips* son multi-select).
4. Cambia entre las pestañas **Prompt estructurado**, **Prompt compacto** y **JSON**.
5. **Copia** o **descarga** el resultado.

> 💡 Consejo: el *negative prompt* tiene un valor por defecto útil; edítalo según tu modelo destino.

---

## 🌐 Despliegue en GitHub Pages

### Opción A · Repositorio de proyecto

```bash
git init
git add index.html README.md
git commit -m "Initial release: Prompt Studio Audiovisual v1.0"
git branch -M main
git remote add origin https://github.com/<usuario>/<repo>.git
git push -u origin main