## Projects

| Project | What it does | Tools |
|---|---|---|
| [Marriott: The Cost of Capital](marriott-cost-of-capital/) | Builds a separate hurdle rate for each Marriott division (lodging 9.2%, restaurants 13.0%, contract services 12.7%) and shows what one company-wide rate would get wrong | Python, MATLAB, Excel |

More projects are added as I finish them.

## About me

I am looking for Summer 2027 internships in quantitative strategies, market risk, derivatives and equity research.

- LinkedIn: [linkedin.com/in/isha-uday-patel-847791329](https://www.linkedin.com/in/isha-uday-patel-847791329)
# Marriott Corporation: The Cost of Capital

Case report for FINA 6431 (Northeastern University, D'Amore-McKim School of Business). The report builds a separate hurdle rate for each of Marriott's three divisions instead of using one company-wide rate, using 1987 data.

**Report:** [Marriott_Case_Report.pdf](Marriott_Case_Report.pdf) ([Word version](Marriott_Case_Report.docx))  
**Excel model:** [Marriott_WACC_Model.xlsx](Marriott_WACC_Model.xlsx) has live formulas for every step (inputs, comparables, divisional WACC, single-rate comparison and a sensitivity sheet with a row you can overwrite).  
**Code:** [wacc.py](wacc.py) (Python) and [wacc.m](wacc.m) (MATLAB) reproduce every rate in the report from the inputs. [figures_standalone.py](figures_standalone.py) draws the extra figures below (one file, no other script needed).

## Result

| | Asset beta | Target debt / value | Cost of equity | Pre-tax cost of debt | WACC (hurdle rate) |
|---|---|---|---|---|---|
| Marriott overall | 0.80 | 60% | 19.87% | 10.25% | **11.39%** |
| Lodging | 0.55 | 74% | 19.52% | 10.05% | **9.23%** |
| Restaurants | 1.01 | 42% | 18.88% | 8.70% | **13.00%** |
| Contract services | 0.96 | 40% | 18.10% | 8.30% | **12.72%** |

A single 11.39% rate would be 2.16 points too high for lodging and 1.61 points too low for restaurants. Marriott would reject good hotel projects and accept restaurant projects that destroy value. Lodging is also the division that produced 51% of 1987 profit.

## Extra figures

![NPV profiles](figures/npv_profile_single_vs_divisional.png)

A single 11.39% rate rejects a good hotel project and accepts a bad restaurant project. The two projects are stylised (level annuities sized to the stated IRRs) to show the mechanism; the hurdle rates come from the model.

![Lodging WACC heatmap](figures/lodging_wacc_tax_leverage_heatmap.png)

Lodging WACC across tax rates and target leverage. The tax shield on 74% debt is what pulls the rate down to 9.23%.

![Contract services weighting](figures/contract_services_weighting.png)

Contract services has no public comparable, so its rate depends on how its beta is backed out of Marriott's.

## Method

1. Unlever each comparable's equity beta: `beta_U = beta_E / (1 + D/E x (1 - t))`
2. Average the asset betas within each division
3. Re-lever at the division's target leverage
4. Cost of equity from CAPM: `R_E = R_f + beta_E x MRP`
5. `WACC = E/V x R_E + D/V x R_D x (1 - t)`

Contract services has no public comparable, so its asset beta is backed out of Marriott's own: Marriott's unlevered beta is a weighted average of the three divisional betas, and the contract services beta is the unknown.

## Key assumptions

- Tax rate: 44.1% (1987 income taxes divided by pre-tax income). A 34% statutory rate is tested as a sensitivity.
- Lodging and Marriott overall use the 30-year Treasury (8.95%) with the 7.43% premium over long-term bonds.
- Restaurants and contract services use the 1-year Treasury (6.90%) with the 8.47% premium over T-bills, to match their shorter asset lives.
- Contract services weights: 1987 sales (base case), with operating profit and identifiable assets as checks.
- Debt beta is assumed to be zero.

## Run it

```
python wacc.py
```

or in MATLAB, with `wacc.m` in the current folder:

```
wacc
```

To redraw the figures: `python figures_standalone.py` (needs `matplotlib` and `numpy`).

The Python version needs nothing beyond the standard library and the MATLAB version needs no toolboxes. The script prints the base case, the contract services weighting check (Table 8) and the sensitivity rows that depend only on these inputs. Operating profit weights give 13.57% here against 13.58% in the report because the report rounds the weights.

The revenue-weighted beta row and the two market risk premium window rows of the report's sensitivity table are not in the script or the Excel model, because they need data that is not reproduced here.

## Data

All figures come from the case exhibits. The case text and exhibits are not included in this repository.
