```json
{
  "format": "domcq/1",
  "exam": "frm-p2",
  "set": "FRM Exam Part II practice – Mixed core topics set 1",
  "questions": [
    {
      "stem": "Under the Fundamental Review of the Trading Book (FRTB), which risk measure replaces the 99% VaR and stressed VaR used in the internal models approach to calculate market risk capital?",
      "options": [
        "VaR at 99.9% confidence over a one-year horizon",
        "Expected shortfall at 97.5% confidence, calibrated to a period of significant stress",
        "Expected shortfall at 99% confidence, calibrated to the most recent 12 months",
        "Stressed VaR at 99% confidence with a fixed 10-day horizon for all risk factors"
      ],
      "answer": "B",
      "explanation": "FRTB replaces 99% VaR and stressed VaR with a single expected shortfall measure at 97.5% confidence. It is calibrated to a period of significant financial stress, and liquidity horizons vary by risk factor (10 to 120 days) rather than a uniform 10 days. ES captures losses beyond the quantile and is subadditive, which VaR is not in general.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Fundamental Review of the Trading Book (FRTB)",
      "difficulty": "easy",
      "source": "FRM Part II, Market Risk: Fundamental Review of the Trading Book (Basel Committee minimum capital requirements for market risk)"
    },
    {
      "stem": "A bank backtests its 1-day 99% VaR model over the most recent 250 trading days and records 7 exceptions. Under the Basel traffic-light approach, which outcome is most likely?",
      "options": [
        "Green zone, because 7 exceptions is consistent with an accurate model",
        "Red zone, so the model is automatically rejected",
        "Yellow zone, where a higher capital multiplier generally applies",
        "Red zone, but only if the exceptions occurred on consecutive days"
      ],
      "answer": "C",
      "explanation": "With 250 observations at 99%, the expected number of exceptions is 2.5. The Basel traffic-light framework places 0 to 4 exceptions in the green zone, 5 to 9 in the yellow zone and 10 or more in the red zone. In the yellow zone the result could come from either an accurate or an inaccurate model, and a plus factor to the capital multiplier generally applies (0.65 for 7 exceptions).",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "VaR and other risk measures",
      "difficulty": "medium",
      "source": "FRM Part II, Market Risk: Backtesting VaR; Basel supervisory framework for backtesting (traffic-light approach)"
    },
    {
      "stem": "For equity index options, implied volatility typically declines as the strike price increases. Compared with a lognormal distribution, this pattern most likely implies that the risk-neutral distribution of the index has:",
      "options": [
        "A thinner left tail and a heavier right tail",
        "Thinner tails on both sides",
        "A symmetric shape with heavier tails on both sides",
        "A heavier left tail and a thinner right tail"
      ],
      "answer": "D",
      "explanation": "High implied volatility for low-strike options means out-of-the-money puts are priced above Black-Scholes-Merton values, so large declines are more likely than the lognormal model assumes. Low implied volatility at high strikes means large rises are less likely. The result is a negatively skewed distribution, with a heavier left tail and a thinner right tail, consistent with leverage effects and crash risk.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Volatility: smiles and term structures",
      "difficulty": "medium",
      "source": "FRM Part II, Market Risk: Volatility smiles (equity volatility skew and implied risk-neutral distribution)"
    },
    {
      "stem": "A short rate follows the Vasicek model dr = k(θ − r)dt + σdw, with current short rate r0 = 3%, long-run mean θ = 5% and speed of mean reversion k = 0.4 per year. The expected short rate in two years is closest to:",
      "options": [
        "4.10%",
        "3.66%",
        "4.60%",
        "3.80%"
      ],
      "answer": "A",
      "explanation": "In the Vasicek model the expected short rate decays exponentially toward the long-run mean: E[r(T)] = θ + (r0 − θ)e^(−kT). Here E[r(2)] = 5% + (3% − 5%) × e^(−0.8) = 5% − 2% × 0.4493 ≈ 4.10%. Moving linearly by k(θ − r0) per year ignores that the pull toward the mean shrinks as the rate approaches θ.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Term structure models of interest rates",
      "difficulty": "hard",
      "source": "FRM Part II, Market Risk: Term structure models with mean reversion (Vasicek model)"
    },
    {
      "stem": "A bank holds a $10 million loan with a one-year probability of default of 2% and an expected recovery rate of 60%. Assuming exposure at default equals the loan amount, the expected loss is closest to:",
      "options": [
        "$120,000",
        "$200,000",
        "$80,000",
        "$48,000"
      ],
      "answer": "C",
      "explanation": "Expected loss equals EAD × PD × LGD, and LGD is one minus the recovery rate, here 40%. So EL = $10,000,000 × 0.02 × 0.40 = $80,000. Using the recovery rate instead of LGD gives $120,000, a common error.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Expected and unexpected loss",
      "difficulty": "easy",
      "source": "FRM Part II, Credit Risk: Expected and unexpected loss (EL = EAD × PD × LGD)"
    },
    {
      "stem": "Using the Merton model, an analyst estimates that a firm's assets are worth $100 million, with asset volatility of 20% and expected asset return of 8% per year. The firm has zero-coupon debt with face value $80 million maturing in one year. The firm's distance to default over one year is closest to:",
      "options": [
        "1.42",
        "1.12",
        "1.32",
        "1.62"
      ],
      "answer": "A",
      "explanation": "In the Merton framework, distance to default = [ln(V/D) + (μ − σ²/2)T] / (σ√T). Here this is [ln(100/80) + (0.08 − 0.02) × 1] / 0.20 = (0.2231 + 0.06) / 0.20 ≈ 1.42. It is the number of asset-value standard deviations between the expected asset value at maturity and the default point; leaving out the drift term gives 1.12.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Default risk: quantitative methodologies",
      "difficulty": "hard",
      "source": "FRM Part II, Credit Risk: Structural (Merton) models of default and distance to default"
    },
    {
      "stem": "Which of the following positions most likely exposes a bank to wrong-way risk?",
      "options": [
        "An interest rate swap with an AA-rated manufacturer whose business is insensitive to interest rates",
        "A loan collateralized by government bonds of a country unrelated to the borrower's business",
        "A long put option on a broad equity index bought from a well-diversified, highly rated dealer",
        "CDS protection on a large bank bought from another bank whose credit quality is highly correlated with the reference entity"
      ],
      "answer": "D",
      "explanation": "Wrong-way risk occurs when exposure to a counterparty rises as that counterparty's credit quality falls. When CDS protection is bought from a seller highly correlated with the reference entity, the reference entity's deterioration raises the value of the protection (the exposure) just as the protection seller is likely to weaken or default. That correlation raises CVA well above what an independence assumption would give.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Counterparty risk",
      "difficulty": "medium",
      "source": "FRM Part II, Credit Risk: Counterparty risk, wrong-way risk and CVA"
    },
    {
      "stem": "In a CDO with equity, mezzanine and senior tranches, the default correlation among the underlying assets increases while the expected default rate of each asset stays the same. Which effect on tranche values is most likely?",
      "options": [
        "The value of both the equity and senior tranches increases",
        "The value of the equity tranche increases and the value of the senior tranche decreases",
        "The value of the equity tranche decreases and the value of the senior tranche increases",
        "Tranche values are unchanged because expected portfolio loss is unchanged"
      ],
      "answer": "B",
      "explanation": "Higher default correlation leaves expected portfolio loss unchanged but makes the loss distribution more dispersed: outcomes with very few defaults and outcomes with many defaults both become more likely. The equity tranche gains because it is more likely to suffer few losses, while the senior tranche loses because extreme loss scenarios that reach it become more likely. This is why the equity tranche is said to be long correlation and the senior tranche short correlation.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Structured finance and securitization",
      "difficulty": "medium",
      "source": "FRM Part II, Credit Risk: Structured finance and securitization; tranche sensitivity to default correlation"
    },
    {
      "stem": "Under the Basel III standardized approach for operational risk capital, which of the following statements is correct?",
      "options": [
        "The loss component equals 15 times the bank's average annual operational risk losses over the previous 10 years.",
        "The internal loss multiplier is greater than 1 whenever the loss component is smaller than the business indicator component.",
        "The business indicator is the bank's internal model estimate of operational loss at the 99.9% confidence level.",
        "Capital equals 15% of the bank's average positive annual gross income over the previous three years."
      ],
      "answer": "A",
      "explanation": "The standardized approach multiplies the business indicator component (BIC) by an internal loss multiplier (ILM) = ln(e − 1 + (LC/BIC)^0.8). The loss component (LC) is 15 times average annual operational losses over the past 10 years, so banks with heavier loss histories hold more capital. The ILM is below 1 when LC is smaller than BIC; the 15%-of-gross-income rule is the old basic indicator approach, and the 99.9% internal model was the withdrawn AMA.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Regulation and the Basel Accords",
      "difficulty": "medium",
      "source": "FRM Part II, Operational Risk: Basel III finalising post-crisis reforms, standardised approach for operational risk"
    },
    {
      "stem": "In the three lines of defense model for operational risk governance, which function is most appropriately described as the third line of defense?",
      "options": [
        "Business line management, which owns the risks and runs day-to-day controls",
        "An independent operational risk management function that designs the framework and challenges the business",
        "Internal audit, which gives independent assurance on the effectiveness of governance, risk management and controls",
        "The board risk committee, which approves the bank's risk appetite statement"
      ],
      "answer": "C",
      "explanation": "The first line is business line management, which owns and manages risk. The second line is the independent risk management function, which sets the framework and provides challenge. The third line is internal audit, which independently reviews and assures that the first two lines work as intended; the board oversees the whole structure rather than forming one of the lines.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Governance of operational risk management frameworks",
      "difficulty": "easy",
      "source": "FRM Part II, Operational Risk: Principles for the sound management of operational risk (three lines of defense)"
    },
    {
      "stem": "A business unit expects annual revenue of $10 million, operating costs of $3 million and expected credit losses of $2 million. It is allocated $25 million of economic capital, which earns the risk-free rate of 4%. Ignoring taxes, the unit's RAROC is closest to:",
      "options": [
        "20%",
        "28%",
        "32%",
        "24%"
      ],
      "answer": "D",
      "explanation": "RAROC = (revenue − costs − expected loss + return on economic capital) / economic capital. Here this is (10 − 3 − 2 + 0.04 × 25) / 25 = 6 / 25 = 24%. Expected loss is deducted because it is a cost of doing business covered by pricing and provisions, while economic capital is held against unexpected loss and earns a return.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Risk-adjusted return on capital (RAROC)",
      "difficulty": "medium",
      "source": "FRM Part II, Operational Risk: Risk capital attribution and risk-adjusted performance measurement (RAROC)"
    },
    {
      "stem": "Under the US supervisory guidance on model risk management (SR 11-7), which set lists the three core elements of a comprehensive model validation framework?",
      "options": [
        "Model inventory, model approval and model retirement",
        "Evaluation of conceptual soundness, ongoing monitoring and outcomes analysis",
        "Data quality review, code replication and user acceptance testing",
        "Stress testing, sensitivity analysis and reverse stress testing"
      ],
      "answer": "B",
      "explanation": "SR 11-7 names three core elements of validation. The first is evaluation of conceptual soundness, covering model design and theory. The second is ongoing monitoring, which includes process verification and benchmarking. The third is outcomes analysis, such as backtesting model outputs against actual results. The other options name useful activities, but not the three core elements the guidance defines.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Model risk and model validation",
      "difficulty": "easy",
      "source": "FRM Part II, Operational Risk: Supervisory Guidance on Model Risk Management (SR 11-7), model validation"
    },
    {
      "stem": "A bank holds $60 million of Level 1 assets and $50 million (market value) of Level 2A assets, with no Level 2B assets and no short-term secured funding transactions to unwind. Level 2A assets receive a 15% haircut, and Level 2 assets may make up at most 40% of the stock of high-quality liquid assets. Total net cash outflows over the next 30 days are $80 million. The bank's liquidity coverage ratio is closest to:",
      "options": [
        "137.5%",
        "140.6%",
        "125.0%",
        "75.0%"
      ],
      "answer": "C",
      "explanation": "After the 15% haircut, Level 2A assets count as $42.5 million. Because Level 2 assets may be at most 40% of HQLA, they can be at most two-thirds of Level 1 assets, which is $40 million, so the cap binds. HQLA is therefore $60 + $40 = $100 million, and LCR = 100 / 80 = 125%. Ignoring the cap gives 140.6%, and ignoring both the haircut and the cap gives 137.5%.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Liquidity risk principles and metrics",
      "difficulty": "hard",
      "source": "FRM Part II, Liquidity and Treasury Risk: Basel III liquidity coverage ratio, HQLA composition caps and haircuts"
    },
    {
      "stem": "Which of the following statements best describes the Basel III net stable funding ratio (NSFR) requirement?",
      "options": [
        "Available stable funding must be at least equal to required stable funding over a one-year horizon.",
        "High-quality liquid assets must at least cover total net cash outflows over a 30-day stress period.",
        "Liabilities maturing within one year must not exceed half of the bank's total funding.",
        "Every asset maturing beyond 30 days must be fully funded by equity and long-term debt."
      ],
      "answer": "A",
      "explanation": "The NSFR requires available stable funding (ASF) divided by required stable funding (RSF) to be at least 100%. ASF weights capital and liabilities by how stable they are over one year, and RSF weights assets and off-balance-sheet exposures by how liquid they are. It addresses structural funding mismatches over one year, while the LCR addresses short-term stress over 30 days.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Liquidity risk principles and metrics",
      "difficulty": "easy",
      "source": "FRM Part II, Liquidity and Treasury Risk: Basel III net stable funding ratio"
    },
    {
      "stem": "A bank uses matched-maturity funds transfer pricing (FTP), charging each loan a funding rate that matches its repricing and liquidity profile. What is the main benefit of this approach?",
      "options": [
        "It removes all interest rate risk from the bank's balance sheet.",
        "It charges every business unit the same overnight rate, so that margins are comparable across products.",
        "It leaves funding liquidity risk with the lending units, so they bear the cost of funding mismatches.",
        "It transfers interest rate and liquidity risk to the central treasury, so business unit margins reflect commercial and credit spread."
      ],
      "answer": "D",
      "explanation": "Matched-maturity FTP charges each asset (and credits each liability) at a rate matching its term and repricing, including a liquidity premium. This moves interest rate and liquidity mismatch risk to a central treasury or ALM function, where it can be managed centrally. Business unit profitability then reflects the commercial and credit margin they actually control. The risk stays in the bank; it is centralized, not removed.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Funds transfer pricing",
      "difficulty": "medium",
      "source": "FRM Part II, Liquidity and Treasury Risk: Funds transfer pricing (matched-maturity FTP and liquidity premium)"
    },
    {
      "stem": "A portfolio returned 11% last year, while its benchmark returned 8% and the risk-free rate was 2%. The portfolio's volatility was 15% and its tracking error against the benchmark was 6%. The portfolio's information ratio is closest to:",
      "options": [
        "0.60",
        "0.50",
        "0.20",
        "1.50"
      ],
      "answer": "B",
      "explanation": "The information ratio is active return divided by tracking error, the volatility of active return: (11% − 8%) / 6% = 0.50. It measures the active return earned per unit of active risk taken against the benchmark. The Sharpe ratio, (11% − 2%) / 15% = 0.60, instead measures excess return over the risk-free rate per unit of total volatility.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Portfolio performance measurement and analysis",
      "difficulty": "easy",
      "source": "FRM Part II, Risk Management and Investment Management: Portfolio performance evaluation (information ratio, Sharpe ratio)"
    },
    {
      "stem": "A $100 million portfolio holds $60 million in asset A (annual volatility 20%) and $40 million in asset B (annual volatility 10%), and the correlation between A and B is 0.5. Using the normal distribution with a 95% z-value of 1.645, the component VaR of asset A is closest to:",
      "options": [
        "$19.2 million",
        "$19.7 million",
        "$14.2 million",
        "$11.6 million"
      ],
      "answer": "A",
      "explanation": "Dollar volatilities are $12 million for A and $4 million for B, so portfolio dollar volatility is √(144 + 16 + 2 × 0.5 × 12 × 4) = √208 ≈ $14.42 million. A's covariance with the portfolio is 144 + 0.5 × 12 × 4 = 168, so component VaR of A = 1.645 × 168 / 14.42 ≈ $19.2 million. The component VaRs of A and B add up to total portfolio VaR (about $23.7 million). A's component is less than its standalone VaR of $19.7 million because of diversification.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Risk budgeting",
      "difficulty": "hard",
      "source": "FRM Part II, Risk Management and Investment Management: Portfolio risk, marginal, incremental and component VaR"
    },
    {
      "stem": "Returns on illiquid assets such as private equity and real estate funds are often based on appraisal values rather than transaction prices. Which effect of this return smoothing on reported statistics is most likely?",
      "options": [
        "Reported volatility is overstated and Sharpe ratios are understated relative to the true economic values.",
        "Reported returns show negative serial correlation and overstate correlation with public equities.",
        "Reported volatility and correlation with public markets are understated, and returns show positive serial correlation.",
        "Reported returns are unbiased, because appraisal values converge to market values every quarter."
      ],
      "answer": "C",
      "explanation": "Appraisal-based valuations adjust only partly and with a lag to market moves, which spreads shocks over several periods. This creates positive autocorrelation in reported returns and understates volatility, betas and correlations with public markets, which in turn inflates Sharpe ratios. Unsmoothing methods, such as the Geltner adjustment, are used to recover more realistic risk estimates.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Asset liquidity",
      "difficulty": "medium",
      "source": "FRM Part II, Risk Management and Investment Management: Illiquid assets, return smoothing and unsmoothing"
    },
    {
      "stem": "Which of the following characteristics is most typical of direct lending in the private credit market?",
      "options": [
        "Fixed-rate bonds sold to retail investors and listed on public exchanges",
        "Floating-rate, senior secured loans to middle-market firms, usually held to maturity by the lender",
        "Short-term loans funded by insured deposits and subject to bank capital rules",
        "Highly rated securitized notes with daily price discovery in liquid secondary markets"
      ],
      "answer": "B",
      "explanation": "Private credit direct lending is provided by non-bank lenders such as private credit funds, BDCs and insurers, mostly to middle-market companies. The loans are typically floating rate, senior secured and privately negotiated, and are usually held to maturity, with little secondary trading. This means valuations are model- or appraisal-based, and interest rate rises pass straight through to borrowers' debt service, which concentrates risk in borrower credit quality.",
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Private credit and non-bank financial intermediation",
      "difficulty": "medium",
      "source": "FRM Part II, Current Issues: Private credit and non-bank financial intermediation"
    },
    {
      "stem": "A government has a debt-to-GDP ratio of 90%. The average nominal interest rate on its debt is 5% and nominal GDP growth is 3%, and both are expected to persist. To keep the debt-to-GDP ratio stable, the government most likely needs to run:",
      "options": [
        "A primary surplus of about 2.7% of GDP",
        "A primary surplus of about 4.5% of GDP",
        "A primary deficit of about 1.7% of GDP",
        "A primary surplus of about 1.7% of GDP"
      ],
      "answer": "D",
      "explanation": "The debt ratio stays stable when the primary balance (as a share of GDP) equals d × (r − g) / (1 + g). Here this is 0.90 × (0.05 − 0.03) / 1.03 ≈ 1.7% of GDP. When the interest rate exceeds the growth rate, debt grows faster than GDP on its own momentum, so a primary surplus is needed to offset it. This r − g gap is central to concerns about rising government debt.",
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Risks of rising government debt",
      "difficulty": "medium",
      "source": "FRM Part II, Current Issues: Risks of rising government debt (debt dynamics and the interest rate–growth differential)"
    }
  ]
}
```
