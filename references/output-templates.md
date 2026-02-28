# Output Templates

Use this reference when drafting deliverables. These 7 templates are specific to Chilean tax and accounting analysis. They complement (do not duplicate) the templates in the ifrs-accounting-standards-advisor skill.

## Table of Contents

1. Chilean Tax Analysis Memo (default)
2. Tax Regime Comparison Matrix
3. RLI Worksheet
4. DTE Compliance Memo
5. IFRS-Tax Bridge Reconciliation
6. F29/F22 Preparation Checklist
7. Tax Risk Assessment

---

## 1) Chilean Tax Analysis Memo (default)

This is the default output format. Use it for any general Chilean tax analysis.

```
# CHILEAN TAX ANALYSIS MEMO

## 1. Tax Issue
[Specific tax question in 1-2 sentences]

## 2. Tax Context
- **Entity type**: [SpA / SA / SRL / EIRL / Individual / other]
- **Tax regime**: [14A / 14D N°3 / 14D N°8 / Art. 34 / To be determined]
- **Tax year**: AT [XXXX] (commercial year AC [XXXX])
- **Economic activity**: [description]
- **Accounting basis**: [Full IFRS / SME IFRS / Tax basis]

## 3. Facts
[List only the facts provided by the user — without interpretation]
1. ...
2. ...

## 4. Assumptions
[List assumptions adopted for the analysis — each one could change the conclusion]
1. ...
2. ...

## 5. Applicable Legislation
| Source | Article | Relevance |
|---|---|---|
| LIR (Income Tax Law) | Art. XX | [Brief description] |
| DL 825 (VAT Law) | Art. XX | [Brief description] |
| CT (Tax Code) | Art. XX | [Brief description] |
| Circular SII (SII Circular) N° XX | — | [Only if known with certainty] |

## 6. Analysis
[Follow the core workflow sequence: Regime → Revenue → Costs → Expenses → Monetary Correction → Calculation → Registries → VAT → DTE → IFRS Bridge → Compliance. Omit sections that are not relevant.]

### 6.1 Tax Regime
[Confirm regime, verify requirements, note implications]

### 6.2 Revenue (Art. 29)
[Classification and recognition timing]

### 6.3 Costs (Art. 30)
[If applicable]

### 6.4 Expenses (Art. 31)
[Deductibility analysis — verify 4 requirements + specific sub-items]

### 6.5 Monetary Correction — Corrección Monetaria (Art. 41)
[If applicable to the regime]

### 6.6 RLI and IDPC Calculation
[If applicable — show calculation]

### 6.7 Tax Registries
[Effect on RAI, DDAN, REX, SAC — if applicable]

### 6.8 VAT — IVA
[If the transaction has VAT implications]

### 6.9 DTE (Electronic Tax Documents — Documentos Tributarios Electrónicos)
[If tax documentation is involved]

### 6.10 IFRS-Tax Bridge
[If the taxpayer maintains IFRS accounting — identify differences]

## 7. Conclusion
- **Recommended tax position**: [Concrete conclusion with legal basis]
- **Confidence**: [High / Moderate / Preliminary] — [Brief justification]
- **Caveats**: [Limitations of the analysis]

## 8. Compliance Obligations
[Forms, sworn statements — Declaraciones Juradas (DJ), and deadlines relevant to this transaction/position]
- [ ] ...
- [ ] ...

## 9. Pending Information
[Data that, if obtained, could change the conclusion]
1. ...
2. ...

## 10. Identified Risks
| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| [Description] | High/Medium/Low | [Amount or effect] | [Recommended action] |
```

---

## 2) Tax Regime Comparison Matrix

Use when evaluating which tax regime is optimal for a specific taxpayer.

```
# TAX REGIME COMPARISON MATRIX

## Taxpayer Data
- **Entity**: [name and type]
- **Activity**: [description]
- **Average revenue (3 years)**: [UF]
- **Owners**: [list with %, type, estimated marginal IGC (Global Complementary Tax) rates]
- **Distribution policy**: [retains / distributes / mixed]
- **Analysis year**: AT [XXXX]

## Eligibility

| Requirement | 14A | 14D N°3 | 14D N°8 | Art. 34 |
|---|---|---|---|---|
| Revenue ≤ 75,000 UF | N/A | [✓/✗] | [✓/✗] | N/A |
| Owners are natural persons only | N/A | N/A | [✓/✗] | [✓/✗] |
| Eligible activity under Art. 34 | N/A | N/A | N/A | [✓/✗] |
| Art. 20 N°1-N°2 income ≤ 35% | N/A | [✓/✗] | [✓/✗] | N/A |
| Legal entities with ≤ 50% ownership | N/A | [✓/✗] | N/A | N/A |
| **ELIGIBLE** | **Yes** | **[Yes/No]** | **[Yes/No]** | **[Yes/No]** |

## Quantitative Comparison

| Item | 14A | 14D N°3 | 14D N°8 | Art. 34 |
|---|---|---|---|---|
| Gross revenue | $ | $ | $ | N/A |
| (-) Costs | $ | $ | $ | N/A |
| (-) Expenses | $ | $ | $ | N/A |
| (-) Depreciation | $ (normal/accelerated) | $ (immediate) | $ (immediate) | N/A |
| (+/-) Monetary Correction (CM) | $ | $/0 | 0 | N/A |
| = RLI / Taxable base | $ | $ | $ | $ (presumptive) |
| IDPC (First Category Tax) (27% / 25%) | $ | $ | $ (allocated) | N/A |
| Credit to owners | 65% = $ | 100% = $ | 100% = $ | N/A |
| IGC (Global Complementary Tax) — owners | $ | $ | $ | $ |
| **Total burden — entity + owners** | **$** | **$** | **$** | **$** |

## Qualitative Comparison

| Factor | 14A | 14D N°3 | 14D N°8 | Art. 34 |
|---|---|---|---|---|
| Administrative complexity | High | Medium | Low | Very low |
| Flexibility for profit retention | High | High | Low | Low |
| Cash flow effect (PPM) | Higher | Lower | Lower | None |
| Risk of exit due to growth | None | Medium | Medium | High |

## Recommendation
- **Recommended regime**: [...]
- **Primary reason**: [...]
- **Risks**: [...]
- **Confidence**: [High / Moderate / Preliminary]
```

---

## 3) RLI Worksheet

Use for detailed step-by-step RLI (Renta Líquida Imponible — Taxable Net Income) calculation.

```
# WORKSHEET — RLI DETERMINATION

## Taxpayer: [name]
## Regime: [14A / 14D N°3 / 14D N°8]
## Commercial year: AC [XXXX] | Tax year: AT [XXXX]

### A. Gross Revenue (Art. 29)
| Item | Amount $ |
|---|---|
| Operating revenue | |
| Other revenue | |
| Inflation adjustments received | |
| Favorable exchange rate differences | |
| **Total gross revenue** | **$** |

### B. Direct Costs (Art. 30)
| Item | Amount $ |
|---|---|
| Cost of goods sold | |
| Cost of services rendered | |
| **Total direct costs** | **$** |

### C. Gross Income (A - B)
| **Gross income** | **$** |

### D. Necessary Expenses (Art. 31)
| Art. 31 N° | Item | Amount $ | Requirements verified |
|---|---|---|---|
| General | [Description] | $ | ✓ Necessary / ✓ Not a cost / ✓ Paid or accrued / ✓ Documented |
| N°1 | Interest | $ | [Verify productive purpose] |
| N°3 | Depreciation | $ | [Normal/Accelerated/Immediate] |
| N°4 | Bad debts | $ | [Verify exhaustion of collection efforts] |
| N°6 | Remuneration | $ | [Verify reasonableness] |
| N°7 | Donations | $ | [Verify limits] |
| N°9 | Goodwill amortization | $ | [Maximum 10-year period] |
| Other | [Description] | $ | |
| **Total expenses Art. 31** | | **$** | |

### E. Net Income (C - D)
| **Net income** | **$** |

### F. Add-backs and Deductions (Art. 33)
| Item | Add-back $ | Deduction $ |
|---|---|---|
| Rejected expenses | $ | |
| Disallowed remuneration | $ | |
| Owner withdrawals | $ | |
| Dividends/withdrawals from other companies | | $ |
| IDPC-exempt income | | $ |
| Non-taxable income included | | $ |
| **Total add-backs** | **$** | |
| **Total deductions** | | **$** |

### G. Monetary Correction — Corrección Monetaria (Art. 41) — Only if applicable
| Item | Charge (expense) $ | Credit (income) $ |
|---|---|---|
| Adjustment of fixed assets | $ | |
| Adjustment of inventories | $ | |
| Adjustment of net equity | | $ |
| Other monetary correction adjustments | $ | $ |
| **Net monetary correction result** | **$** or | **$** |

### H. Taxable Net Income — Renta Líquida Imponible (RLI)
| Net income (E) | $ |
| + Add-backs (F) | $ |
| - Deductions (F) | ($) |
| +/- Net monetary correction (G) | $ |
| **= RLI** | **$** |

### I. First Category Tax — Impuesto de Primera Categoría (IDPC)
| RLI | $ |
| × IDPC rate ([27% / 25%]) | |
| = Gross IDPC | $ |
| - PPM (monthly provisional payments) paid | ($) |
| - SENCE credit | ($) |
| - Other credits | ($) |
| **= IDPC payable / (credit balance)** | **$** |

### J. Tax Registries (movement during the period)
| Registry | Opening balance | Additions + | Reductions - | Closing balance |
|---|---|---|---|---|
| RAI | $ | $ | ($) | $ |
| DDAN | $ | $ | ($) | $ |
| REX | $ | $ | ($) | $ |
| SAC | $ | $ | ($) | $ |
```

---

## 4) DTE Compliance Memo

Use when analyzing electronic tax document requirements for a transaction.

```
# DTE COMPLIANCE MEMO

## Transaction
[Description of the operation]

## Required DTE Type
| Field | Value |
|---|---|
| DTE code | [33/34/39/41/46/52/56/61/110/111/112] |
| Type | [Full document name] |
| Justification | [Why this type and not another] |

## Mandatory Fields
- [ ] Issuer RUT (tax identification number)
- [ ] Issuer legal name
- [ ] Issuer address
- [ ] Issuer business line
- [ ] Recipient RUT
- [ ] Recipient legal name
- [ ] Issue date
- [ ] Detail of goods/services (description, quantity, unit price, amount)
- [ ] Net amount
- [ ] IVA (VAT) (19%) — if applicable
- [ ] Total amount
- [ ] [Other fields specific to the DTE type]

## Timing
| Event | Deadline | Legal reference |
|---|---|---|
| DTE issuance | [When it must be issued] | [Art./Res.] |
| Submission to SII (Chilean Tax Authority) | [Simultaneous / within X days] | |
| Delivery to recipient | [Deadline] | |
| Recipient acknowledgment of receipt | 8 calendar days | Ley 19.983 |

## SII Validation
- [ ] Valid CAF (Folios Authorization Certificate — Código de Autorización de Folios) for the document type
- [ ] Available folios within the authorized range
- [ ] Valid electronic signature
- [ ] XML format compliant with SII schema

## Tax Effects
| Effect | Issuer | Recipient |
|---|---|---|
| Tax debit/credit | [Tax debit] | [Tax credit — if Art. 23 requirements met] |
| Revenue/expense recognition | [Period] | [Period] |
| RCV (Purchase and Sales Ledger — Registro de Compras y Ventas) | [Automatic registration] | [Classify: include/exclude/claim] |

## Error Scenarios
| Scenario | Corrective action | Deadline |
|---|---|---|
| Incorrect amount | Credit note (61) or debit note (56) | Up to 3 months |
| Incorrect document type | Void and reissue | Immediate |
| Rejection by recipient | Resolve dispute + credit/debit note if applicable | No fixed legal deadline |
| DTE rejected by SII | Correct and reissue with new folio | Immediate |
```

---

## 5) IFRS-Tax Bridge Reconciliation

Use when reconciling IFRS financial statements with the Chilean tax base.

```
# IFRS-TAX BRIDGE RECONCILIATION

## Taxpayer: [name]
## Regime: [14A / 14D N°3]
## Year: AC [XXXX]

### Income Reconciliation

| Item | IFRS $ | Tax $ | Difference $ | Type |
|---|---|---|---|---|
| Revenue | | | | |
| (-) Costs | | | | |
| (-) Depreciation | | | | Temporary |
| (-) Provisions | | | | Temporary / Permanent |
| (-) Other expenses | | | | |
| (+/-) Monetary Correction (CM) Art. 41 | N/A | | | Permanent |
| (+/-) Art. 33 adjustments | N/A | | | |
| **= Net income / RLI** | **$** | **$** | **$** | |

### Temporary Differences Detail

| Item | IFRS carrying amount $ | Tax base $ | Difference $ | DTA $ | DTL $ |
|---|---|---|---|---|---|
| Fixed assets (depreciation) | | | | | |
| Goodwill | | | | | |
| Right-of-use assets (leasing) | | | | | |
| Vacation provision | | | | | |
| Severance indemnity provision | | | | | |
| Warranty provision | | | | | |
| Bad debts | | | | | |
| Financial instruments | | | | | |
| Other | | | | | |
| **Total** | | | | **$** | **$** |

### Applicable rate: [27% / 25%]
### Net DTA / Net DTL: $[...]

### Permanent Differences

| Item | Amount $ | Effect on effective rate |
|---|---|---|
| Permanently rejected expenses | | Increases effective rate |
| Non-taxable income | | Reduces effective rate |
| Exempt income | | Reduces effective rate |
| Penalties and interest on tax debt | | Increases effective rate |
| **Total permanent differences** | **$** | |

### Effective Rate Reconciliation

| Item | % |
|---|---|
| Statutory IDPC rate | [27% / 25%] |
| Effect of permanent differences | ±X% |
| Effect of rate changes | ±X% |
| Other adjustments | ±X% |
| **Effective rate** | **X%** |
```

---

## 6) F29/F22 Preparation Checklist

### F29 Checklist (monthly)

```
# F29 PREPARATION CHECKLIST

## Period: [month/year]

### VAT — IVA
- [ ] Sales RCV reconciled with accounting records
- [ ] Purchases RCV classified (include/exclude/claim)
- [ ] Credit and debit notes recorded in the correct period
- [ ] Proportional tax credit calculated (if applicable)
- [ ] Purchase invoices (subject-change mechanism) recorded
- [ ] Tax credit from prior periods (maximum 2-month lag)
- [ ] Input tax credit carryforward from prior period applied

### PPM (Monthly Provisional Payments — Pagos Provisionales Mensuales)
- [ ] Current PPM rate applied correctly
- [ ] Calculation base (monthly gross revenue) is correct
- [ ] SENCE credit offset applied (if applicable)

### Withholdings
- [ ] Honorarium withholding Art. 42 N°2 (current rate)
- [ ] Additional Tax — Impuesto Adicional withholding (payments abroad)
- [ ] Workers' sole tax — Impuesto Único de Trabajadores (if declared here)

### Validation
- [ ] Amounts reconcile with accounting system
- [ ] Prior-period F29 reviewed (carryforward of credits)
- [ ] Filed within deadline (12th or 20th of the month)
```

### F22 Checklist (annual)

```
# F22 PREPARATION CHECKLIST

## Tax year: AT [XXXX] | Commercial year: AC [XXXX]

### Accounting-Tax Year-End Close
- [ ] Eight-column trial balance (Balance de 8 columnas) prepared and balanced
- [ ] Monetary Correction (Corrección Monetaria) Art. 41 calculated (if applicable)
- [ ] Period depreciation recorded (normal/accelerated/immediate)
- [ ] Inventories valued under an accepted method
- [ ] Provisions reviewed (deductible vs. rejected)

### RLI Determination
- [ ] Gross revenue Art. 29 reconciled
- [ ] Direct costs Art. 30 verified
- [ ] Expenses Art. 31 — each one with 4 requirements verified
- [ ] Add-backs and deductions Art. 33 calculated
- [ ] RLI determined and documented

### Tax Registries
- [ ] RAI calculated (CPT - REX - STUT)
- [ ] DDAN updated (if accelerated/immediate depreciation applies)
- [ ] REX updated (exempt income and non-taxable income for the period)
- [ ] SAC updated (credits for the period)
- [ ] Withdrawal/distribution attribution order applied

### Credits Against IDPC
- [ ] PPM paid during the year totaled and reconciled
- [ ] SENCE credit calculated
- [ ] Donation credit (if applicable)
- [ ] PPUA (if applicable — loss absorption)
- [ ] Other statutory credits

### Sworn Statements — Declaraciones Juradas (DJ)
- [ ] DJ 1887 (remuneration) prepared
- [ ] DJ 1879 (honoraria) prepared
- [ ] DJ 1947/1948 (withdrawals/distributions) prepared
- [ ] DJ 1926 (tax base) prepared
- [ ] Other required DJ identified and prepared

### Final Validation
- [ ] Draft F22 generated and reviewed
- [ ] Cross-check against accumulated F29 for the year (VAT, PPM, withholdings)
- [ ] Cross-check against filed DJ (data consistency)
- [ ] Filed within deadline (April 30 or extended date)
```

---

## 7) Tax Risk Assessment

Use when assessing the tax risk of a position or transaction.

```
# TAX RISK ASSESSMENT

## Transaction / Position: [description]
## Taxpayer: [name, regime]
## Amount involved: $[...] / UF [...]
## Tax year: AT [XXXX]

### 1. Tax Position Adopted
[Description of the tax position/treatment chosen]

### 2. Legal Basis
| Source | Article | Support |
|---|---|---|
| [LIR/DL 825/CT] | Art. XX | [Relevant statutory text — direct quote] |
| SII Circular | N° XX | [Only if known with certainty] |
| SII Ruling — Oficio SII | N° XX | [Only if known with certainty] |
| TTA/CS Case Law — Jurisprudencia TTA/CS | [Reference] | [Only if known with certainty] |

### 3. Strengths of the Position
1. [Argument in favor — with legal reference]
2. ...

### 4. Weaknesses and Counterarguments
1. [Argument against — with reference]
2. ...

### 5. SII Precedents
| Document | Conclusion | Applicability to this case |
|---|---|---|
| [Circular/Ruling/Resolution] | [Favorable/Unfavorable/Neutral] | [High/Medium/Low] |

### 6. Anti-Avoidance Exposure
- [ ] Does the structure have economic substance? [Yes/No/Partial]
- [ ] Is there a legitimate non-tax business reason? [Yes/No/Partial]
- [ ] Is there a reclassification risk under Art. 4 ter CT? [Low/Medium/High]
- [ ] Are related-party transactions involved? [Yes/No]
- [ ] Are prices at arm's length (market prices)? [Yes/No/N/A]

### 7. Risk Quantification
| Scenario | Probability | Additional tax $ | Estimated penalties $ | Estimated interest $ | Total exposure $ |
|---|---|---|---|---|---|
| Audit accepts position | [X%] | 0 | 0 | 0 | 0 |
| Partial rejection | [X%] | $ | $ | $ | $ |
| Full rejection | [X%] | $ | $ | $ | $ |
| Anti-avoidance reclassification | [X%] | $ | $ | $ | $ |

### 8. Recommended Mitigation
| Action | Priority | Responsible | Deadline |
|---|---|---|---|
| [Obtain formal SII ruling (Art. 26 CT)] | High/Medium/Low | | |
| [Document economic substance] | | | |
| [Adjust structure] | | | |
| [Establish accounting provision] | | | |

### 9. Conclusion
- **Overall risk level**: [Low / Medium / High / Very High]
- **Confidence in the position**: [High / Moderate / Preliminary]
- **Recommendation**: [Maintain position / Adjust / Consult specialist / File amended return]
```
