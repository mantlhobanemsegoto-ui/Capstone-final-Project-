# Sizwe Coffee Capstone Project

## Project overview

This capstone analyses Sizwe Coffee's FY2024 and FY2025 commercial performance and recommends how the business should deploy a staged R5 million investment.

The project follows the full analytical story:


Business problem
Data model and controls
SQL preparation
Python analysis
Power BI reporting
Venture model
Board recommendation


The analysis focuses on four management questions:

1. Why did gross margin decline despite revenue growth?
2. Where is cash tied up in receivables?
3. Which channel creates the stronger economic contribution after service and financing costs?
4. Should the board approve the proposed R5 million Subscription growth venture?

---

## Executive conclusion

The analysis recommends a **staged R5 million investment in Subscription growth**.

- Release **R2.5 million** for a 90-day pilot.
- Release the remaining **R2.5 million** only if economic margin remains at least **30%**.
- Customer-acquisition payback must remain within **nine months**.
- Monitor fulfilment capacity, churn, customer economics and cash exposure before scaling.

### Headline findings

| Measure | Result |
|---|---:|
| FY2025 revenue | R480,000,023.35 |
| FY2025 gross profit | R158.42M |
| FY2025 gross margin | 33.0% |
| FY2024 gross margin | 34.69% |
| Gross-margin decline | 1.69 percentage points |
| FY2025 economic contribution | R145.50M |
| FY2025 economic margin | 30.3% |
| FY2025 outstanding receivables | R88.60M |
| Wholesale share of outstanding AR | 99.2% |
| FY2025 weighted days to pay | 59.5 days |
| Wholesale FY2025 weighted days to pay | 83.5 days |
| Three-year venture net benefit | R27.54M |
| Base Subscription economic margin | 32.8% |
| Investment payback | During Year 2 |

---

## Repository structure


Capstone-final-Project/

README.md

01_ERD/
   Sizwe_Coffee_ERD.pdf

02_SQL/
   02_analysis.sql
   

03_Python/
   03_analysis.ipynb

04_Model/
   04_model.xlsx

05_PowerBI/
   05_pack.pbix
   exports/
01_channel_performance.csv
02_product_mix.csv
03_receivables_by_channel_FY24_FY25.csv
04_customer_economics.csv
08_venture_case.csv
       09_investment_allocation.csv

06_Board_Paper/
   06_board_paper.pdf

07_Presentation/
    07_presentation.pdf


The final submission folder must contain the seven required deliverables using the exact assignment naming convention.

---

## Deliverables

### 01_ERD

**Purpose:** Documents the data model used for the analysis.

The ERD includes:

- Primary and foreign keys
- One-to-many relationships
- Cardinality
- Table grain
- Core fact and dimension tables
- Scope and data-quality notes

Core dimensions:

- Customers
- Products
- Representatives

Core facts:

- Sales lines
- Accounts receivable
- Representative visits

A clean representative-visits view was created because the uploaded source table included unrelated order and vendor records. The validated view contains 9,400 unique visits.

---

### 02_analysis.sql

**Purpose:** Provides the complete, reproducible Databricks SQL analysis in phase order.

Main sections:

1. Environment and source-table inspection
2. Row counts and missing-value checks
3. Duplicate-key tests
4. Representative-visit cleaning
5. Join-integrity and unmatched-record testing
6. FY2025 revenue control
7. Gold dimensions and facts
8. Channel and product-line analysis
9. Receivables analysis
10. Customer economic contribution
11. Power BI reporting views
12. Venture-case views and controls

#### Databricks schemas


Source schema: default
Gold schema:   sizwe_gold


#### Revenue control


Expected FY2025 revenue: R480,000,023.35
Calculated FY2025 revenue: R480,000,023.35
Difference: R0.00
Status: PASS


#### Gold tables


sizwe_gold.dim_customer
sizwe_gold.dim_product
sizwe_gold.dim_rep
sizwe_gold.fact_sales
sizwe_gold.fact_ar
sizwe_gold.fact_visits


#### Reporting views


sizwe_gold.vw_channel_performance
sizwe_gold.vw_product_mix
sizwe_gold.vw_receivables_by_channel
sizwe_gold.vw_customer_economics
sizwe_gold.vw_venture_case
sizwe_gold.vw_investment_allocation

---

### 03_analysis.ipynb

**Purpose:** Provides the runnable Google Colab/Python analysis with visible outputs.

The notebook includes:

- Sizwe consolidated data set Excel workbook upload and sheet profiling
- Data-type, duplicate and missing-value checks
- Sales, product and customer joins
- FY2025 revenue control
- Channel and product-line margin analysis
- Receivables analysis
- Economic-contribution analysis
- Gross-margin decline decomposition
- R5 million venture case
- Annual and cumulative payback chart
- Downside, base and upside scenario analysis

#### Margin decomposition

| Driver | Percentage-point effect |
|---|---:|
| Product mix and volume | -1.70 |
| Price and discount | -0.02 |
| Unit cost | +0.03 |
| **Total movement** | **-1.69** |

The result shows that product mix and volume explain almost the entire margin decline. FY2025 growth was concentrated in Bulk Commercial, which generated approximately R161.5 million at only 19.9% gross margin. Discount rates remained broadly stable.

#### Notebook instructions

1. Open the notebook in Google Colab.
2. Select **Runtime > Restart session and run all**.
3. Upload the original Sizwe Coffee Excel workbook when prompted.
4. Confirm that all cells run without errors.
5. Keep all outputs visible when saving the final notebook.

---

### 04_model.xlsx

**Purpose:** Provides an editable financial model for the R5 million venture case.

Worksheets:


01_Assumptions
02_Investment_Allocation
03_Base_Case
04_Scenarios
05_Payback
06_Risks_and_Gates


#### Model conventions

- Blue text with yellow fill: editable assumptions
- Green text: links to other worksheets
- Black text: calculated formulas

#### Investment allocation

| Investment area | Amount | Share |
|---|---:|---:|
| Customer acquisition and retention | R2.2M | 44% |
| Fulfilment and technology | R1.3M | 26% |
| Working capital | R1.0M | 20% |
| Contingency reserve | R0.5M | 10% |
| **Total** | **R5.0M** | **100%** |

#### Base-case assumptions

| Year | Incremental revenue | Economic margin | Fixed operating cost | Net benefit |
|---|---:|---:|---:|---:|
| Year 1 | R20.0M | 32.8% | R1.8M | R4.76M |
| Year 2 | R35.0M | 32.8% | R2.3M | R9.18M |
| Year 3 | R50.0M | 32.8% | R2.8M | R13.60M |

Three-year totals:


Incremental revenue: R105.00M
Net benefit:         R27.54M
Payback:             During Year 2


The future revenue, cost and margin values are scenario assumptions, not guaranteed forecasts.

---

### 05_pack.pbix

**Purpose:** Provides the interactive Power BI decision-support pack.

Report pages:

1. **Executive Summary**
   - Revenue
   - Gross profit
   - Outstanding receivables
   - Economic contribution
   - Channel comparison
   - Customer-level detail

2. **Margin Analysis**
   - Gross margin
   - Economic margin
   - Channel comparison
   - Customer-segment economics

3. **Receivables Analysis**
   - FY2025 outstanding AR
   - Total invoiced
   - Weighted days to pay
   - Late-invoice rate
   - Outstanding AR by channel
   - FY2024 versus FY2025 collection time

4. **Product and Margin Drivers**
   - Product-line gross margin
   - Revenue mix
   - Weighted discount rate
   - Bulk Commercial revenue and margin

5. **R5 Million Venture Case**
   - Investment allocation
   - Three-year incremental revenue
   - Net benefit
   - Economic margin
   - Annual and cumulative benefit
   - R5 million payback threshold
   - Stage gates

#### Power BI controls

- FY2025 revenue must reconcile to R480,000,023.35.
- FY2025 outstanding AR must reconcile to R88,599,406.09.
- The R5 million allocation must total exactly R5,000,000.
- Fields from disconnected summary tables must not be mixed within the same visual.

---

### 06_board_paper.pdf

**Purpose:** Provides the board with a concise decision document of no more than four pages.

The board paper covers:

1. Decision required
2. Commercial diagnosis
3. Margin and cash findings
4. Proposed Subscription venture
5. Three-year value case
6. Risks and controls
7. 90-day implementation plan
8. Proposed board resolution

#### Final numerical controls

Before PDF export, confirm:


Year 1 net benefit:        R4.76M
Year 2 net benefit:        R9.18M
Year 3 net benefit:        R13.60M
Year 2 cumulative benefit: R13.94M
Year 3 cumulative benefit: R27.54M


The label `83.5 days` should be described as **Wholesale weighted days to pay**, while the company-wide FY2025 weighted result is 59.5 days.

---

### 07_presentation.pdf

**Purpose:** Supports the 15-minute board presentation.

Recommended presentation flow:

1. Decision required
2. Business problem and data controls
3. FY2025 revenue and profitability
4. Gross-margin decline and decomposition
5. Receivables and cash conversion
6. Economic contribution by channel
7. R5 million investment allocation
8. Payback and scenario analysis
9. Risks and stage gates
10. Board resolution

---

## Tools used

| Tool | Purpose |
|---|---|
| Draw.io | Entity relationship diagram |
| Databricks SQL | Data preparation, controls and Gold reporting layer |
| Google Colab / Python | Analytical validation, decomposition and scenario testing |
| Microsoft Power BI | Interactive reporting and decision visuals |
| Microsoft Excel | venture model and assumptions |
| Microsoft PDF | Board paper authoring |
| GitHub | Version control and submission organisation |

---

## Data-quality controls

The following checks were completed:

- Source row counts
- Duplicate primary or composite keys
- Missing values
- Unmatched join keys
- Sales-line to order, product and customer integrity
- Customer and order relationships to representatives
- AR-ledger relationship to customers
- Representative-visit cleaning and validation
- FY2025 revenue reconciliation
- Gold-layer row-count validation
- Investment-allocation control

Core validated row counts:

| Table | Rows |
|---|---:|
| Customers | 1,400 |
| Products | 23 |
| Sales orders | 48,144 |
| Sales lines | 168,172 |
| AR ledger | 48,144 |
| Representatives | 18 |
| Clean representative visits | 9,400 |

---

## Key analytical findings

### Revenue and margin

- FY2025 revenue is R480.0 million.
- Gross margin declined from 34.69% to 33.00%.
- Product mix and volume reduced margin by 1.70 percentage points.
- Discount and price effects were immaterial at -0.02 percentage points.
- Unit cost improved margin by 0.03 percentage points.

### Product mix

- Bulk Commercial grew to approximately R161.5 million.
- Bulk Commercial generated only 19.9% gross margin.
- Growth shifted toward the lowest-margin product line.

### Receivables

- FY2025 outstanding AR is R88.60 million.
- Wholesale holds approximately 99.2% of the balance.
- Wholesale collection time increased from 57.1 days to 83.5 days.
- Subscription remained close to four days.

### Channel economics

Economic contribution was calculated as:


Gross profit
- Receivables funding cost
- Representative-visit cost
= Economic contribution


Assumptions:


Annual receivables funding rate: 12%
Representative-visit cost:R750 per visit


Subscription retains the stronger economic margin and is therefore the recommended growth channel.

---

## Venture decision

### Recommendation

Approve a staged R5 million Subscription growth venture.

### Funding gates


Initial release: R2.5M for a 90-day pilot
Gate 2 release:  R2.5M after evidence review
Economic margin: At least 30%
Acquisition payback: Nine months or less


### Key risks

1. Customer acquisition cost exceeds plan.
2. Fulfilment capacity fails at scale.
3. Product mix shifts toward low-margin products.
4. Wholesale cash exposure continues to worsen.

---

## Reproduction instructions

### Databricks SQL

1. Load the source tables into the `default` schema.
2. Upload capstone combined SQL 2026 12 08 20_43_29 HTML and run it
3. Confirm all controls return `PASS`.
4. Confirm the Gold tables and reporting views exist under `sizwe_gold`.

### Google Colab

1. Open `03_analysis.ipynb`.
2. Restart and run all cells.
3. Upload the sizwe consolidated data set Excel workbook when prompted.
4. Confirm all outputs and charts are visible.

### Excel venture model

1. Open `04_model.xlsx` in Microsoft Excel.
2. Allow workbook calculation.
3. Edit only the blue/yellow assumption cells.
4. Confirm the allocation control is `PASS`.
5. Review scenario and payback outputs.

### Power BI

1. Open `05_pack.pbix` in Power BI Desktop, or open the published Power BI report.
2. Refresh the semantic model if required.
3. Confirm the revenue, receivables and investment controls.
4. Review the five report pages in sequence.



##Author

Mantlhobane Maeve Segoto




