# GA-SUM-02 / GA-EXP-01 — Exposición del Primer Corte

**Universidad:** Universidad Técnica Estatal de Quevedo (UTEQ)  
**Facultad / Carrera:** Facultad de Ciencias de la Computación — Ingeniería de Software  
**Asignatura:** Ingeniería de Requerimientos (ISR-401) — 4.° Nivel  
**Docente:** Gleiston Cicerón Guerrero Ulloa, PhD  
**Actividad:** GA-EXP-01 (GA-SUM-02) — Técnicas de elicitación y herramientas automatizadas de apoyo a la IR  
**Proyecto Fin de Curso (PFC):** **PVIA** (*Plataforma de Ventas con Módulo de Recomendación basado en Inteligencia Artificial para Establecimientos de Suministros Eléctricos en Quevedo*)  

**Integrantes del equipo:**
- Gilces Carranza José Ignacio
- Rivera Suárez Jonathan Javier

---

## 1. Estructura de la carpeta `/GA-SUM-02/`

```text
GA-SUM-02/
├── README.md                          # Documentación, reproducibilidad y declaración de uso de IA
├── main.tex                           # Código fuente de la presentación en LaTeX Beamer
├── referencias.bib                    # Base bibliográfica en formato BibTeX (estilo IEEE)
├── main.pdf                           # Presentación compilada lista para proyección
├── sga_entrega_una_pagina.tex         # Fuente LaTeX de la hoja informativa de 1 página para el SGA
├── figuras/                           # Capturas de pantalla con herramienta, versión y fecha
│   ├── captura_reqview_interfaz.png   # Interfaz StRS en ReqView Desktop v2.22.5 (02/12/2026)
│   ├── captura_gemini_extraccion.png  # Extracción preliminar en Gemini Web (02/12/2026)
│   ├── auditoria_gemini_diff.png      # Auditoría humana de salida de IA vs. actas PVIA
│   └── auditoria_reqview_rtm.png      # Trazabilidad bidireccional StRS <-> SRS en ReqView v2.22.5
└── demo/                              # Artefactos reales de la demostración en vivo y respaldo
    ├── entrada_acta_anonimizada.txt   # Fragmento real anonimizado (ACTA-ELI-CAJ-01, CAJ-02, ADM-01)
    ├── prompt_y_salida_gemini.md      # Instrucción usada, salida preliminar y tabla de verificación
    ├── proyecto_pvia.reqw             # Proyecto completo en ReqView Desktop v2.22.5 (StRS + SRS)
    ├── salida_rtm_reqview.html        # Matriz de Trazabilidad (RTM) exportada desde ReqView
    └── respaldo_demo_pvia.mp4         # Video corto de respaldo de la demostración
```

---

## 2. Instrucciones de compilación reproducible (`P2`)

### Requisitos y dependencias del sistema
- **Distribución TeX:** TeX Live 2023 o superior (o MiKTeX actualizado en Windows/Linux/macOS).
- **Compilador principal:** `pdflatex`
- **Procesador bibliográfico:** `biber` (backend de `biblatex`)
- **Archivo principal:** `main.tex`
- **Paquetes LaTeX requeridos:** `beamer`, `inputenc`, `fontenc`, `babel` (`spanish`, `es-tabla`), `helvet`, `booktabs`, `tabularx`, `array`, `graphicx`, `url`, `csquotes`, `tikz` (librerías `shapes.geometric`, `arrows.meta`, `positioning`, `fit`) y `biblatex` (`backend=biber`, `style=ieee`, `citestyle=numeric-comp`).

### Orden exacto de comandos
Clonar el repositorio, ubicarse dentro del directorio `GA-SUM-02/` y ejecutar la siguiente secuencia completa para resolver citas y referencias cruzadas:

```bash
cd GA-SUM-02
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

El resultado esperado es el archivo **`main.pdf`** sin errores de compilación, sin desbordes de margen ni referencias sin resolver (`??`).

---

## 3. Herramientas demostradas en el caso PVIA

1. **ReqView Desktop (`v2.22.5`, Build `b30dfbc7a`):** Empleada para estructurar formalmente las especificaciones bajo plantillas **ISO/IEC/IEEE 29148:2018** (`StRS` para requisitos de partes interesadas y `SRS` para requisitos de software), gestionar atributos (`Source`, `Rationale`, `Priority`, `Status`), establecer trazabilidad bidireccional (`derives from`) y exportar la Matriz de Trazabilidad (`salida_rtm_reqview.html`).
2. **Gemini Web (Google, diciembre de 2026):** Empleada como herramienta de apoyo de IA generativa en fase temprana para sintetizar fragmentos anonimizados de entrevistas (`entrada_acta_anonimizada.txt`), extraer términos locales ambiguos (*automático*, *vela*, *breaker*, *taipe*, *boquilla*) y generar requisitos candidatos sujetos a auditoría humana obligatoria.

---

## 4. Protección de Datos Personales y Ética (LOPDP)

En cumplimiento de la **Ley Orgánica de Protección de Datos Personales (LOPDP)** del Ecuador y el **Código de Ética de la ACM**:
- Todos los insumos de campo utilizados en `demo/entrada_acta_anonimizada.txt` y en las diapositivas han sido previamente **anonimizados** (identificando a las fuentes únicamente mediante códigos de rol `SH-01`, `SH-03`, `SH-04` y códigos de sesión `ACTA-ELI-*`).
- No se publican nombres reales del establecimiento, cédulas, teléfonos, correos personales, audios originales ni consentimientos firmados en este repositorio público.

---

## 5. Declaración de Uso de Inteligencia Artificial

Conforme a las normas de integridad académica de la asignatura **ISR-401**, el equipo declara el uso transparente de herramientas de inteligencia artificial durante la preparación de este material:

- **Herramienta y versión utilizada:** Gemini (Google, modelo Gemini 3 Flash Web, diciembre de 2026), empleada de forma independiente a la instancia mostrada como objeto de estudio en la demostración.
- **Propósito del uso:**
  1. Estructuración inicial de la presentación en **LaTeX Beamer** (`main.tex`), ajuste de tipografía (`helvet`) y depuración de coordenadas en los diagramas **TikZ**.
  2. Organización de la guía de pasos para configurar las plantillas ISO 29148 y la regla de trazabilidad en **ReqView Desktop v2.22.5**.
- **Lo que NO fue producido por IA:** El levantamiento de campo en el establecimiento de suministros eléctricos en Quevedo (`TA-PFC-E1`), las entrevistas y observaciones (`ACTA-ELI-*`, `OBS-01`), la ejecución real y captura de evidencias en **ReqView Desktop v2.22.5**, la auditoría de errores de la IA y la defensa oral en clase son de autoría exclusiva del equipo.
- **Verificación realizada por el equipo:**
  1. Cotejo línea por línea de cada requisito, regla de negocio (`RE-02`) y hallazgo contra las actas originales del proyecto **PVIA**, descartando la sustitución automática de productos agotados sugerida erróneamente por la IA.
  2. Verificación manual de autores, títulos, años, páginas y enlaces **DOI/ISBN** de todas las obras incluidas en `referencias.bib` bajo estilo IEEE.
  3. Compilación local desde cero verificando la integridad visual de todas las diapositivas y figuras en `main.pdf`.