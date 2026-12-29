# Marico buys Emami: M&A accretion / dilution model

**The deal is hypothetical and none has been announced. The company figures come from published filings and market data. The premium, payment mix, interest rates, fees and savings are my assumptions. This is not investment advice.**

The question: if Marico bought all of Emami, would Marico's earnings per share (EPS) go up or down?

## Answer

At a 25% premium (₹510 per share, ₹21,892 crore in total), paid 10% in cash, 20% with new debt and 70% in Marico shares:

| FY26, full year, no savings counted | Emami taxed normally (base case) | Emami profit as reported |
|---|---|---|
| Marico EPS on its own | ₹13.55 | ₹13.55 |
| Combined EPS | ₹12.98 | ₹13.90 |
| Change | **-4.2%, dilutive** | **+2.6%, accretive** |

The two columns disagree because of tax. Emami paid only about 8% tax in FY26 thanks to tax credits. In the first half of FY27 its rate was about 27%, and the company says it is returning to about 25%. Using the reported profit would flatter the deal, so the base case uses a normal rate.

With normal tax, the deal needs about ₹112 crore of yearly cost savings to leave EPS unchanged. That is about 3% of Emami's revenue.

### The payment mix matters most

| Cash / debt / shares | EPS change, base case | Can it be done? |
|---|---|---|
| 0 / 0 / 100 | +10.3% | Yes |
| 10 / 0 / 90 | +6.7% | Yes |
| **10 / 20 / 70** | **-4.2%** | **Yes** |
| 10 / 40 / 50 | -15.9% | No, debt just over 3.0x EBITDA |
| 10 / 60 / 30 | -28.4% | No, too much debt |
| 0 / 100 / 0 | -50.7% | No, too much debt |
| 100 / 0 / 0 | -30.8% | No, not enough cash |

Marico trades at about 71 times earnings and would pay about 34 times for Emami, so its own shares are the cheapest way to pay. Debt costs about 6.4% after tax, while Emami earns only about 2.9% on the price paid.

![Summary tab of the workbook](docs/summary.png)

## Files

- `marico-emami-merger-model.xlsx`: the model, with live formulas
- `marico-emami-merger-model.pdf`: the same tabs as a PDF

Start on the Summary tab. To test your own deal, change the blue numbers on the Inputs tab.

## Why these two companies

Both sell everyday consumer goods in India, including hair oil and personal care. Emami's market value is about 14% of Marico's, so the deal is large enough to matter but still possible to imagine. Their P/E ratios are far apart, which makes the effect of the payment mix easy to see.

## Main assumptions

- 25% premium, 8.5% interest on new debt, and 6.5% return lost on cash spent
- 25.168% tax on deal effects and on Emami's normalised profit
- 15% of the excess price goes to assets that wear out over 20 years
- Deal fees of 1% of the price. They are one-off, so they are left out of the headline. With them, first-year EPS change is -15.3% in the base case.
- Cost savings are left out of the headline. The Projection tab phases them in.

## Limits

- Share prices are fixed at 23 December 2026 and have moved since.
- 100% is bought in one step. A real deal would need shareholder, SEBI and competition approval.
- Marico's cash is as at 30 September 2026. It bought more of Plix in October, so less cash may be available now.
- The write-up of Emami's assets is a guess. A real deal needs a valuer.
- Emami's net assets are from 31 March 2026, less the buyback finished in October. Profit and dividends since then are not included.
- The forecast is simple: last year's seasonal pattern, then 10% yearly growth.
- EPS is not value. An accretive deal can still be overpriced.

## Possible future updates

- **Refresh the prices.** Update both share prices and Marico's cash after the next quarterly results.
- **Test Marico's share price.** Add a table showing how EPS changes if its price falls, since most of the deal is paid in shares.
- **Combine the balance sheets.** Add a full balance sheet for the two companies after the deal.
- **Repay the debt.** Let the forecast use yearly cash flow to pay down the loan, instead of keeping it flat.
- **Check the value.** Add a DCF of Emami to test whether ₹510 a share is a fair price.

## Sources

Share prices are the 23 December 2026 close, with Marico rounded to the nearest rupee. The price pages are live, so they now show later prices. Every input has its source beside it in the workbook.

1. [Marico FY26 results](https://nsearchives.nseindia.com/corporate/marico_05052026141602_Seint.pdf)
2. [Marico H1 FY27 results](https://nsearchives.nseindia.com/corporate/marico_02112026153942_Outcome.pdf)
3. [Marico Annual Report FY26](https://marico.com/investorspdf/Marico_Annual_Report_FY26.pdf)
4. [Emami FY26 results](https://nsearchives.nseindia.com/corporate/EMAMILTD2_21052026135901_Outcome_of_BM_Q4_Final_signed.pdf)
5. [Emami Q2 FY27 presentation](https://nsearchives.nseindia.com/corporate/EMAMILTD2_05112026135709_Press_Release_and_Investor_Presentation_Q2_signed.pdf)
6. [Emami buyback closure](https://nsearchives.nseindia.com/corporate/EMAMILTD2_09102026195638_SE_Intimation_Closure_of_Buyback.pdf)
7. Prices and share count: [Screener](https://www.screener.in/company/MARICO/consolidated/), [Investing.com](https://in.investing.com/equities/marico-historical-data), [Yahoo Finance](https://finance.yahoo.com/quote/EMAMILTD.NS/), [Emkay](https://www.emkayglobal.com/company-info/shareholding/marico-ltd)
8. Interest rates: [GWC India](https://www.gwcindia.in/blog/rbi-december-2026-monetary-policy-investor-impact/), [India Macro Indicators](https://indiamacroindicators.co.in/economic-indicators/10-year-credit-spread-aaa-rated-bonds-g-sec)

The method follows rareliquid's [How to Build Accretion Dilution Models](https://www.youtube.com/watch?v=LK4e89zC7oI).
