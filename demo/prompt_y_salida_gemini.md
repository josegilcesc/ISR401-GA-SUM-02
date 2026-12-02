# Registro de Ejecución y Auditoría Humana (Gemini $\rightarrow$ ReqView)

**Artefacto de entrada:** `entrada_acta_anonimizada.txt` (PVIA — Quevedo)  
**Herramienta IA:** Gemini Web (Google, diciembre de 2026)  
**Auditores del equipo:** Gilces Carranza José Ignacio y Rivera Suárez Jonathan Javier  

---

## 1. Instrucción (*Prompt*) utilizada en Gemini

```text
Actúa como analista de Ingeniería de Requisitos bajo ISO/IEC/IEEE 29148.
A partir del siguiente fragmento anonimizado de entrevistas de un local de
suministros eléctricos en Quevedo (proyecto PVIA), extrae:
1. Un glosario breve de términos locales ambiguos mencionados.
2. Candidatos a Necesidades de Negocio (NE) y Requisitos de Software (RF/RNF),
   indicando su fuente exacta entre paréntesis.
No inventes funcionalidades que no estén respaldadas por el texto.
```

---

## 2. Salida preliminar generada por Gemini

1. **Glosario local:** *automático*, *vela*, *breaker*, *taipe*, *boquilla*.
2. **Candidatos extraídos:**
   - `RF-CAND-01`: El sistema permitirá buscar productos por código, nombre técnico y sinónimos locales (`ACTA-ELI-CAJ-01`).
   - `RF-CAND-02`: El sistema mostrará atributos técnicos (potencia en HP, tensión, dimensiones) y preguntas guía para bombas de agua (`ACTA-ELI-CAJ-01`, `CAJ-02`).
   - `RF-CAND-03`: El sistema sugerirá complementos compatibles y sustituirá automáticamente productos agotados por equivalentes en stock (`ACTA-ELI-CAJ-02`).
   - `RNF-CAND-01`: El sistema responderá búsquedas en mostrador en menos de 2 segundos para reducir la demora actual de 5–10 minutos (`ACTA-ELI-CAJ-02`).
   - `REST-CAND-01`: El sistema coexistirá con `EXT-02` sin emitir comprobantes electrónicos al SRI (`ACTA-ELI-ADM-01`).

---

## 3. Verificación y corrección humana del equipo (Auditoría)

| ID Candidato | Dictamen de auditoría | Corrección aplicada antes de pasar a ReqView |
| :--- | :--- | :--- |
| `RF-CAND-01` | **Aprobado** | Se formaliza como `RF-01` trazado a `NE-01`. |
| `RF-CAND-02` | **Aprobado** | Se integra en la ficha técnica de consulta rápida (`RF-01`). |
| `RF-CAND-03` | **CORREGIDO (Alucinación / Violación `RE-02`)** | Gemini incluyó *"sustituirá automáticamente productos agotados"*, lo cual contradice `ACTA-ELI-ADM-01` y la regla `RE-02`. Se reescribe como `RF-02`: muestra complementos con stock positivo y opción de pedido en 24–48 h, sin sustitución automática. |
| `RNF-CAND-01` | **Ajustado** | Se especifica métrica verificable: percentil 95 $\le 2,0\text{ s}$ en consulta de mostrador (`RNF-01`). |
| `REST-CAND-01` | **Aprobado como restricción** | Se vincula a `NE-03` (convivencia con `EXT-02`). |