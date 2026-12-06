---
license: cc-by-4.0
language:
- en
pretty_name: Mornie GLP-1 Telehealth Pricing Index (December 2026)
size_categories:
- n<1K
tags:
- glp-1
- semaglutide
- tirzepatide
- telehealth
- healthcare-pricing
- compounded-medication
- tabular
configs:
- config_name: plans
  default: true
  data_files:
  - split: train
    path: mornie-glp1-pricing-index-2026-12.csv
- config_name: programs
  data_files:
  - split: train
    path: mornie-glp1-providers-2026-12.csv
---

# Mornie GLP-1 Telehealth Pricing Index (December 2026)

Self-pay prices, fees and policies of U.S. online GLP-1 programs for compounded semaglutide and compounded tirzepatide, collected by hand from each program's public web pages. Brand-name self-pay prices (LillyDirect and NovoCare Pharmacy, plus brand-name prices some programs list) are included for reference.

- **Version:** 2026.12 (December 2026 edition), released 2026-12-05
- **Checked:** December 3–4, 2026; prices of the 16 programs on [mornie.health/compare](https://mornie.health/compare) re-checked 2026-12-05 (no regular price had changed)
- **Coverage:** 146 plans from 35 sellers (31 online programs, Mornie's two programs and two manufacturer pharmacies); 33 program records
- **Publisher:** Mornie Health Inc ([mornie.health](https://mornie.health/)). Landing page with downloads: [https://mornie.health/research/glp-1-data](https://mornie.health/research/glp-1-data)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): free to share and adapt, including commercially, with credit

> **Disclosure.** Mornie publishes this dataset and sells compounded semaglutide and tirzepatide, so it competes with the programs listed. Its 8 plan rows are marked `publisher = yes`, follow the same rules as every other row, and are left out of the summary figures below.

## Configurations

| Config | File | Rows | What one row is |
|---|---|---|---|
| `plans` (default) | `mornie-glp1-pricing-index-2026-12.csv` | 146 | One listed plan: price, billing, upfront payment, monthly equivalent, 3/6/12-month cost, fees, dose rules, refund terms, pharmacy disclosure, source URL, date checked |
| `programs` | `mornie-glp1-providers-2026-12.csv` | 33 | One program: billing model, minimum commitment, fees, cancellation and refund terms, pharmacy disclosure and names, state restrictions, sources, date checked |

`mornie-glp1-pricing-index-2026-12.json` holds the same plans plus the edition details, the data dictionary and the summary figures.

```python
from datasets import load_dataset
plans = load_dataset("Morniehealth/glp1-telehealth-pricing", "plans", split="train")
programs = load_dataset("Morniehealth/glp1-telehealth-pricing", "programs", split="train")
```

## Key findings (December 2026)

1. The median month-to-month price is $159 for compounded semaglutide (14 programs, $89 to $299) and $216 for compounded tirzepatide (13 programs, $129 to $399).
2. At programs that list both, compounded tirzepatide costs a median $55 a month more than compounded semaglutide.
3. Prepaying a longer plan lowers the per-month price by a median 34% for semaglutide and 27% for tirzepatide, at the programs that offer longer plans.
4. 7 of 28 programs charge a separate membership fee on top of medication, so their advertised medication price is not the full monthly cost.
5. 9 of 28 programs name the pharmacy that fills prescriptions on their public pages.
6. 4 of 25 programs whose refund terms we read treat payments as final except for medical disqualification.

Figures count the 28 programs rated high or medium confidence, compounded medication and regular prices only. More in the [GLP-1 market report](https://mornie.health/research/glp-1-market-report).

## How the data was collected

- Public pages only: each program's own pricing, plan, terms and refund pages. No accounts, intakes or purchases, so prices shown only inside an intake are missing.
- Prices are recorded exactly as advertised (`advertised_price`), with the amount charged at once and the months it covers. `effective_monthly_usd` is a comparison figure, not a monthly installment.
- Introductory and first-order prices are flagged. Coupon codes and limited-time banners are not counted as regular prices.
- Each program record has a confidence rating; low-confidence records are kept but left out of every median.
- Every row links to its source page and the date it was checked.

Full rules: [research methodology](https://mornie.health/research/methodology).

## Columns: `plans`

| Column | Type | Description |
|---|---|---|
| `provider` | text | Program or seller name as shown on its website. |
| `provider_id` | text | Stable identifier for the program in this dataset. |
| `publisher` | yes/no | yes = Mornie, which publishes this dataset and sells compounded semaglutide and tirzepatide. |
| `medication` | text | Molecule: semaglutide, tirzepatide, or the closest description given. |
| `product_type` | text | Compounded, or brand-name (FDA-approved). The two are different products and are not interchangeable. |
| `plan` | text | Plan, dose band or supply as listed. |
| `term_months` | number | Length of the plan in months, when stated (4-week plans count as 1). |
| `billing` | text | How often the plan is billed, as listed. |
| `advertised_price` | text | Price exactly as advertised, including words such as "from". |
| `introductory_price` | yes/no | yes = a first-order, promotional or limited-time price. |
| `regular_price` | text | Price after the introductory offer, when the program states it. |
| `upfront_payment_usd` | number | Amount charged at once for this plan. Also the minimum commitment for the plan. |
| `effective_monthly_usd` | number | Upfront payment divided by the months covered. A comparison figure, not a monthly installment. |
| `cost_3_months_usd` | number | Cost of 3 months on this plan, bought again at the listed price. Blank when the plan length does not divide 3 months. |
| `cost_6_months_usd` | number | Cost of 6 months on the same basis. |
| `cost_12_months_usd` | number | Cost of 12 months on the same basis. |
| `membership_fee` | text | Membership or program fee, as stated. |
| `consultation_fee` | text | Consultation or provider fee, as stated. |
| `shipping` | text | Shipping cost, as stated. |
| `dose_pricing` | text | Whether the price changes with dose, as stated. |
| `cancellation_and_refund` | text | Short summary of the refund terms. |
| `pharmacy_disclosed` | yes/no | yes = the program names the pharmacy that fills prescriptions on its public pages. |
| `geographic_restrictions` | text | States where the program says it is not available, as stated. |
| `certification_seal` | text | Certification seal shown on the site. Not independently verified. |
| `source_url` | url | Public page the figures were read from. |
| `last_verified` | date | Date the program's public pages were checked (YYYY-MM-DD). |
| `confidence` | text | high or medium = confirmed from public pages; low = not yet confirmed and left out of the summary medians. |
| `notes` | text | Anything else needed to read the row correctly. |

## Columns: `programs`

| Column | Description |
|---|---|
| `provider` | Program name. |
| `provider_id` | Identifier used in the pricing file. |
| `website` | Program website. |
| `categories` | Medications offered, as listed. |
| `billing_model` | How the program bills. |
| `minimum_commitment_usd` | Smallest amount charged at once on any listed compounded plan. |
| `membership_fee` | Membership or program fee. |
| `consultation_fee` | Consultation fee. |
| `shipping` | Shipping cost. |
| `cancellation_terms` | How to cancel and by when. |
| `refund_terms` | Refund rules. |
| `pharmacy_disclosed` | yes/no: pharmacy named on public pages. |
| `pharmacy_names` | Pharmacies named on public pages. |
| `geographic_restrictions` | States excluded, as stated. |
| `certification_seal` | Seal shown on the site (not independently verified). |
| `sources` | Public pages read, separated by spaces. |
| `last_verified` | Date checked. |
| `confidence` | high, medium or low. |

## Limitations

- Prices change often, sometimes weekly; each row is accurate only for the date it was checked.
- Programs that price by dose list starting-dose prices, so costs at higher doses are higher.
- 3-, 6- and 12-month costs assume the listed price and the same dose for the whole period.
- Price says nothing about quality, safety or the care a program provides.
- Compounded medications are not FDA-approved, and the FDA does not review them for safety, effectiveness or quality before they are sold. Compounded and brand-name medications are different products and are not interchangeable.
- This dataset is not medical advice. Only a licensed provider can decide whether a medication is appropriate.

## Versions and corrections

Each edition is published as a new version with its own files, so any figure can be traced to the edition that published it. Found an error? Email care@mornie.health with a link to the public page that shows the correct figure ([corrections policy](https://mornie.health/corrections-policy)).

## Citation

Mornie Health Inc. (2026). *Mornie GLP-1 Pricing Index, December 2026* (version 2026.12) [Data set]. https://mornie.health/research/glp-1-data

```bibtex
@misc{mornie_glp1_pricing_2026_12,
  author    = {{Mornie Health Inc}},
  title     = {Mornie GLP-1 Pricing Index, December 2026},
  year      = {2026},
  version   = {2026.12},
  url       = {https://mornie.health/research/glp-1-data},
  note      = {CC BY 4.0}
}
```
