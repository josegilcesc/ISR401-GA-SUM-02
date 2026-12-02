# GA-SUM-02 / GA-EXP-01 — Exposición del Primer Corte

**Asignatura:** Ingeniería de Requerimientos (ISR-401) — 4.° Nivel  
**Proyecto Fin de Curso (PFC):** PVIA (*Plataforma de Ventas con Módulo de Recomendación basado en Inteligencia Artificial para Establecimientos de Suministros Eléctricos en Quevedo*)  
**Integrantes:**
- Gilces Carranza José Ignacio
- Rivera Suárez Jonathan Javier

## Estructura de la carpeta `/GA-SUM-02/`

- `main.tex`: Código fuente de la presentación en LaTeX Beamer.
- `referencias.bib`: Base bibliográfica en formato BibTeX (estilo IEEE).
- `main.pdf`: Presentación compilada.
- `figuras/`: Capturas de pantalla con atribución de herramienta, versión y fecha.
- `demo/`: Artefactos reales anonimizados de entrada, salida de verificación, proyecto de ReqView y video de respaldo.

## Instrucciones de compilación (Reproducibilidad)

### Requisitos y dependencias
- Distribución TeX Live 2023 o superior (o MiKTeX actualizado).
- Compilador: `pdflatex`
- Gestor bibliográfico: `biber`
- Paquetes LaTeX requeridos: `beamer`, `babel` (`spanish`), `helvet`, `tikz`, `biblatex` (`style=ieee`), `csquotes`, `booktabs`, `tabularx`, `graphicx`, `url`.

### Archivo principal y orden exacto de comandos
Desde el directorio `GA-SUM-02/`, ejecutar en secuencia:

```bash
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

El archivo resultante se genera como `main.pdf`.
