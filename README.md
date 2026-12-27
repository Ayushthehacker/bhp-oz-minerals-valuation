# BHP's acquisition of OZ Minerals: M&A valuation

Did BHP pay a fair price? This Excel model values OZ Minerals mine by mine as of 22 December 2022, the day the
A$28.25-a-share deal was signed (enterprise value about A$9.6bn, 49.3% premium).

![Valuation summary](valuation_summary.png)

## Result

**BHP paid a full price.** The offer sits above the model's stand-alone fair-value range of A$20.04 to A$27.77 a share,
and inside the range only once synergies are added.

| Measure (base case) | Result |
|---|---:|
| Net asset value per share | A$21.36 |
| DCF value per share | A$22.22 |
| Offer price / NAV | 1.32x |
| Offer EV / last-twelve-month EBITDA | 10.0x |
| Share of the A$3.1bn premium covered by risk-adjusted synergies | 9% |
| Break-even long-term copper price, with synergies | US$4.26/lb |
| Copper price at signing (December 2022 average) | US$3.80/lb |

For comparison, the independent expert (Grant Samuel, March 2023) valued the shares at A$27.37 to A$30.47. On the
expert's price assumptions this model gives A$24.78.

## What is in the workbook

| Tabs | Contents |
|---|---|
| 1 to 3 | Summary and verdict, deal terms, historical financials |
| 4 to 6 | Mine-level operating model for four assets, price decks, DCF and NAV |
| 7 to 8 | Six listed peers, precedent transactions and 21 copper deals by P/NAV |
| 9 to 12 | Synergies, assumptions, sensitivities, returns and EPS effect |
| 13 to 15 | Hindsight review, source log, integrity checks |

Change the copper price deck (five options), the synergy case (three) or the resource-extension switch at the top of
`10_Assumptions`, and every tab updates. All results are live formulas.

## Limitations

- The risk-free rate, beta, market risk premium, royalty rates, metal payability and some unit costs are judgements,
  not sourced inputs. `10_Assumptions` labels each one, and `14_Sources` lists what still needs a primary source.
- Some operating inputs, such as full-year 2022 unit costs, were published after signing. `13_Hindsight` explains which.
- Many sources were read as extracts and should be checked against the full documents.

Built from public information for educational purposes. Not investment advice.
