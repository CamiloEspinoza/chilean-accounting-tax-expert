# RLI Determination Framework

Use this reference for step-by-step calculation of Renta Líquida Imponible (taxable net income, RLI), corrección monetaria (monetary correction), Capital Propio Tributario (tax equity, CPT), PPM, and management of tax equity registers (RAI, DDAN, REX, SAC).

## Table of Contents

1. RLI determination overview
2. Art. 29 — Ingresos brutos (gross income)
3. Art. 30 — Costos directos (direct costs)
4. Art. 31 — Gastos necesarios (necessary expenses — deductibility requirements)
5. Art. 33 — Agregados y deducciones (additions and deductions)
6. Art. 41 — Corrección monetaria (monetary correction)
7. Capital Propio Tributario (CPT)
8. PPM (Pagos Provisionales Mensuales — monthly provisional tax payments)
9. Tax equity registers: RAI, DDAN, REX, SAC, STUT

---

## 1) RLI determination overview

### Formula (simplified)

```
  Ingresos brutos (Art. 29)           [gross income]
- Costos directos (Art. 30)           [direct costs]
= Renta Bruta                         [gross profit]
- Gastos necesarios (Art. 31)         [necessary expenses]
= Renta Líquida                       [net income before adjustments]
+/- Ajustes Art. 33                   [additions and deductions]
+/- Corrección monetaria (Art. 41)    [monetary correction — applies only where required by regime]
= Renta Líquida Imponible (RLI)       [taxable net income]
× IDPC rate (27% or 25% depending on regime)
= IDPC determined                     [corporate income tax]
- PPM paid during the year
- Other credits (SENCE, donations, etc.)
= IDPC payable or credit balance
```

### Regime-specific considerations

| Aspect | 14A | 14D N°3 Pro Pyme | 14D N°8 Transparente |
|---|---|---|---|
| Tax base | Accrual | Accrual (simplified) | Cash (percibida) |
| Corrección monetaria Art. 41 | Mandatory | Optional | Does not apply |
| Depreciation | Normal / accelerated | Immediate (instantánea) | Immediate (instantánea) |
| Inventories | Replacement cost / FIFO / weighted average | Immediate deduction | Immediate deduction |
| Art. 33 | Full application | Simplified application | Simplified application |

---

## 2) Art. 29 — Ingresos brutos (gross income)

### General principle
Ingresos brutos (gross income) = all income derived from the exploitation of assets and activities covered by Art. 20 LIR, **accrued** (devengados) during the commercial year.

### Types of income

**Operating income (ingresos del giro):**
- Sale of goods in the ordinary course of business
- Provision of services
- Commissions, brokerage fees, and business-related professional fees (honorarios empresariales)
- Rental income (Art. 20 N°1)
- Dividends and withdrawals received from other entities (Art. 20 N°2)

**Other income:**
- Favorable foreign exchange differences
- Indemnities (depending on their nature: income or capital)
- Indexation adjustments on receivables (Art. 29 paragraph 2)
- Financial income

### Accrual vs. cash basis (devengado vs. percibido)

**Regime 14A and 14D N°3 — Accrual basis (base devengada):**
- Income is recognized when the right to collect it arises, regardless of actual collection
- Application of Art. 29: "income accrued or received, whichever occurs first"

**Regime 14D N°8 — Cash basis (base percibida):**
- Income is recognized only upon actual collection
- Significant timing difference compared to accrual basis
- Advantageous for businesses with long collection cycles

### Non-taxable income — Art. 17 LIR exclusions (ingresos no renta)
The following are not included in gross income:
- Indemnities for actual damage (daño emergente) (N°1)
- Assets acquired through inheritance (succession by cause of death) (N°9)
- Capital contributions (aportes de capital) (N°5)
- Capital gains not arising from habitual activity on disposition of assets (subject to conditions in N°8)
- Other items expressly listed in Art. 17

---

## 3) Art. 30 — Costos directos (direct costs)

### Principle
Direct costs of goods and services that generated the corresponding gross income are deducted from ingresos brutos.

### For purchased goods
- Acquisition cost per invoice
- Expenditures incurred to bring goods into a condition ready for sale (freight, insurance, import duties)
- Valuation option: **costo de reposición** (replacement cost — price of last purchase in the year) for regime 14A; acquisition cost for Pro Pyme

### For manufactured goods
- Direct raw materials (valued at replacement cost or acquisition cost depending on regime)
- Direct labor
- Indirect manufacturing costs (where direct allocation is possible)

### Inventory valuation methods (14A)
- **Costo de reposición** (replacement cost — price of the last acquisition in the year)
- **FIFO** (First In, First Out)
- **Promedio ponderado** (weighted average)
- The taxpayer chooses the method and must apply it consistently

### Pro Pyme — Immediate deduction of inventories and supplies
- Under regimes 14D N°3 and N°8: inventories (existencias) and inputs acquired are fully deducted in the year of acquisition
- No valued tax inventory is maintained
- Significant simplification compared to regime 14A

---

## 4) Art. 31 — Gastos necesarios (necessary expenses — deductibility requirements)

### 4 cumulative general requirements

Every expense must simultaneously satisfy:

1. **Necessary to produce income** — Direct or indirect causal link with the income-generating activity. The expense need not actually produce income; it is sufficient that it is apt to do so.
2. **Not deducted as a direct cost** — Must not have been previously charged under Art. 30.
3. **Paid or owed** during the relevant commercial year — For accrual-basis regimes (14A, 14D N°3). For 14D N°8, only paid expenses qualify (cash basis).
4. **Substantiated (acreditado fehacientemente) before the SII** — Supporting documentation required (invoices, contracts, receipts, proof of payment, etc.).

### Specific expenses by numeral of Art. 31

#### N°1 — Interest (intereses)
- Interest paid or owed on amounts outstanding
- Includes: bank loans, bonds, loans (mutuos), financial leasing (finance portion of installment)
- Additional requirement: the underlying debt must be used to acquire, maintain, or exploit assets that produce income
- **Thin capitalization limit** (Art. 41 F): interest paid abroad to related parties where debt-to-equity exceeds 3:1

#### N°2 — Taxes other than LIR taxes (impuestos)
- Property tax (impuesto territorial — contribuciones de bienes raíces)
- Municipal business licenses (patentes municipales)
- Not deductible: IDPC, fines, penalty interest, and sanctions

#### N°3 — Depreciation (depreciación)
- **Normal**: useful life per SII schedule (Res. Ex. N°43 of 2002 and updates)
- **Accelerated (acelerada)**: 1/3 of normal useful life, minimum 1 year. Applies only to new or imported assets (in regime 14A)
- **Immediate (instantánea)**: 100% in the year of acquisition (Pro Pyme regimes 14D N°3 and N°8)
- **Special accelerated depreciation**: available in certain cases and extreme geographic zones
- Used assets: only normal depreciation applies under 14A (remaining useful life)

#### N°4 — Bad debts (deudas incobrables — castigos)
- Requirements: all reasonable collection efforts must have been exhausted (agotado prudencialmente los medios de cobro)
- Bad debt provision (provisión de deudas incobrables): deductible if consistent with a reasonable and consistently applied policy
- Evidence required: collection actions, bankruptcy or liquidation certificates, age of the debt
- **IFRS difference**: The provision under IFRS 9 (expected credit loss model) may differ from the tax write-off (incurred/actual loss model)

#### N°5 — Pre-operating and organization expenses (gastos de organización y puesta en marcha)
- Amortizable over a period of up to 6 consecutive commercial years
- Includes: legal formation expenses, feasibility studies, pre-operational expenses
- Option: deduct in full in the year incurred, or amortize over up to 6 years

#### N°6 — Remuneration (remuneraciones)
- Wages, salaries, and legal or contractual bonuses (gratificaciones)
- Requirement: must correspond to employees actually working in the business
- Remuneration paid to partners/shareholders who work in the entity: deductible if reasonable and for actual work performed (not a disguised distribution)
- Voluntary bonuses and profit-sharing (participaciones y gratificaciones voluntarias): deductible if paid to all employees under a uniform criterion

#### N°7 — Donations (donaciones)
- Deductible subject to limits depending on purpose:
  - Educational purposes (Art. 31 N°7 + Law 19.247): 50% credit + 50% expense, cap of 4.4% of RLI
  - Cultural purposes (Law 18.985): 50% credit + 50% expense
  - Social purposes (Law 19.885): 50% credit + 50% expense
  - Sports purposes (Law 19.712)
- Absolute global cap (límite global absoluto — LGA): 5% of RLI or 4.4‰ of capital propio, whichever is higher
- Donations to political parties: not deductible

#### N°9 — Goodwill (menor valor de inversión)
- Amortizable over a maximum of **10 consecutive** commercial years (as amended by Law 21.210)
- Previously 6 years — verify the acquisition date to determine the applicable period
- **IFRS difference**: Under IFRS 3, goodwill is not amortized but is subject to annual impairment testing (IAS 36)

#### N°11 — Training expenses (gastos de capacitación — SENCE)
- Credit against IDPC (not a deductible expense): up to 1% of annual taxable remuneration
- Excess over the credit limit: deductible as an expense

#### N°12 — Vehicle expenses (gastos por vehículos)
- Deductible if necessary to produce income
- Mixed-use vehicles (personal and business): business portion is deductible, personal portion is not
- Station wagons and similar vehicles: restrictions apply depending on use and allocation

### Gastos rechazados (disallowed expenses) — Art. 21 LIR

Expenses that do not meet the requirements of Art. 31 are classified as gastos rechazados (disallowed expenses):
- **At the entity level**: added back to RLI (Art. 33 N°1)
- **At the owner level** (Art. 21): subject to a sole tax of 40% if they directly benefit the owner (deemed disguised withdrawals)
- **Items under Art. 21 paragraph 3**: gastos rechazados that do not benefit a specific person — added to RLI only, with no additional tax at the owner level

---

## 5) Art. 33 — Agregados y deducciones (additions and deductions)

### Additions (amounts added to net income — agregados)

**N°1 — Amounts added back:**
- a) Remuneration paid to the taxpayer's spouse or minor children (unless actually employed)
- b) Personal withdrawals by the owner or partner
- c) Amounts paid for fixed assets bearing no relation to the business activity
- d) Gastos rechazados (disallowed expenses) under Art. 31 that fail the requirements
- e) Amounts under Art. 33 N°1 letter f): bad debts written off during the year that were recorded in accounting before the write-off
- f) Depreciation exceeding the normal or accelerated amounts permitted
- g) Losses from prior years already absorbed

**N°2 — Amounts deducted (deducciones):**
- a) Dividends and withdrawals from other entities (already taxed at source)
- b) Income exempt from IDPC
- c) Amounts referred to in Art. 17 (ingresos no renta) that were included in net income

### Accounting-to-tax reconciliation
Art. 33 is essentially the adjustment mechanism between the financial (accounting) result and the taxable base. This is where IFRS-to-tax differences are materialized.

---

## 6) Art. 41 — Corrección monetaria (monetary correction)

### Principle
Restate tax values by the change in the IPC (Índice de Precios al Consumidor — Consumer Price Index) to maintain the taxable base in constant purchasing-power terms.

### Applicability by regime
- **14A**: Mandatory
- **14D N°3**: Optional (the taxpayer may choose to apply it or not)
- **14D N°8**: Does not apply
- **Art. 34**: Does not apply

### Items subject to monetary correction

#### Assets — Restated upward (debit to income = higher expense)
- **Tangible fixed assets — activo inmovilizado** (N°2): acquisition cost restated by IPC between the date of acquisition (or last correction) and year-end
- **Tangible current assets — activo realizable** (N°3): inventories (existencias) valued at replacement cost (costo de reposición) already incorporate the inflation effect and are therefore not corrected again
- **Receivables in domestic currency** (N°4): restated by IPC (receivables that are already index-linked or denominated in foreign currency are not corrected again)
- **Intangibles, mining rights, shares** (N°5–8): restated by IPC

#### Liabilities — Restated upward (credit to income = lower expense)
- **Non-indexed domestic-currency liabilities**: restated by IPC, generating a charge to income (higher restatement expense)
- Note: liabilities denominated in UF or foreign currency are already revalued on an accounting basis

#### Capital Propio Tributario (N°1)
- CPT at the beginning of the year is restated by the annual IPC change
- Capital contributions made during the year: restated by IPC from the contribution date to year-end
- Withdrawals during the year: restated by IPC from the withdrawal date to year-end (deducted)

### Effect on RLI
- Corrección monetaria produces a **net result** (the difference between the restatement of assets and the restatement of liabilities plus capital)
- If assets are restated by more than liabilities + capital → gain from corrección monetaria (added to RLI)
- If liabilities + capital are restated by more than assets → loss from corrección monetaria (deducted from RLI)

### Applicable IPC
- Change in IPC between the last day of the second month before the beginning of the year and the last day of the month before year-end
- For a January–December year: IPC from November of the prior year to November of the current year
- Source: INE (Instituto Nacional de Estadísticas — National Statistics Institute)

---

## 7) Capital Propio Tributario (CPT)

### Definition (Art. 41 N°1 LIR)
CPT = Total assets (at tax values) — Total exigible liabilities (at tax values)

### Calculation
```
  Total assets per the tax balance sheet
- INTO values (Intangibles No Tributarios Obligatorios):
    accounting estimates with no tax basis
- Exigible liabilities (third-party debts, tax-recognized provisions)
= Capital Propio Tributario (CPT)
```

### Most common INTO items (subtracted from assets)
- Accrued but unpaid vacation provision (provisión de vacaciones)
- Warranty provision (provisión de garantías)
- Litigation provision (provisión de juicios)
- Unamortized goodwill (for tax purposes)
- Deferred tax assets (DTA) in certain cases

### Uses of CPT
1. Base for **corrección monetaria** of capital (Art. 41 N°1)
2. Determination of **RAI** (RAI = CPT – REX – STUT)
3. Calculation of the **thin capitalization limit** (Art. 41 F — 3:1 debt-to-equity)
4. **Reinvestment of profits** and corporate reorganizations
5. Basis for determining **goodwill / badwill** in tax mergers

### Difference from IFRS equity
CPT may differ significantly from IFRS net equity because of:
- Provisions recognized in accounting but not for tax purposes
- Differences in accumulated depreciation
- Corrección monetaria (does not exist under IFRS in non-hyperinflationary economies)
- Valuation of financial assets (fair value vs. tax cost)

---

## 8) PPM (Pagos Provisionales Mensuales) — Art. 84 LIR

### Concept
Monthly advance payments on account of the IDPC for the year. Declared and paid in the monthly Form 29 (F29).

### Rates by regime

| Regime | PPM base | Rate | Reference |
|---|---|---|---|
| 14A | Monthly gross income | Variable per schedule (prior tax year) | Art. 84 a) |
| 14D N°3 | Monthly gross income | 0.25% (fixed rate) | Art. 84 a) + Art. 14 D |
| 14D N°8 | Monthly gross income | 0.2% (fixed rate) | Art. 84 a) + Art. 14 D |
| Art. 34 | N/A | No PPM required | — |

### Variable rate calculation (14A)
- Determined annually in the annual tax return Form 22 (F22 — Operación Renta)
- Rate = (IDPC determined – credits) / Gross income of the prior year
- If there is a loss or credits exceed IDPC → rate may be 0% (suspension)

### PPM suspension (Art. 84 paragraph 2)
- Available when the taxpayer projects that cumulative PPM payments will exceed the IDPC for the year
- Request filed with the SII (or payments may simply cease if the determined rate is 0%)
- Risk: if profits are underestimated, a balance will be due with indexation adjustments and interest

### Voluntary PPM
- The taxpayer may pay PPM above the mandatory rate
- Useful to avoid large balances payable in April (Operación Renta season)

### Credits against PPM
- SENCE credit (training): applied against the monthly PPM payment
- Other credits established by special laws

### PPUA (Pago Provisional por Utilidades Absorbidas — provisional payment for absorbed profits)
- Applies when a loss-making entity absorbs the profits of another entity (merger, withdrawals)
- The IDPC paid on the absorbed profits is converted into a recoverable PPM credit
- Claimed as a credit in Form F22

---

## 9) Tax equity registers: RAI, DDAN, REX, SAC, STUT

### Applicability
- **14A and 14D N°3**: Mandatory maintenance of these registers
- **14D N°8 (Transparente)**: Does not apply (profits are allocated directly to owners)
- **Art. 34**: Does not apply

### RAI — Rentas Afectas a Impuestos (income subject to final owner-level tax)

**Definition**: Accumulated taxable profits held within the entity that have not yet been taxed at the owner level (IGC — global complementary tax, or IA — additional withholding tax).

**Calculation:**
```
RAI = CPT at year-end
    - Accumulated REX
    - STUT (if any balance exists)
```

**Movements:**
- Increases with: profits for the year (positive RLI)
- Decreases with: withdrawals or distributions allocated to RAI, tax losses

**Significance**: Determines what portion of withdrawals or distributions is subject to IGC / IA at the owner level.

### DDAN — Diferencia entre Depreciación Acelerada y Normal (difference between accelerated and normal depreciation)

**Definition**: The difference between the accelerated (or immediate — instantánea in Pro Pyme) depreciation applied and the normal depreciation that would otherwise apply.

**Purpose**: When profits are distributed, DDAN is allocated after RAI. If a withdrawal is allocated to DDAN, it is taxed as taxable income, with recognition that the depreciation difference will reverse over time.

**Calculation:**
```
DDAN = Sum of (Accelerated / immediate depreciation – Normal depreciation) across all assets
```

**Movements:**
- Increases with: application of accelerated or immediate depreciation in excess of normal depreciation
- Decreases with: end of the asset's normal useful life (the difference is reversed), withdrawals allocated to DDAN

### REX — Rentas Exentas e Ingresos No Renta (exempt income and non-taxable income)

**Definition**: Income not subject to IGC / IA at the time of distribution to owners.

**Typical components:**
- Income exempt from IGC (e.g., dividends from corporations with an applicable exemption)
- Ingresos no renta (Art. 17 LIR): returned capital contributions, indemnities for actual damage (daño emergente)
- Accumulated historical FUT profits that have already been fully taxed

**Movements:**
- Increases with: receipt of exempt income or ingresos no renta
- Decreases with: withdrawals or distributions allocated to REX

### SAC — Saldo Acumulado de Créditos (accumulated credit balance)

**Definition**: Accumulated IDPC credits (and other credits) available for allocation to owners upon withdrawals or distributions.

**Components:**
- IDPC paid by the entity (at the applicable historical rate)
- IDPC credits on dividends or withdrawals received from other entities
- TPE (Tasa Ponderada Especial — special weighted rate) for credits arising from different historical rates

**Credit allocation:**
- When taxable profits (RAI) are distributed, the SAC credit is allocated proportionally
- Under 14A: only 65% of the credit is creditable against IGC / IA
- Under 14D N°3: 100% of the credit is creditable

### STUT — Saldo Total de Utilidades Tributables (total balance of taxable profits — transitional register)

**Definition**: A transitional register that existed for entities that migrated from the historical FUT (Fondo de Utilidades Tributables) system to the post-reform regime under the 2014 Tax Reform (Law 20.780) and the 2020 Tax Modernization Law (Law 21.210).

**Current status**: In most entities this balance has already been fully exhausted. Where a balance still exists, special credit rules apply depending on the historical origin of the profits (FUT with full credit, FUT with partial credit).

### Order of allocation of withdrawals and distributions

```
1st → RAI (with SAC credit → 65% creditable under 14A, 100% under 14D N°3)
2nd → DDAN (with SAC credit)
3rd → REX (no additional tax at owner level)
4th → If all registers are exhausted → Return of capital (not taxable — Art. 17 N°7)
```

**Anti-avoidance rule for distributions**: If withdrawals are excessive or distributions do not follow the legally prescribed order, the SII may reclassify them (Circular N°73 of 2020 and subsequent circulars).
