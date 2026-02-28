# IVA and DTE Reference

Use this reference for VAT (IVA) analysis under DL 825, electronic tax document (DTE) compliance, Registro de Compras y Ventas (RCV, the Purchase and Sales Registry), and Código de Autorización de Folios (CAF, the Folio Authorization Code) management.

## Table of Contents

1. IVA fundamentals (DL 825)
2. Débito fiscal (tax debit)
3. Crédito fiscal (tax credit) (Art. 23 requirements)
4. Proportionality of the crédito fiscal
5. Special situations
6. DTE types and codes
7. DTE lifecycle
8. Registro de Compras y Ventas (RCV)
9. CAF management
10. Common error patterns

---

## 1) IVA fundamentals (DL 825)

### General rate
- **19%** on the taxable base (net price)
- In effect since October 2003

### Basic taxable events (hechos gravados)

**Hecho gravado venta (taxable sale event) (Art. 2 N°1 DL 825):**
- A legal agreement that transfers ownership of tangible movable or immovable property for consideration (immovable property included since Law 21.420 for constructed buildings)
- Requirements: (a) agreement that transfers ownership, (b) for consideration (onerously), (c) tangible movable goods or constructed immovable property, (d) carried out by a regular seller

**Hecho gravado servicio (taxable service event) (Art. 2 N°2 DL 825):**
- An action or performance that one person provides to another in exchange for interest, a premium, a commission, or remuneration
- Includes: commercial, industrial, mining, and general service activities (significantly expanded since Law 21.210)
- Digital services provided from abroad: taxable since 2020 (Law 21.210, Art. 35 A)

**Special taxable events — hechos gravados especiales (Art. 8 DL 825):**
- a) Imports
- b) Contributions of taxable goods to companies
- c) Adjudications upon dissolution of partnerships
- d) Withdrawal of goods from the business
- e) Specialty installation or assembly contracts
- f) Construction contracts (where the contractor supplies materials)
- g) Sale of commercial establishments
- k) Rental of furnished properties or properties with equipment
- l) Parking facilities
- m) Real estate leasing (leasing inmobiliario)

### Exemptions

**Art. 12 — Real exemptions (by nature of the good or service):**
- Used motor vehicles (except certain cases)
- Exports (0% rate)
- Domestic raw materials destined for export (exemption with right to crédito fiscal)
- Passenger transport
- Insurance premiums
- Interest income and financial transactions
- Goods transferred as non-cash benefits to employees
- Other items listed exhaustively

**Art. 13 — Personal exemptions (by nature of the taxpayer):**
- Radio broadcasters, newspapers, and magazines (for advertising services)
- Educational institutions
- State-dependent hospitals
- Other entities listed exhaustively

### Tax subject
- General rule: the seller or service provider
- **Cambio de sujeto (subject-of-tax shift)** (Art. 3 DL 825 + SII resolutions): in certain cases the buyer retains and pays the IVA (e.g., purchases of wheat, rice, scrap metal, or services from hard-to-audit taxpayers)

---

## 2) Débito fiscal (tax debit)

### Definition
The sum of taxes charged on taxable sales and services made during the tax period (month).

### Calculation
```
Débito fiscal = Σ (IVA charged on sales invoices issued during the period)
              + IVA on notas de débito (debit notes) issued
              - IVA on notas de crédito (credit notes) issued
```

### Taxable base (Art. 15 DL 825)
- Sale price or service remuneration (net value)
- Includes: inflation adjustments, interest, and financing charges billed separately
- Excludes: IVA itself, discounts granted on the same factura (invoice)

### Accrual moment
- **Sale of goods**: when the factura is issued or when delivery occurs, whichever comes first
- **Services**: when the factura is issued or when payment is collected, whichever comes first
- **Imports**: when the import is completed (payment of customs duties)

---

## 3) Crédito fiscal (tax credit) (Art. 23 requirements)

### Definition
IVA borne on purchases of goods and services that may be deducted from the débito fiscal.

### Requirements to claim crédito fiscal (Art. 23 DL 825)

**Positive requirements:**
1. The IVA must have been **charged separately** on the factura
2. The factura must have been **issued by an IVA taxpayer**
3. The expense or acquisition must be **related to the taxpayer's business activity**
4. The factura must be **registered in the Registro de Compras y Ventas (RCV)**
5. The credit must be claimed in the **corresponding period** (maximum 2-month lag allowed)

**Additional formal requirements:**
- The factura must meet all legal requirements (issuer RUT, date, itemization, etc.)
- The DTE must have been accepted (not rejected within the 8-day window)

### Disallowed crédito fiscal (Art. 23 N°5 DL 825)

**The following do not give rise to crédito fiscal:**
- Acquisitions unrelated to the taxable business activity
- Import of station wagons and similar vehicles (unless the business is transport or rental)
- Goods and services used for client entertainment (e.g., gifts, events) — except promotional items given free of charge up to the permitted threshold
- Expenses incurred at supermarkets and similar establishments, unless the taxpayer operates in the food sector

### Crédito fiscal on fixed assets
- IVA on fixed asset acquisitions gives rise to crédito fiscal if the asset is used in taxable operations
- If the asset is partially used in exempt operations → proportionality rules apply
- **Remanente de crédito fiscal de activo fijo (carryforward tax credit on fixed assets)**: may be offset against other taxes or claimed as a refund (Art. 27 bis DL 825)

---

## 4) Proportionality of the crédito fiscal

### When it applies
When the taxpayer simultaneously carries out:
- Operations **taxable** with IVA, and
- Operations **exempt** or **not subject** to IVA

### Calculation (Art. 23 N°3 DL 825)

**Proportionality rule:**
```
Proportional crédito fiscal = Total crédito fiscal on shared-use purchases ×
    (Taxable sales for the period / Total sales for the period)
```

**Total sales** = Taxable sales + Exempt sales + Non-taxable sales

**Calculation period**: monthly, with a year-end adjustment (annual reliquidation if the proportion varies significantly month to month)

### Shared-use crédito fiscal
- These are purchases that cannot be directly allocated to either taxable or exempt operations
- Example: office rent where both types of operations are conducted
- Purchases directly linked to taxable operations → 100% crédito fiscal
- Purchases directly linked to exempt operations → 0% crédito fiscal

### Annual reliquidation
- At the close of the commercial year, the proportion is recalculated using annual figures
- If the annual proportion differs from the monthly proportions: an adjustment is made (higher credit → recovered; lower credit → reimbursed)
- Declared on the F29 for December or January per SII instructions

---

## 5) Special situations

### Exports — 0% rate
- Exports of goods and services: exempt with the right to recover crédito fiscal (0% rate)
- Recovery mechanism: refund request to the SII (Art. 36 DL 825)
- Exporters may recover 100% of IVA borne on purchases linked to export activities

### Cross-border digital services (Law 21.210, Art. 35 A)
- Providers not domiciled in Chile that supply digital services to Chilean users
- Obligation to register with the SII and declare/pay IVA quarterly
- Intermediary platforms may be designated as withholding agents
- Includes: streaming, cloud software, digital advertising, gaming, online education

### Cambio de sujeto del IVA (subject-of-tax shift)
- **Total shift**: the buyer retains 100% of the IVA (e.g., scrap metal, wheat, rice)
- **Partial shift**: the buyer retains a percentage of the IVA (e.g., meat, legumes)
- **Advance shift**: the buyer pays IVA before the final sale to the end consumer
- Specific SII resolutions apply for each case

### IVA on real estate (post Law 21.420)
- Regular sale of constructed immovable property → subject to IVA
- Land value is not taxable → deducted from the taxable base
- Special tax credit for construction companies: 65% of IVA on general construction contracts, capped at 4,500 UF per dwelling unit (Art. 21 DL 910)
- Rental of furnished properties or properties with equipment → taxable
- Rental of unfurnished residential properties → exempt

### IVA on leasing
- Leasing of movable goods: installments are subject to IVA
- Leasing of immovable property (Art. 8 m) DL 825): installments are taxable; the purchase option may trigger an additional taxable event
- Crédito fiscal: available to the lessee if the asset is used in taxable operations

### Nota de crédito (credit note) and nota de débito (debit note)
- **Nota de crédito**: cancels or reduces the IVA on a previously issued factura. Must be issued within the same period or within 3 months after the original factura
- **Nota de débito**: increases the IVA on a previously issued factura (e.g., price differences, default interest)
- Both must reference the original factura (folio number and date)

---

## 6) DTE types and codes

### Catalog of electronic tax documents

| Code | Type | Description | IVA |
|---|---|---|---|
| **33** | Factura Electrónica (Electronic Invoice) | Sale of taxable goods or services to other taxpayers | With IVA |
| **34** | Factura No Afecta o Exenta Electrónica (Electronic Non-Taxable or Exempt Invoice) | Exempt or non-taxable transactions with other taxpayers | Without IVA |
| **39** | Boleta Electrónica (Electronic Receipt) | Taxable sale to final consumers | With IVA (included in price) |
| **41** | Boleta No Afecta o Exenta Electrónica (Electronic Non-Taxable or Exempt Receipt) | Exempt sale to final consumers | Without IVA |
| **43** | Liquidación Factura Electrónica (Electronic Settlement Invoice) | Settlement of transactions on behalf of third parties (commission agents) | With IVA |
| **46** | Factura de Compra Electrónica (Electronic Purchase Invoice) | Purchases subject to subject-of-tax shift (issued by the buyer) | With IVA (withheld) |
| **52** | Guía de Despacho Electrónica (Electronic Dispatch Guide) | Transfer of goods (may be a deferred invoice) | Without IVA (unless issued as an invoice type) |
| **56** | Nota de Débito Electrónica (Electronic Debit Note) | Increases amounts on an invoice (interest, upward adjustments) | With IVA |
| **61** | Nota de Crédito Electrónica (Electronic Credit Note) | Reduces or cancels amounts on an invoice (returns, discounts) | With IVA |
| **110** | Factura de Exportación Electrónica (Electronic Export Invoice) | Export of goods | 0% rate |
| **111** | Nota de Débito de Exportación Electrónica (Electronic Export Debit Note) | Upward adjustment to an export invoice | 0% rate |
| **112** | Nota de Crédito de Exportación Electrónica (Electronic Export Credit Note) | Downward adjustment to an export invoice | 0% rate |

### When to use each type

**Factura (33) vs boleta (39):**
- Factura → sale to another taxpayer (a business entity)
- Boleta → sale to a final consumer (an individual without a business activity)
- If the buyer requests a factura, issue a factura (it takes precedence over a boleta)

**Taxable factura (33) vs non-taxable/exempt factura (34):**
- 33 → transaction subject to IVA
- 34 → exempt transaction (Art. 12/13 DL 825) or transaction not subject to IVA

**Guía de despacho (52):**
- Transfer of goods without immediate invoicing
- Type 1: The transaction constitutes a sale (deferred invoice — a factura must be issued by the 5th day of the following month)
- Types 2–9: Internal transfers, consignment, returns, and other non-sale movements

**Nota de crédito (61) vs nota de débito (56):**
- 61: Full or partial cancellation of a factura, merchandise returns, subsequent discounts
- 56: Price differences, default interest, upward adjustments

---

## 7) DTE lifecycle

### Complete flow

```
1. ISSUANCE
   The issuer generates the DTE with an electronic signature
   ↓
2. SUBMISSION TO THE SII
   The DTE is sent to the SII for validation (real-time or batch)
   ↓
3. SII VALIDATION
   The SII validates: signature, XML format, mandatory data, valid CAF
   → Accepted: the SII assigns a trackID and confirms
   → Rejected: the SII reports errors; the issuer must correct and reissue
   ↓
4. DELIVERY TO THE RECIPIENT
   The issuer sends the DTE to the recipient (email, portal, electronic exchange)
   ↓
5. ACKNOWLEDGMENT OF RECEIPT (Law 19.983)
   The recipient has 8 CALENDAR DAYS from receipt to:
   → Accept: acknowledge receipt of goods/services + commercial acceptance
   → Claim: reject content, claim for partial shortage of goods,
     or claim for total shortage of goods or service not rendered
   → Silence: if no claim is made within 8 days → tacit acceptance
   ↓
6. REGISTRATION IN THE RCV
   The DTE is automatically registered in the SII's Registro de Compras y Ventas
   ↓
7. TAX EFFECTS
   - Issuer: débito fiscal in the period of issuance
   - Recipient: crédito fiscal (if Art. 23 requirements are met)
   - Enforcement title: an accepted factura (express or tacit) constitutes an enforceable title
```

### Acknowledgment of receipt — Detail (Law 19.983 + SII Executive Resolution)

**Deadline: 8 calendar days from receipt of the DTE.**

**Types of recipient response:**
1. **Acknowledgment of receipt of goods or services** (code ACD): Confirms conforming receipt
2. **Commercial acceptance**: Accepts the content and amount of the factura
3. **Claim — Document content** (code RCD): Objection to the content (e.g., incorrect amount)
4. **Claim — Partial shortage of goods** (code ERM): Received less than invoiced
5. **Claim — Total shortage of goods or service not rendered** (code RFP): Received nothing

**Consequences of a claim:**
- If a claim is made within 8 days → the document does NOT constitute an enforceable title for collection
- The issuer must resolve the claim (issue a nota de crédito, complete the delivery, etc.)
- For IVA purposes: the issuer retains its débito fiscal; the recipient may withhold the crédito fiscal until the matter is resolved

**Consequence of silence (no claim within 8 days):**
- Tacit acceptance → the factura acquires enforceability
- The recipient implicitly accepts the content and amount
- The factura can no longer be challenged for collection purposes (commercial claims through general legal channels remain possible)

---

## 8) Registro de Compras y Ventas (RCV)

### Definition
An electronic registry administered by the SII that automatically consolidates all DTE issued and received by each taxpayer.

### Automatic vs manual registration

**Automatic registration (most DTE):**
- When a DTE validated by the SII is issued or received, it is automatically registered in the RCV
- Applies to: electronic facturas (33, 34), notas de crédito (61), notas de débito (56), boletas (39, 41)

**Manual registration (exceptions):**
- Invoices from non-electronic suppliers (where still applicable)
- Facturas de compra (46) in certain cases
- Import declarations (DIN)
- Service invoices from foreign digital service providers

### Types of registry entries

**Sales Registry (Registro de Ventas):**
- Contains all DTE issued by the taxpayer
- Basis for declaring the débito fiscal on the F29
- Generated automatically

**Purchases Registry (Registro de Compras):**
- Contains all DTE received by the taxpayer
- Classified into:
  - **Registro (Included)**: accepted DTE that give rise to crédito fiscal
  - **No incluir (Not included)**: DTE that the taxpayer chooses to exclude from the declaration (e.g., pending acceptance)
  - **Reclamados (Claimed)**: DTE rejected within the 8-day window
  - **Pendientes (Pending)**: DTE received but not yet classified

### Monthly reconciliation
- Before filing the F29, the taxpayer must reconcile the RCV:
  1. Verify that all issued DTE are registered
  2. Classify purchase DTE (include / do not include / claim)
  3. Verify that RCV amounts match the accounting records
  4. Resolve discrepancies (missing, rejected, or duplicate DTE)

---

## 9) CAF management

### Definition
The CAF (Código de Autorización de Folios, Folio Authorization Code) is an XML file signed by the SII that authorizes a taxpayer to issue DTE within specific folio number ranges.

### Request process
- Requested through the SII portal (Electronic Invoice → Request folios)
- Requests are made by document type and quantity
- The SII verifies the taxpayer's tax standing before granting authorization

### Validity
- Folios have a **maximum validity period** depending on document type and SII policy
- Facturas (33, 34): typically 6 months from the date of the request
- Boletas (39, 41): variable validity, may be shorter
- **If folios expire unused → they must be voided and new ones requested**

### Operational management
- Maintain a sufficient folio stock for normal operations
- Monitor expiration dates
- Void unused folios before they expire
- Do not reuse voided folios
- Each CAF covers a range (e.g., folios 1001 to 2000) — issue in sequential order

### Common errors
- **Expired folios**: issuing a DTE with an expired CAF → the DTE will be rejected by the SII
- **Exhausted folios**: failing to request new folios in time → operational disruption
- **Folio gaps**: issuing out of sequence → may trigger an SII alert
- **Reuse**: using an already-issued folio → rejection and potential legal liability

---

## 10) Common error patterns

### IVA errors

1. **Claiming crédito fiscal on facturas unrelated to the business activity** — Art. 23 N°5 requires a link to the taxable activity
2. **Failing to apply proportionality** — Taxpayers with mixed activities who claim 100% of the crédito fiscal
3. **Claiming crédito fiscal outside the allowed time window** — Maximum 2-period lag to claim the credit
4. **IVA on transactions between related parties below market value** — The SII may reassess at market value (Art. 64 CT)
5. **Confusing exempt with non-taxable** — Exempt transactions still carry documentation obligations; non-taxable transactions fall entirely outside the IVA scope
6. **Omitting IVA on withdrawal of goods from the business** — Art. 8 d) DL 825: withdrawal of inventory from the business is a special taxable event (hecho gravado especial)

### DTE errors

1. **Missing the 8-day claim deadline** — Tacit acceptance converts the factura into an enforceable title
2. **Issuing a nota de crédito outside the allowed period** — Must be issued within the same period or within 3 months of the original factura
3. **Failing to issue a guía de despacho when transporting goods** — May result in fines for transporting goods without documentation
4. **Using the wrong document type** — Issuing a boleta when a factura is required, or a taxable factura (33) when an exempt factura (34) is appropriate
5. **Failing to reconcile the RCV before filing the F29** — Discrepancies between the RCV and the F29 generate inconsistencies detectable by the SII
6. **Expired or exhausted CAF** — Operational disruption and risk of issuing invalid DTE

### Subject-of-tax shift errors

1. **Failing to withhold IVA when required** — The designated buyer must withhold and declare the tax
2. **Issuing a regular factura instead of a factura de compra (46)** — The factura de compra is issued by the buyer, not the seller
3. **Failing to declare the withheld amount on the F29** — The withheld IVA must be declared by the withholding agent in the corresponding period
