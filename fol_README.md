# 🔣 FOL ↔ Lenguaje Natural

> Traductor bidireccional entre fórmulas de **Lógica de Primer Orden (FOL)** y español, asistido por IA. Sin dependencias, sin servidor — un único archivo HTML.

![HTML](https://img.shields.io/badge/HTML-5-orange?style=flat-square&logo=html5)
![CSS](https://img.shields.io/badge/CSS-3-blue?style=flat-square&logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?style=flat-square&logo=javascript)
![Claude API](https://img.shields.io/badge/Claude-Sonnet_4-8B5CF6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square)

---

## ✨ Características

| Pestaña | Descripción |
|---|---|
| **⇄ Traducir** | Motor bidireccional FOL → Español y Español → FOL con análisis estructurado generado por IA |
| **§ Referencia** | Cuantificadores, conectivos, patrones fundamentales y leyes de dualidad (De Morgan cuantificacional) |
| **⊞ Ejemplos** | Biblioteca de 20+ fórmulas clásicas en 5 categorías: silogismos, relaciones, matemáticas, filosofía |
| **∴ Constructor** | Generador guiado de fórmulas FOL en 4 pasos con envío directo al traductor |

---

## 🚀 Uso

```bash
# Clona el repositorio
git clone https://github.com/<tu-usuario>/fol-traductor.git
cd fol-traductor

# Abre directamente en el navegador
open fol_traductor.html        # macOS
xdg-open fol_traductor.html    # Linux
start fol_traductor.html       # Windows
```

> **Nota:** La pestaña *Traducir* consume la API de Claude (Anthropic). La app funciona sin API key cuando se sirve desde claude.ai. Para uso independiente, se requiere configurar una API key — ver [Configuración de API key](#-configuración-de-api-key).

---

## 🔣 Sintaxis Soportada

El traductor reconoce tanto notación Unicode como ASCII:

| Conector | Unicode | ASCII |
|---|---|---|
| Universal | `∀x` | `Ax` |
| Existencial | `∃x` | `Ex` |
| Negación | `¬P` | `!P` · `~P` |
| Conjunción | `P ∧ Q` | `P & Q` · `P && Q` |
| Disyunción | `P ∨ Q` | `P \| Q` |
| Condicional | `P → Q` | `P -> Q` |
| Bicondicional | `P ↔ Q` | `P <-> Q` |
| Igualdad | `x = y` | `x = y` |

**Predicados:** mayúscula inicial, aridad libre — `P(x)`, `R(x,y)`, `Human(x)`.  
**Variables:** letras minúsculas `x, y, z, w`.  
**Constantes:** letras minúsculas aisladas `a, b, s` (e.g., `H(s)` para "Sócrates es humano").

---

## 📐 Patrones de Traducción Implementados

```
∀x(F(x) → G(x))          ⟺   "Todo F es G"
∃x(F(x) ∧ G(x))          ⟺   "Algún F es G"  /  "Existe un F que es G"
¬∃x(F(x) ∧ G(x))         ⟺   "Ningún F es G"
¬∀x F(x)                 ⟺   "No todo individuo es F"
∀x∀y(R(x,y) → R(y,x))   ⟺   "R es simétrica"
∀x R(x,x)                ⟺   "R es reflexiva"
∃x∀y R(x,y)              ⟺   "Hay un x que R con todos"
∃!x P(x)                 ⟺   "Existe exactamente un individuo con P"
```

---

## 🗂 Estructura del Proyecto

```
fol-traductor/
├── fol_traductor.html    # Aplicación completa (autocontenida)
├── README.md             # Este archivo
├── LICENSE               # Licencia MIT
└── CONTRIBUTING.md       # Guía de contribución
```

---

## 🔑 Configuración de API Key

La app usa la API de Anthropic (Claude Sonnet 4) para las traducciones. Si deseas ejecutarla fuera de claude.ai:

1. Obtén tu API key en [console.anthropic.com](https://console.anthropic.com)
2. En `fol_traductor.html`, localiza la función `translate()` y agrega tu key en los headers:

```javascript
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'sk-ant-XXXXXXXX',   // ← agrega aquí
  'anthropic-version': '2023-06-01'
},
```

> ⚠️ Para producción, nunca expongas tu API key en el frontend. Usa un proxy backend o variables de entorno.

---

## 🧩 Arquitectura

La app es intencionalmente simple: un solo archivo HTML con tres secciones.

### Sistema de Prompts

El comportamiento del traductor está definido por dos prompts del sistema:

**FOL → Español:**
```
Eres un experto en lógica de primer orden. Traduce la fórmula FOL al español 
académico fluido. Responde en JSON: { "traduccion": "...", "analisis": "..." }
```

**Español → FOL:**
```
Formaliza el enunciado en español como fórmula FOL. Usa predicados con 
mayúscula inicial y variables con minúsculas. Responde en JSON.
```

### Constructor Guiado

El constructor genera fórmulas mediante composición de 4 parámetros:

```javascript
formula = `${quantifier}${var}(${domain}(${var}) ${connective} ${neg}${property}(${var}))`
// Ejemplo: ∀x(H(x) → M(x))
```

---

## 🤝 Contribuir

Lee [CONTRIBUTING.md](CONTRIBUTING.md) antes de abrir un PR.

```bash
git checkout -b feature/mi-mejora
git commit -m "feat: descripción"
git push origin feature/mi-mejora
# → Abre Pull Request
```

### Ideas de mejoras abiertas

- [ ] Soporte para igualdad y funciones: `f(x)`, `x = y`
- [ ] Árbol de parse visual de la fórmula
- [ ] Exportación a LaTeX (`\forall x`, `\exists x`, etc.)
- [ ] Modo quiz: dado un enunciado, adivina la fórmula
- [ ] Historial de traducciones (localStorage)
- [ ] Soporte inglés / portugués
- [ ] Validador sintáctico offline (sin API)

---

## 📄 Licencia

MIT — ver [LICENSE](LICENSE).

---

## 👤 Autor

**José David García Cruz**  
Filósofo y lógico — Universidad del Valle de Puebla (UVP)  
ORCiD: [0000-0001-8331-0589](https://orcid.org/0000-0001-8331-0589)

---

*Construido sobre lógica aristotélica, sintaxis de Frege y neuronas artificiales.*
