# 🤝 Guía de Contribución — FOL ↔ Lenguaje Natural

Gracias por querer mejorar esta herramienta. Este documento describe el proceso para contribuir de forma ordenada.

---

## 🧭 Antes de empezar

1. Revisa los [issues abiertos](../../issues) — quizás tu idea ya está en discusión.
2. Para funcionalidades nuevas, **abre un issue primero** y espera feedback.
3. Para bugs o correcciones pequeñas, puedes ir directo a un Pull Request.

---

## ⚙️ Configuración local

No se requiere ninguna herramienta de build:

```bash
git clone https://github.com/<tu-usuario>/fol-traductor.git
cd fol-traductor

# Abre en el navegador
open fol_traductor.html
```

Para probar las traducciones con IA necesitas una API key de Anthropic (ver README).

---

## 🌿 Convención de ramas

```
main                        ← rama estable
├── feature/<nombre>        ← nuevas funcionalidades
├── fix/<nombre>            ← corrección de bugs
├── docs/<nombre>           ← mejoras a documentación
└── refactor/<nombre>       ← refactorización sin cambio de comportamiento
```

---

## ✅ Convención de commits

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bug |
| `docs:` | Solo documentación |
| `style:` | Formato visual, sin cambio de lógica |
| `refactor:` | Reestructuración sin cambio de comportamiento |
| `prompt:` | Cambios en prompts del sistema de la API |

Ejemplos:
```
feat: agregar exportación a LaTeX
fix: corregir parseo de cuantificadores anidados
prompt: mejorar instrucción de formalización para casos de unicidad
docs: añadir ejemplos de relaciones ternarias al README
```

---

## 🧪 Checklist antes de un PR

Verifica manualmente que:

- [ ] La app carga en Chrome y Firefox sin errores de consola
- [ ] La traducción FOL → Español funciona para:
  - `∀x(H(x) → M(x))` → "Todo ser humano es mortal"
  - `¬∃x(D(x) ∧ M(x))` → "Ninguna deidad es mortal"
  - `∃x∀y R(x,y)` → frase con cuantificadores anidados
- [ ] La traducción Español → FOL funciona para:
  - "Todo estudiante aprueba" → `∀x(E(x) → A(x))`
  - "Existe un número primo par" → `∃x(P(x) ∧ Par(x))`
- [ ] El Constructor genera fórmulas correctas para las 4 combinaciones de cuantificador
- [ ] Las 4 pestañas navegan sin errores
- [ ] El análisis de la traducción se despliega correctamente

---

## 📐 Guía de estilo

- **JavaScript:** ES6+, sin transpilación, funciones con nombre descriptivo en `camelCase`
- **CSS:** Todo en variables CSS (`var(--accent)` etc.) — no hardcodear colores
- **Prompts:** Documentar cualquier cambio de prompt en el commit con prefijo `prompt:`
- **Comentarios:** En español, explicando el *por qué*, no el *qué*
- **Constantes:** `UPPER_SNAKE_CASE`

---

## 🧠 Áreas donde se necesita ayuda

| Área | Dificultad | Descripción |
|---|---|---|
| Parser sintáctico | Alta | Validar fórmulas FOL offline sin API |
| Árbol de parse | Alta | Visualizar la estructura de la fórmula como árbol |
| Exportación LaTeX | Media | Convertir `∀x(H(x)→M(x))` en `\forall x(H(x)\rightarrow M(x))` |
| Modo quiz | Media | Dado un enunciado, el usuario escribe la FOL y recibe feedback |
| i18n | Baja | Interfaz en inglés y portugués |
| Historial | Baja | Guardar últimas N traducciones en localStorage |

---

## 📄 Licencia

Al contribuir aceptas que tu código será publicado bajo la [licencia MIT](LICENSE) del proyecto.
