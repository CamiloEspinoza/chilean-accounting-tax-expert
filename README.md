# Chilean Accounting & Tax Expert

Skill para [Claude Code](https://claude.ai/code) que proporciona orientación experta en legislación tributaria chilena (LIR, IVA, Código Tributario), selección y análisis de regímenes tributarios, determinación de RLI, cumplimiento DTE, corrección monetaria, conciliación IFRS-tributaria y obligaciones ante el SII.

## Instalación

```bash
npx skills add camiloespinoza/chilean-accounting-tax-expert
```

## Qué hace este skill

- **Regímenes tributarios** — Análisis y selección entre 14A, 14D N°3 Pro Pyme General, 14D N°8 Pro Pyme Transparente y Art. 34 Renta Presunta
- **Renta Líquida Imponible (RLI)** — Determinación paso a paso según Arts. 29–33 LIR
- **Corrección monetaria** — Ajuste por inflación (Art. 41 LIR) de activos, pasivos y patrimonio tributario
- **Capital Propio Tributario (CPT)** — Cálculo, usos y conciliación
- **PPM** — Pagos provisionales mensuales, tasas, cálculo y suspensión (Art. 84 LIR)
- **Registros tributarios** — RAI, DDAN, REX, SAC, STUT — movimientos y orden de imputación
- **Gastos rechazados y Art. 21 LIR** — Tributación a nivel de empresa y propietario
- **IVA** (DL 825) — Débito/crédito fiscal, proporcionalidad, cambio de sujeto, casos especiales
- **DTE** — Documentos tributarios electrónicos, validación SII, aceptación/rechazo, RCV, CAF
- **Conciliación IFRS-tributaria** — Diferencias temporarias y permanentes, impuestos diferidos
- **Formularios SII** — F29 mensual, F22 anual, declaraciones juradas

## Qué NO hace

- Análisis IFRS puro (usar skill `ifrs-accounting-standards-advisor`)
- Asesoría legal para litigios tributarios
- Materias laborales y previsionales
- Aduanas y comercio exterior
- Patentes municipales
- Tributación internacional avanzada (precios de transferencia, convenios)

## Principios de operación

1. **Régimen primero** — Siempre identificar el régimen tributario antes de cualquier análisis
2. **Citar por artículo** — Toda afirmación normativa referencia artículos específicos
3. **Separar fuentes** — Texto legal vs. práctica administrativa SII vs. juicio profesional
4. **Especificar año tributario** — Tasas y normas transitorias cambian por periodo
5. **Alertar anti-elusión** — Señalar cuando una estructura podría gatillar la NGA (Arts. 4 bis/ter/quáter CT)

## Estructura del skill

```
chilean-accounting-tax-expert/
├── SKILL.md                                    # Instrucciones principales
├── CLAUDE.md                                   # Configuración del workspace
├── references/
│   ├── tax-regime-routing-map.md               # Árbol de decisión de regímenes
│   ├── rli-determination-framework.md          # Cálculo RLI, corrección monetaria, CPT, PPM
│   ├── iva-and-dte-reference.md                # IVA y documentos tributarios electrónicos
│   ├── ifrs-tax-bridge.md                      # Conciliación contable-tributaria
│   ├── compliance-calendar.md                  # Calendario de obligaciones y multas
│   ├── output-templates.md                     # 7 plantillas de análisis tributario
│   └── fact-pattern-question-bank.md           # Preguntas para construir el patrón de hechos
└── skills-lock.json                            # Versiones de skills instalados
```

## Formatos de respuesta

| Formato | Uso |
|---|---|
| Memo de Análisis Tributario | Análisis completo (formato por defecto) |
| Matriz Comparativa de Regímenes | Comparar opciones de régimen |
| Hoja de Trabajo RLI | Cálculo de renta líquida imponible |
| Memo de Cumplimiento DTE | Documentos tributarios electrónicos |
| Conciliación IFRS-Tributaria | Diferencias y impuestos diferidos |
| Checklist F29/F22 | Preparación de declaraciones |
| Evaluación de Riesgo Tributario | Identificación de contingencias |

## Complemento con otros skills

Este skill se complementa con **ifrs-accounting-standards-advisor** para cubrir el ciclo completo contable-tributario:

- Tratamiento contable IFRS → `ifrs-accounting-standards-advisor`
- Tratamiento tributario chileno → `chilean-accounting-tax-expert`
- Conciliación entre ambos → `chilean-accounting-tax-expert` (bridge)

## Licencia

MIT
