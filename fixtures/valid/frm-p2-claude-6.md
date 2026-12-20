```json
{
  "format": "domcq/1",
  "exam": "frm-p2",
  "set": "FRM Exam Part II practice – Mixed syllabus set 6",
  "questions": [
    {
      "stem": "A risk manager estimates the 1-day 95% expected shortfall (ES) of a trading portfolio using historical simulation with 100 daily P&L observations. The five largest losses in the sample are USD 9.0 million, USD 7.0 million, USD 6.0 million, USD 5.0 million and USD 4.0 million, and the sixth largest loss is USD 3.5 million. If ES is estimated as the average of the losses in the worst 5% of outcomes, the 95% ES is closest to:",
      "options": [
        "USD 4.0 million",
        "USD 5.0 million",
        "USD 5.6 million",
        "USD 6.2 million"
      ],
      "answer": "D",
      "explanation": "With 100 observations, the worst 5% of outcomes are the five largest losses. ES is the average of these tail losses: (9.0 + 7.0 + 6.0 + 5.0 + 4.0) / 5 = USD 6.2 million. Unlike VaR, which only marks the tail cutoff, ES measures the average size of losses once the tail is reached, which is why it is coherent and sensitive to tail shape.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "VaR and other risk measures",
      "difficulty": "medium",
      "source": "Market Risk Measurement and Management: estimating market risk measures, historical simulation estimates of VaR and expected shortfall"
    },
    {
      "stem": "A trader observes that implied volatilities of equity index options vary systematically with strike price for a given maturity. Which of the following statements most accurately describes the typical pattern and its implication?",
      "options": [
        "Implied volatility is higher for low-strike options, consistent with a fatter left tail than the lognormal distribution",
        "Implied volatility is higher for high-strike options, consistent with a fatter right tail than the lognormal distribution",
        "Implied volatility is the same for all strikes, consistent with the lognormal assumption of Black-Scholes-Merton",
        "Implied volatility is lowest for low-strike options, consistent with leverage reducing the risk of large declines"
      ],
      "answer": "A",
      "explanation": "Equity options typically show a volatility skew in which implied volatility falls as the strike price rises. This means out-of-the-money puts are priced relatively expensively, so the implied distribution has a heavier left tail and a thinner right tail than the lognormal. Explanations include leverage (falling equity prices raise leverage and volatility) and crashophobia.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Volatility: smiles and term structures",
      "difficulty": "medium",
      "source": "Market Risk Measurement and Management: volatility smiles, equity volatility skew and implied distributions"
    },
    {
      "stem": "Which of the following statements about the Cox-Ingersoll-Ross (CIR) short-rate model, compared with the Vasicek model, is correct?",
      "options": [
        "Vasicek short-rate volatility rises with the square root of the rate level, so negative rates cannot occur",
        "CIR has no mean reversion, so the short rate follows a random walk with a constant drift",
        "CIR basis-point volatility rises with the square root of the short rate, which keeps the rate from becoming negative",
        "CIR and Vasicek both assume a constant basis-point volatility and differ only in their drift terms"
      ],
      "answer": "C",
      "explanation": "In the CIR model the volatility term is sigma times the square root of r, so basis-point volatility shrinks as rates approach zero and the short rate cannot become negative. Both CIR and Vasicek are mean-reverting, but Vasicek uses a constant basis-point volatility, which allows negative rates. The CIR specification also matches the observation that rate volatility tends to rise with the level of rates.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Term structure models of interest rates",
      "difficulty": "medium",
      "source": "Market Risk Measurement and Management: the art of term structure models, volatility and distribution (CIR and lognormal models)"
    },
    {
      "stem": "Under the Fundamental Review of the Trading Book (FRTB) internal models approach, which of the following best describes the main risk measure used for capital?",
      "options": [
        "VaR at 99% over a uniform 10-day horizon, supplemented by a separate stressed VaR",
        "Expected shortfall at 99% over a uniform 10-day horizon, calibrated to current market data",
        "VaR at 97.5% over a one-day horizon, scaled to 10 days with the square-root-of-time rule",
        "Expected shortfall at 97.5%, calibrated to a stress period, with liquidity horizons of 10 to 120 days"
      ],
      "answer": "D",
      "explanation": "FRTB replaced the Basel 2.5 combination of 99% VaR and stressed VaR with a single expected shortfall measure at 97.5% confidence, calibrated to a period of significant stress. ES captures tail severity that VaR ignores. FRTB also assigns risk factors to liquidity horizons of 10, 20, 40, 60 or 120 days rather than assuming every position can be exited in 10 days.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Fundamental Review of the Trading Book (FRTB)",
      "difficulty": "easy",
      "source": "Market Risk Measurement and Management: Fundamental Review of the Trading Book, expected shortfall and liquidity horizons"
    },
    {
      "stem": "A bank has a USD 10 million loan exposure to a corporate borrower. The one-year probability of default is 2% and the expected recovery rate in default is 60%. Assuming exposure at default equals the current exposure, the one-year expected loss is closest to:",
      "options": [
        "USD 8,000",
        "USD 80,000",
        "USD 120,000",
        "USD 200,000"
      ],
      "answer": "B",
      "explanation": "Expected loss equals EAD x PD x LGD, where LGD is one minus the recovery rate. Here LGD = 1 - 0.60 = 40%, so EL = 10,000,000 x 0.02 x 0.40 = USD 80,000. Using the recovery rate in place of LGD gives USD 120,000, and ignoring LGD altogether gives USD 200,000.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Expected and unexpected loss",
      "difficulty": "easy",
      "source": "Credit Risk Measurement and Management: expected loss as the product of PD, LGD and EAD"
    },
    {
      "stem": "A bank estimates unilateral CVA on a two-year derivative position using the approximation CVA = LGD x sum of (discounted expected exposure x marginal default probability) over annual buckets. Discounted expected exposure is USD 5 million in year 1 and USD 4 million in year 2. The counterparty's marginal default probability is 1.0% in year 1 and 1.5% in year 2, and the expected recovery rate is 40%. The CVA is closest to:",
      "options": [
        "USD 44,000",
        "USD 54,000",
        "USD 66,000",
        "USD 110,000"
      ],
      "answer": "C",
      "explanation": "The sum of discounted EE times marginal PD is 5,000,000 x 0.010 + 4,000,000 x 0.015 = 50,000 + 60,000 = 110,000. Multiplying by LGD = 1 - 0.40 = 0.60 gives CVA of USD 66,000. CVA is the expected cost of counterparty default, so it depends on exposure, the timing of default and the loss severity, not on exposure alone.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Counterparty risk",
      "difficulty": "medium",
      "source": "Credit Risk Measurement and Management: credit value adjustment (CVA) formula using expected exposure and default probabilities"
    },
    {
      "stem": "An investor has sold protection on the equity tranche of a synthetic CDO referencing a portfolio of corporate names. Holding each name's default probability and the portfolio's expected loss constant, an increase in default correlation among the names will most likely:",
      "options": [
        "Increase the value of the position, because losses become concentrated in fewer but more extreme scenarios",
        "Decrease the value of the position, because a higher number of defaults is expected across the portfolio",
        "Leave the value of the position unchanged, because the expected loss on the whole portfolio is unchanged",
        "Decrease the value of the position, because the equity tranche absorbs more loss in high-correlation states"
      ],
      "answer": "A",
      "explanation": "Higher default correlation widens the loss distribution: the chance of very few defaults rises, and so does the chance of many defaults together. The equity tranche absorbs only the first losses, so its expected loss falls when the probability of few or no defaults increases, while senior tranches become riskier. A protection seller on the equity tranche is long credit risk, so the position gains value as correlation rises.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Structured finance and securitization",
      "difficulty": "hard",
      "source": "Credit Risk Measurement and Management: structured credit, tranche sensitivity to default correlation"
    },
    {
      "stem": "Under the Merton model, a firm has asset value of USD 100 million, a single zero-coupon debt obligation with face value of USD 80 million due in one year, asset volatility of 25% per year and expected asset return of 8% per year. The distance to default at the one-year horizon is closest to:",
      "options": [
        "0.80",
        "0.89",
        "1.09",
        "1.34"
      ],
      "answer": "C",
      "explanation": "Distance to default = [ln(V/D) + (mu - sigma^2/2)T] / (sigma x sqrt(T)) = [ln(100/80) + (0.08 - 0.03125)] / 0.25 = (0.2231 + 0.0488) / 0.25, which is about 1.09. The term ln(V/D) measures how far assets are above the default point, and the drift adjusted by -sigma^2/2 moves that cushion forward to the horizon. Ignoring the drift gives 0.89, and adding sigma^2/2 instead of subtracting it gives 1.34.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Default risk: quantitative methodologies",
      "difficulty": "hard",
      "source": "Credit Risk Measurement and Management: Merton model, distance to default and probability of default"
    },
    {
      "stem": "Which of the following statements about the Basel III standardized approach (SA) for operational risk capital is correct?",
      "options": [
        "The business indicator component applies marginal coefficients that decline as the business indicator increases",
        "The internal loss multiplier always equals one, so a bank's own loss history never affects its capital",
        "Capital is based on internal models of the loss distribution calibrated to a 99.9% confidence level",
        "The loss component equals 15 times the bank's average annual operational losses over the previous 10 years"
      ],
      "answer": "D",
      "explanation": "In the SA, the loss component (LC) is 15 times average annual operational risk losses over the previous 10 years. The LC enters the internal loss multiplier, which scales the business indicator component up or down depending on the bank's loss history. The marginal coefficients rise with the business indicator (12%, 15%, 18%), and the SA replaced the internal-model-based AMA.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Regulation and the Basel Accords",
      "difficulty": "medium",
      "source": "Operational Risk and Resilience: Basel III finalising post-crisis reforms, standardised approach for operational risk (BIC, LC, ILM)"
    },
    {
      "stem": "A business unit generates annual revenue of USD 50 million and operating costs of USD 15 million. Its expected credit loss is USD 10 million and it is allocated economic capital of USD 100 million, which earns a risk-free return of 4%. Ignoring taxes, the unit's RAROC is closest to:",
      "options": [
        "25%",
        "29%",
        "35%",
        "39%"
      ],
      "answer": "B",
      "explanation": "RAROC = (revenue - costs - expected loss + return on economic capital) / economic capital = (50 - 15 - 10 + 4) / 100 = 29%. Expected loss is deducted because it is a cost of doing business, priced into the product, while unexpected loss is covered by economic capital in the denominator. The return earned on the capital itself is added because that capital is invested in risk-free assets.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Risk-adjusted return on capital (RAROC)",
      "difficulty": "medium",
      "source": "Operational Risk and Resilience: RAROC calculation and risk-adjusted performance measurement"
    },
    {
      "stem": "According to the Basel Committee's Principles for Operational Resilience, which of the following is the most appropriate approach for a bank?",
      "options": [
        "Identify critical operations and set a tolerance for disruption, assuming severe but plausible disruptions will occur",
        "Seek to prevent all disruptions by maximizing control redundancy, making recovery planning unnecessary",
        "Limit resilience work to IT systems, since people, processes and third parties are covered by other frameworks",
        "Test business continuity plans only after an actual incident, to avoid disrupting normal business operations"
      ],
      "answer": "A",
      "explanation": "The principles accept that disruptions will happen and focus on the bank's ability to keep delivering critical operations through them. Banks should map the interconnections and dependencies of critical operations, including people, processes, technology and third parties, and set a tolerance for disruption. They should then test their ability to stay within that tolerance under severe but plausible scenarios.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Cyber-resilience and operational resilience",
      "difficulty": "easy",
      "source": "Operational Risk and Resilience: BCBS Principles for Operational Resilience (2021), tolerance for disruption and critical operations"
    },
    {
      "stem": "Under the US supervisory guidance on model risk management (SR 11-7), which of the following is one of the core elements of a comprehensive model validation framework?",
      "options": [
        "Approval of the model solely by the business unit that developed and uses it",
        "Replacing all vendor models annually so that no model remains in use for long",
        "Outcomes analysis, such as backtesting model outputs against actual results",
        "Confirming that model outputs match the prior expectations of the model's owner"
      ],
      "answer": "C",
      "explanation": "SR 11-7 names three core elements of validation: evaluation of conceptual soundness, ongoing monitoring, and outcomes analysis, which includes backtesting. Validation should provide effective challenge by competent, independent parties, so approval only by the developing unit or checks against the owner's expectations are not enough. Vendor models are validated, not replaced on a fixed schedule.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Model risk and model validation",
      "difficulty": "easy",
      "source": "Operational Risk and Resilience: SR 11-7 Supervisory Guidance on Model Risk Management, elements of comprehensive validation"
    },
    {
      "stem": "A bank holds Level 1 assets of USD 100 million, Level 2A assets of USD 40 million and Level 2B assets of USD 20 million at market value, all eligible as high-quality liquid assets. The Level 2A haircut is 15% and the Level 2B haircut is 50%, and no composition cap is binding. Total net cash outflows over the next 30 calendar days under the LCR stress scenario are USD 120 million. The bank's liquidity coverage ratio is closest to:",
      "options": [
        "83%",
        "120%",
        "128%",
        "133%"
      ],
      "answer": "B",
      "explanation": "Stock of HQLA after haircuts = 100 + 40 x 0.85 + 20 x 0.50 = 100 + 34 + 10 = USD 144 million, so LCR = 144 / 120 = 120%. Haircuts reflect the lower liquidity value of Level 2 assets under stress. Using market values without haircuts would overstate the ratio at 133%.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Liquidity risk principles and metrics",
      "difficulty": "medium",
      "source": "Liquidity and Treasury Risk: Basel III liquidity coverage ratio, HQLA levels and haircuts"
    },
    {
      "stem": "A bank uses matched-maturity funds transfer pricing (FTP). Its lending unit originates a five-year fixed-rate loan. Which of the following transfer rates should the lending unit most appropriately be charged?",
      "options": [
        "The overnight funding rate, so the lending unit keeps the interest rate risk of the maturity mismatch",
        "The bank's average cost of all funds, so all business lines share one pooled transfer rate",
        "The deposit rate paid to retail customers, so the lending margin reflects deposit pricing",
        "A five-year matched-maturity rate plus a liquidity premium, moving rate and liquidity risk to treasury"
      ],
      "answer": "D",
      "explanation": "Matched-maturity FTP charges each asset a rate taken from the funding curve at the asset's own maturity and repricing profile, plus a term liquidity premium. This moves interest rate and liquidity risk to the central treasury, where it can be managed, and isolates the lending unit's credit and commercial margin. Pooled or overnight rates misprice long-term assets and can encourage too much maturity transformation.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Funds transfer pricing",
      "difficulty": "medium",
      "source": "Liquidity and Treasury Risk: funds transfer pricing, matched-maturity approach and liquidity premium"
    },
    {
      "stem": "A Japanese bank funds US dollar assets by borrowing yen and swapping them into dollars with a three-month FX swap. The three-month USD/JPY cross-currency basis, quoted as a spread on the yen leg, is -50 basis points. Which of the following statements is most accurate?",
      "options": [
        "Synthetic dollar funding via the swap costs roughly 50 bp a year more than covered interest parity implies, a premium for dollars",
        "Synthetic dollar funding via the swap costs roughly 50 bp a year less than covered interest parity implies, so the swap is cheaper",
        "The basis shows an excess supply of dollars in the swap market and a premium paid by those who need yen funding",
        "The basis reflects only the bank's own credit spread and disappears once both parties post collateral on the swap"
      ],
      "answer": "A",
      "explanation": "A negative basis on the non-dollar leg means the party swapping yen into dollars receives the yen rate minus 50 bp while paying the dollar rate, so synthetic dollar funding costs more than covered interest parity implies. This is a deviation from CIP that has persisted since 2008, driven by strong demand for dollar hedging and funding together with limits on arbitrage from bank balance sheet constraints. Because swaps are collateralized, the basis is not explained by counterparty credit risk alone.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Cross-currency funding",
      "difficulty": "hard",
      "source": "Liquidity and Treasury Risk: cross-currency funding, covered interest parity deviations and the cross-currency basis"
    },
    {
      "stem": "An active equity manager has an information coefficient of 0.05 and makes 100 independent active bets per year. Using the fundamental law of active management, the manager's expected information ratio is closest to:",
      "options": [
        "0.25",
        "0.50",
        "1.00",
        "5.00"
      ],
      "answer": "B",
      "explanation": "The fundamental law states that IR is approximately IC x sqrt(BR), where BR is breadth, the number of independent bets per year. Here IR = 0.05 x sqrt(100) = 0.05 x 10 = 0.50. Skill per bet and the number of independent bets both matter, but breadth enters through its square root, so it must quadruple to double the IR.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Portfolio construction",
      "difficulty": "easy",
      "source": "Risk Management and Investment Management: fundamental law of active management, information coefficient and breadth"
    },
    {
      "stem": "A portfolio has a 99% one-day VaR of USD 10 million. One position makes up 30% of the portfolio's value and has a beta of 1.2 with respect to the portfolio. The component VaR of this position is closest to:",
      "options": [
        "USD 2.5 million",
        "USD 3.0 million",
        "USD 3.6 million",
        "USD 4.0 million"
      ],
      "answer": "C",
      "explanation": "Component VaR = weight x beta x portfolio VaR = 0.30 x 1.2 x 10 = USD 3.6 million. Beta captures how the position moves with the portfolio as a whole, so a position with a beta above one contributes a larger share of risk than its weight alone suggests. Component VaRs add up to total portfolio VaR, which makes them useful for risk budgeting.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Risk budgeting",
      "difficulty": "medium",
      "source": "Risk Management and Investment Management: portfolio risk, marginal VaR and component VaR"
    },
    {
      "stem": "The reported quarterly returns of a private real estate fund are believed to be smoothed according to r*(t) = (1 - c) x r(t) + c x r*(t-1), where r* is the reported return, r is the true return and the smoothing parameter c is 0.6. The reported return is 2.0% this quarter and was 1.0% last quarter. The unsmoothed (true) return for this quarter is closest to:",
      "options": [
        "1.4%",
        "2.0%",
        "2.5%",
        "3.5%"
      ],
      "answer": "D",
      "explanation": "Solving for the true return gives r(t) = [r*(t) - c x r*(t-1)] / (1 - c) = (2.0% - 0.6 x 1.0%) / 0.4 = 3.5%. Appraisal-based returns adjust slowly to new information, so reported returns are autocorrelated and show too little volatility and too little correlation with public markets. Unsmoothing restores the larger swings of the true return, giving a more realistic risk estimate.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Hedge funds and private markets",
      "difficulty": "hard",
      "source": "Risk Management and Investment Management: illiquid assets, reporting biases and unsmoothing of appraisal-based returns"
    },
    {
      "stem": "According to the Financial Stability Board's analysis of the financial stability implications of artificial intelligence, which of the following is most likely identified as a vulnerability?",
      "options": [
        "Reliance on a small number of third-party providers of models, cloud and hardware creates concentration risk",
        "Widespread use of AI is expected to eliminate herding, because each firm trains entirely different models",
        "AI adoption reduces cyber risk, since automated defenses outpace any use of AI by malicious actors",
        "The main concern is slow adoption, as AI use is too limited to have any financial stability effects"
      ],
      "answer": "A",
      "explanation": "The FSB names third-party dependencies and service provider concentration as a key vulnerability, because many institutions rely on a few providers of foundation models, cloud services and specialized hardware. Other vulnerabilities it highlights include market correlations from common models and data, cyber risk (AI can help attackers too), and model risk and data quality. A failure or disruption at a dominant provider could therefore spread across the system.",
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Artificial intelligence (AI)",
      "difficulty": "easy",
      "source": "Current Issues: FSB, The Financial Stability Implications of Artificial Intelligence (2024), third-party dependencies"
    },
    {
      "stem": "Which of the following statements about the risks of the private credit market is most accurate?",
      "options": [
        "Run risk is high because most private credit funds offer their investors daily redemptions",
        "Fund-level liquidity mismatch is limited by long lock-ups, but infrequent valuations reduce transparency",
        "Borrowers are mostly large investment-grade firms, so default risk is lower than for leveraged loans",
        "Loans are mostly fixed-rate, so rising policy rates have little effect on borrowers' interest burden"
      ],
      "answer": "B",
      "explanation": "Most private credit funds are closed-end vehicles with long lock-ups and little leverage at the fund level, which limits liquidity mismatch and run risk. However, the loans are rarely traded and are valued infrequently, so losses may be recognized late and risks are hard for supervisors to assess. Borrowers tend to be smaller, more leveraged middle-market firms, and loans are mostly floating-rate, so higher rates raise their debt-service burden.",
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Private credit and non-bank financial intermediation",
      "difficulty": "medium",
      "source": "Current Issues: IMF Global Financial Stability Report (April 2024), The Rise and Risks of Private Credit"
    }
  ]
}
```