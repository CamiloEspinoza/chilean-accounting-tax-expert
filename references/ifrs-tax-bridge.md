# IFRS-Tax Bridge

Use this reference when reconciling IFRS accounting treatment with Chilean tax treatment. Covers the most common differences, their classification (temporary vs permanent), and the resulting deferred tax implications.

## Table of Contents

1. Bridge principles
2. Depreciation — IFRS vs tax
3. Provisions — IFRS recognition vs tax rejection
4. Goodwill — IFRS impairment vs tax amortization
5. Leasing — IFRS 16 vs Chilean tax treatment
6. Corrección monetaria — Art. 41 vs IAS 29
7. Revenue timing — IFRS 15 vs tax regime
8. Financial instruments — IFRS 9 vs tax realization
9. Employee benefits — IAS 19 vs tax deductibility
10. Catalogue of temporary and permanent differences
11. Deferred tax rates by regime

---

## 1) Bridge principles

### Why the bridge matters
Chilean companies that maintain IFRS financial statements must reconcile their accounting profit with their taxable income (RLI — Renta Líquida Imponible, or taxable net income). The differences fall into two categories:

**Temporary differences** (diferencias temporarias):
- Will reverse in future periods
- Generate Deferred Tax Assets (DTA) or Deferred Tax Liabilities (DTL)
- Accounted for under IAS 12

**Permanent differences** (diferencias permanentes):
- Will never reverse
- Do not generate deferred taxes
- Affect only the effective tax rate reconciliation

### Key interaction with ifrs-accounting-standards-advisor
- For IAS 12 recognition, measurement, and disclosure → defer to IFRS skill
- This file provides the **Chilean tax side** of each difference
- Together they enable a complete bridge reconciliation

### Reconciliation structure
```
IFRS accounting profit (before tax)
+ Tax add-backs (non-deductible accounting expenses)
- Tax deductions (non-taxable accounting income or tax expenses not recorded in books)
+/- Corrección monetaria (monetary correction, Art. 41 LIR — no equivalent under IFRS)
= Renta Líquida Imponible (RLI — taxable net income)
× IDPC rate (Impuesto de Primera Categoría, corporate income tax rate)
= Income tax
```

---

## 2) Depreciation — IFRS vs tax

### IFRS treatment (IAS 16 / IAS 38)
- Useful life estimated by the entity based on the pattern of consumption of economic benefits
- Methods: straight-line, units of production, diminishing balance
- Annual review of useful life and method
- Residual value taken into account
- Componentization (each significant component depreciated separately)

### Chilean tax treatment
- **Art. 14A — Normal depreciation** (depreciación normal): useful life per SII table (Res. Ex. N°43/2002). Straight-line method applied to the monetarily corrected cost. No tax residual value (depreciated down to $1).
- **Art. 14A — Accelerated depreciation** (depreciación acelerada): 1/3 of normal useful life (minimum 1 year). Applies only to new or imported assets. Generates a DDAN (Diferencia por Depreciación Acelerada Normal, accelerated vs normal depreciation register) entry.
- **Art. 14D N°3 and N°8 — Instant depreciation** (depreciación instantánea): 100% expensed in the year of acquisition.

### Typical difference

| Aspect | IFRS | Tax (14A normal) | Tax (Pro Pyme) |
|---|---|---|---|
| Useful life | Entity estimate (e.g., 15 years) | SII table (e.g., 10 years) | 1 year (instant) |
| Method | Straight-line / other | Straight-line | Instant |
| Residual value | Yes (estimated) | No ($1) | Not applicable |
| Componentization | Yes | No | Not applicable |
| Revaluation | Optional (revaluation model) | Not available | Not applicable |

### Difference classification
- **Deductible temporary difference** (generates DTA): When tax depreciation is less than accounting depreciation in a period → the expense will be deducted for tax purposes in future periods
- **Taxable temporary difference** (generates DTL): When tax depreciation is greater than accounting depreciation (e.g., accelerated or instant) → more tax will be paid in the future once tax depreciation is exhausted

**Most common case**: Accelerated or instant depreciation generates a significant DTL in the early years, which reverses in subsequent years.

---

## 3) Provisions — IFRS recognition vs tax rejection

### IFRS treatment (IAS 37 / other IAS-IFRS standards)
Provisions are recognized when there is:
- A present obligation (legal or constructive)
- A probable outflow of resources
- A reliable estimate of the amount

### Chilean tax treatment (Art. 31 LIR)
Most IFRS accounting provisions are **not tax-deductible** until they are paid or actually incurred:

| IFRS Provision | Tax deductibility | Article |
|---|---|---|
| Accrued unused vacation | Not deductible until actually paid | Art. 31 (general) |
| Severance pay — years of service (indemnización años de servicio) | Not deductible until actually paid | Art. 31 N°6 |
| Product warranties | Not deductible until actual disbursement | Art. 31 (general) |
| Litigation and legal contingencies | Not deductible until final judgment and payment | Art. 31 (general) |
| Restructuring | Not deductible until actual disbursement | Art. 31 (general) |
| Bad debts (IFRS 9 expected credit loss) | Not deductible until actual write-off | Art. 31 N°4 |
| Onerous contracts | Not deductible until actual disbursement | Art. 31 (general) |
| Decommissioning / site restoration | Not deductible until actual disbursement | Art. 31 (general) |

### Difference classification
- Always a **deductible temporary difference** (generates DTA): The provision is recorded as an IFRS expense today but will be deducted for tax purposes when paid
- The DTA reverses when the provision is settled (payment or reversal)

### Exception — Deductible provisions
- **Bad debt provision**: Deductible if it meets the requirements of Art. 31 N°4 (exhaustion of reasonable collection efforts). The general provision (IFRS 9 expected credit loss) does not qualify; only specific write-offs do.

---

## 4) Goodwill — IFRS impairment vs tax amortization

### IFRS treatment (IFRS 3 / IAS 36)
- Goodwill recognized in a business combination
- **Not amortized** — annual impairment test (IAS 36)
- If impaired → loss recognized in profit or loss (irreversible)

### Chilean tax treatment (Art. 31 N°9 LIR)
- Goodwill (menor valor de inversión, or investment premium) is **amortized** over a maximum of **10 consecutive commercial years** (Ley 21.210; previously: 6 years)
- Straight-line amortization deductible as an expense
- No tax impairment test

### Difference

| Period | IFRS | Tax |
|---|---|---|
| Years 1–10 | No amortization (impairment test only) | Deductible straight-line amortization |
| Year of impairment | Impairment loss recognized | No additional tax effect |
| Post year 10 | Remains subject to impairment test | Fully amortized |

### Classification
- **Taxable temporary difference** (generates DTL) when the IFRS carrying amount exceeds the tax base (IFRS goodwill not amortized vs partially amortized for tax purposes)
- May become a **deductible temporary difference** if significant IFRS impairment reduces the carrying amount below the tax base
- **Complexity**: When IFRS goodwill is impaired and tax goodwill is being amortized, the differences can cross in opposite directions across different periods

---

## 5) Leasing — IFRS 16 vs Chilean tax treatment

### IFRS treatment (IFRS 16)
- Lessee recognizes: Right-of-use asset (activo por derecho de uso) + Lease liability (pasivo por arrendamiento)
- Expense: Depreciation of the asset + Finance interest on the liability
- Exceptions: Short-term leases (≤ 12 months) and low-value assets

### Chilean tax treatment (pre and post Ley 21.540)

**Historical treatment (pre Ley 21.540):**
- Lease installments deductible as an expense in the period of payment
- No asset or liability recognized for tax purposes
- Purchase option: if exercised, the option price is capitalized and depreciated

**Treatment under Ley 21.540 (phased implementation):**
- Tax alignment with IFRS 16 financial treatment (in certain cases)
- Verify effective date and applicability to the specific case
- Note: transitional rules are complex

### Typical difference (historical treatment — most common)

| Item | IFRS (IFRS 16) | Tax (installments) |
|---|---|---|
| Balance sheet | Asset + Liability | No effect on tax balance sheet |
| Expense | Depreciation + Interest | Full lease installment |
| Timing | Front-loaded (decreasing interest) | Linear (constant installment) |

### Classification
- **Mixed temporary difference**: In early years, the IFRS expense (depreciation + interest) may exceed the tax installment → DTA. This reverses in later years.
- Alternatively: the tax base of the right-of-use asset is $0 (not recognized for tax), but the IFRS carrying amount is positive → DTL on the right-of-use asset; and the tax liability is $0 while the accounting liability is positive → DTA on the lease liability.
- **Net effect**: Typically a net DTL at inception, reversing progressively over time.

---

## 6) Corrección monetaria — Art. 41 vs IAS 29

### IFRS treatment (IAS 29)
- IAS 29 applies only to **hyperinflationary economies**
- Chile does **not** qualify as a hyperinflationary economy → IAS 29 **does not apply**
- Result: IFRS financial statements in Chile are stated in nominal currency (not inflation-adjusted)

### Chilean tax treatment (Art. 41 LIR)
- **Corrección monetaria** (monetary correction) is mandatory under regime 14A
- All non-monetary assets, non-monetary liabilities, and equity are updated by the CPI (IPC — Índice de Precios al Consumidor, consumer price index)
- This generates a monetary correction result that affects the RLI

### Difference
- **Permanent in nature, but cumulative in effect**: The tax corrección monetaria has no IFRS equivalent. It generates differences that accumulate year over year.
- The effect is complex: each monetarily corrected item has a different tax base than its IFRS carrying amount
- **Does not directly generate deferred taxes** from the corrección monetaria itself, but it does generate differences in the carrying amounts of assets and liabilities that already have other temporary differences

### Practical implication
- When calculating temporary differences for deferred taxes (IAS 12), tax bases (which include corrección monetaria) must be compared against IFRS carrying amounts (which do not)
- Corrección monetaria "widens" differences on fixed assets, inventories, etc.

---

## 7) Revenue timing — IFRS 15 vs tax regime

### IFRS treatment (IFRS 15)
- Five-step model: contract → performance obligations → transaction price → allocation → recognition upon satisfaction
- Recognition upon transfer of control (at a point in time or over time)
- May differ from the invoicing date

### Chilean tax treatment by regime

| Regime | Recognition basis | Reference |
|---|---|---|
| 14A | Accrual basis (devengada) — when the right arises (similar to IFRS in many cases) | Art. 29 LIR |
| 14D N°3 | Accrual basis (devengada, simplified) | Art. 14 D |
| 14D N°8 | **Cash basis** (percibida) — upon actual collection | Art. 14 D |

### Common differences

**14A vs IFRS 15:**
- Generally similar (both accrual-based)
- Possible differences in multi-obligation contracts (IFRS 15 allocates transaction price per obligation; tax treatment may be simpler)
- Long-term construction contracts: IFRS 15 recognizes over time; tax treatment may differ in the measurement method

**14D N°8 vs IFRS 15:**
- Significant difference: IFRS recognizes upon transfer of control; 14D N°8 recognizes upon collection
- Generates temporary differences in companies with long collection cycles
- **Classification**: Taxable temporary difference (generates DTL) when IFRS revenue exceeds tax revenue (invoiced but not yet collected); deductible temporary difference in the reverse case

---

## 8) Financial instruments — IFRS 9 vs tax realization

### IFRS treatment (IFRS 9)
- Classification: amortized cost, fair value through other comprehensive income (OCI), fair value through profit or loss
- Expected credit losses (ECL): forward-looking recognition
- Derivatives: at fair value through profit or loss (unless hedge accounting applies)

### Chilean tax treatment
- **Realization principle**: gains and losses are recognized for tax purposes upon disposal or settlement of the instrument
- Fair value remeasurements not recognized → no tax effect until sale
- Expected losses: not deductible (only actual write-offs — Art. 31 N°4)
- Derivatives: tax treatment upon maturity or settlement

### Common differences

| Instrument | IFRS | Tax |
|---|---|---|
| Equity securities at fair value | Unrealized gain/loss in profit or loss | No effect until sale |
| Bonds at amortized cost | Effective interest | Contractual interest + restatement |
| Derivatives | Fair value through profit or loss | Upon maturity/settlement |
| ECL provision | Anticipated expected loss | Only upon actual write-off |

### Classification
- Unrealized remeasurements → **temporary difference** (DTA if unrealized loss; DTL if unrealized gain)
- ECL provision → **deductible temporary difference** (DTA)

---

## 9) Employee benefits — IAS 19 vs tax deductibility

### IFRS treatment (IAS 19)
- Short-term benefits: recognized as they accrue (vacation, bonuses)
- Post-employment benefits: actuarial obligation calculated (pensions, medical plans)
- Termination benefits: recognized when the entity is demonstrably committed
- Other long-term benefits: recognized over the period of service

### Chilean tax treatment
- **General principle**: Deductible only upon actual payment (Art. 31 N°6)
- Exception: remuneration accrued but unpaid at year-end → deductible if paid within the statutory deadline

| Benefit | Tax deductibility |
|---|---|
| Wages and salaries | Upon accrual/liability |
| Statutory profit-sharing (gratificaciones legales) | Upon accrual/liability |
| Accrued unused vacation | Upon actual payment |
| Severance pay — years of service (indemnización años de servicio) | Upon actual payment |
| Performance bonuses | Upon actual payment (if discretionary) |
| Post-employment benefits (pensions) | Upon actual payment |

### Classification
- Accrued unused vacation → **deductible temporary difference** (DTA)
- Severance pay — years of service → **deductible temporary difference** (DTA)
- Other accrued but unpaid benefits → **deductible temporary difference** (DTA)

---

## 10) Catalogue of temporary and permanent differences

### Temporary differences (generate DTA or DTL)

| Difference | Direction | DTA/DTL | Reverses when |
|---|---|---|---|
| Accelerated/instant depreciation > accounting depreciation | Tax expense > IFRS expense | DTL | Tax useful life is exhausted |
| Accounting depreciation > tax depreciation (IFRS life < SII life) | IFRS expense > tax expense | DTA | Accounting useful life is exhausted |
| Vacation provision | IFRS expense, not tax | DTA | Vacation is paid |
| Severance pay provision (indemnización años de servicio) | IFRS expense, not tax | DTA | Severance is paid |
| Warranty provision | IFRS expense, not tax | DTA | Warranties are claimed |
| Litigation provision | IFRS expense, not tax | DTA | Claim is paid or resolved |
| Bad debts (ECL vs actual write-off) | IFRS expense recognized early | DTA | Tax write-off is executed |
| Goodwill (tax amortization with no IFRS counterpart) | Tax expense, not IFRS | DTL | Amortization is complete |
| Leasing IFRS 16 (asset/liability vs installments) | Timing difference | DTL/DTA mixed | Contract expires |
| Revenue recognized under IFRS but not yet collected (14D N°8) | IFRS revenue > tax revenue | DTL | Collection occurs |
| Remeasurement of financial instruments | Unrealized gain/loss | DTL/DTA | Instrument is sold |
| Corrección monetaria on fixed assets | Tax base > carrying amount | Cumulative DTL | Asset is sold or derecognized |

### Permanent differences (no deferred tax)

| Difference | Effect |
|---|---|
| Rejected expenses with no reversal (Art. 21): fines, penalty interest | Permanently increases RLI |
| Donations exceeding statutory limits | Non-deductible, no reversal |
| Non-taxable income (Art. 17 LIR — ingresos no renta) | Permanently reduces RLI |
| Expenses not necessary to produce income | Permanently increases RLI |
| Income exempt from IDPC (rentas exentas) | Permanently reduces RLI |

---

## 11) Deferred tax rates by regime

### Applicable rate for measuring deferred taxes (IAS 12)

| Regime | IDPC rate for DTA/DTL | Note |
|---|---|---|
| 14A | 27% | Rate substantively enacted at the reporting date |
| 14D N°3 | 25% | Confirm whether the entity expects to remain in Pro Pyme |
| 14D N°8 | 25% (but transparent) | Complexity: who recognizes the DTA/DTL? |
| Art. 34 | N/A | Presumed income (renta presunta) — generally does not generate temporary differences |

### Special considerations

**Expected regime change:**
- If the taxpayer is expected to change regime (e.g., from Pro Pyme to 14A), which rate should be used to measure deferred taxes?
- IAS 12: use the rate expected to apply when the difference reverses
- If the change is probable → use the future rate (27% if migrating to 14A)

**Pro Pyme Transparent (14D N°8 — régimen de transparencia tributaria):**
- The entity does not pay IDPC directly (assigned to owners)
- Does the entity recognize deferred taxes? Depends on the IAS 12 analysis of expected future taxation
- If the entity expects to remain in transparent regime → may not generate deferred taxes at the entity level (owners recognize them in their individual tax position)
- If the entity expects to migrate to 14D N°3 or 14A → recognize at the expected future rate

**Deferred tax rate and distributions:**
- Under 14A (semi-integrated system), distributions carry an additional tax cost for owners (only 65% of the IDPC credit is available)
- IAS 12.52A: Measure deferred tax at the rate applicable to undistributed profits, unless there is an obligation to distribute
- Effect: it may be necessary to recognize an additional DTL if a distribution is expected (effective rate > 27% due to partial credit)
