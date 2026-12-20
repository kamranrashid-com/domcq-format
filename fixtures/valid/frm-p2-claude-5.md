```json
{
  "format": "domcq/1",
  "exam": "frm-p2",
  "set": "FRM Exam Part II practice – Mixed core topics set 1",
  "questions": [
    {
      "stem": "A bank backtests its 99% one-day VaR model over the most recent 250 trading days and records 7 exceptions. Under the Basel Committee's traffic light approach for internal models, which of the following outcomes is most likely?",
      "options": [
        "Green zone; the capital multiplier stays at 3.00",
        "Yellow zone; the capital multiplier rises to 3.65",
        "Yellow zone; the capital multiplier rises to 4.00",
        "Red zone; the capital multiplier rises to 4.00"
      ],
      "answer": "B",
      "explanation": "With 250 observations at 99% confidence, 0 to 4 exceptions fall in the green zone, 5 to 9 in the yellow zone and 10 or more in the red zone. In the yellow zone the supervisor adds a plus factor that grows with the number of exceptions: 0.40, 0.50, 0.65, 0.75 and 0.85 for 5 to 9 exceptions. Seven exceptions therefore give a plus factor of 0.65 and a multiplier of 3.65. The multiplier of 4.00 applies only in the red zone.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "VaR and other risk measures",
      "difficulty": "medium",
      "source": "FRM Part II Market Risk: Backtesting VaR; Basel Committee supervisory framework for backtesting (traffic light approach)"
    },
    {
      "stem": "A trading desk's daily P&L is normally distributed with a mean of zero and a standard deviation of USD 10 million. What is the desk's one-day 97.5% expected shortfall closest to?",
      "options": [
        "USD 16.4 million",
        "USD 19.6 million",
        "USD 23.4 million",
        "USD 26.7 million"
      ],
      "answer": "C",
      "explanation": "For a normal distribution with zero mean, ES at confidence level alpha equals sigma times phi(z) divided by (1 - alpha), where phi is the standard normal density at the VaR quantile z. At 97.5%, z = 1.96 and phi(1.96) is about 0.0584, so ES = 10 x 0.0584 / 0.025, or about USD 23.4 million. USD 19.6 million is the 97.5% VaR, not the ES. The 97.5% ES of a normal distribution is close to its 99% VaR (USD 23.3 million), which is why FRTB chose 97.5% ES as the replacement for 99% VaR.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "VaR and other risk measures",
      "difficulty": "hard",
      "source": "FRM Part II Market Risk: Estimating market risk measures (expected shortfall); FRTB move from 99% VaR to 97.5% ES"
    },
    {
      "stem": "The short rate follows a Vasicek model with a mean-reversion speed of 0.15 per year, a long-run mean of 5% and annual volatility of 1%. The current short rate is 3%. What is the expected change in the short rate over the next month closest to?",
      "options": [
        "An increase of about 2.5 basis points",
        "A decrease of about 2.5 basis points",
        "An increase of about 25 basis points",
        "An increase of about 30 basis points"
      ],
      "answer": "A",
      "explanation": "In the Vasicek model the drift is kappa(theta - r)dt, so the rate is pulled toward its long-run mean. Here the drift is 0.15 x (5% - 3%) = 0.30% per year, and over one month (dt = 1/12) the expected change is 0.30% / 12 = 0.025%, or 2.5 basis points. The change is positive because the current rate is below the long-run mean. The volatility term affects dispersion but not the expected change.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Term structure models of interest rates",
      "difficulty": "medium",
      "source": "FRM Part II Market Risk: Term structure models: drift and volatility (Vasicek model, mean reversion)"
    },
    {
      "stem": "Which of the following statements about the Fundamental Review of the Trading Book (FRTB) is correct?",
      "options": [
        "It replaces expected shortfall with a 99% VaR measured over a 10-day horizon",
        "It applies a single 10-day liquidity horizon to every risk factor",
        "It removes the standardized approach for banks with approved internal models",
        "It replaces 99% VaR with 97.5% expected shortfall and uses varying liquidity horizons"
      ],
      "answer": "D",
      "explanation": "FRTB replaces the 99% VaR (and stressed VaR) used in Basel 2.5 with a 97.5% expected shortfall calibrated to a stressed period, because ES captures tail losses beyond the quantile. It also gives risk factors different liquidity horizons (from 10 to 120 days) according to how long they take to unwind in stress. Banks using internal models must still calculate the standardized approach, which serves as a fallback and benchmark.",
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Fundamental Review of the Trading Book (FRTB)",
      "difficulty": "easy",
      "source": "FRM Part II Market Risk: Fundamental Review of the Trading Book (FRTB)"
    },
    {
      "stem": "A bank has a loan with an exposure at default of USD 10 million. The borrower's one-year probability of default is 2% and the expected recovery rate is 40%. What is the expected loss on the loan over one year?",
      "options": [
        "USD 80,000",
        "USD 120,000",
        "USD 200,000",
        "USD 600,000"
      ],
      "answer": "B",
      "explanation": "Expected loss equals PD x LGD x EAD, where LGD is one minus the recovery rate. Here EL = 0.02 x (1 - 0.40) x 10,000,000 = USD 120,000. Using the recovery rate instead of LGD gives the wrong figure of USD 80,000, and leaving out LGD altogether overstates the loss at USD 200,000.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Expected and unexpected loss",
      "difficulty": "easy",
      "source": "FRM Part II Credit Risk: Expected and unexpected loss (PD, LGD, EAD)"
    },
    {
      "stem": "Which of the following transactions most likely exposes the bank to wrong-way counterparty risk?",
      "options": [
        "The bank sells oil forwards to an airline hedging its fuel costs, so the airline owes the bank more when oil prices fall",
        "The bank enters a pay-fixed interest rate swap with an AAA-rated supranational whose credit quality is unrelated to interest rates",
        "The bank buys credit protection on Country X's sovereign debt from a large bank headquartered in Country X",
        "The bank lends Treasury bills through a fully collateralized repo with daily margining to a highly rated dealer"
      ],
      "answer": "C",
      "explanation": "Wrong-way risk arises when exposure to a counterparty rises just as the counterparty's credit quality worsens. If Country X's credit deteriorates, the protection becomes more valuable, but a domestic bank selling it is likely to weaken at the same time, so the bank's exposure grows as default becomes more likely. In the airline trade the exposure grows when oil falls, which tends to help the airline, so that is right-way risk.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Counterparty risk",
      "difficulty": "medium",
      "source": "FRM Part II Credit Risk: Counterparty risk: wrong-way risk (Gregory, The xVA Challenge)"
    },
    {
      "stem": "A bank holds a large, granular loan portfolio with total exposure of USD 100 million. Each loan has a one-year PD of 1% and an LGD of 50%. Using the Vasicek one-factor model with an asset correlation of 0.20, the 99.9% worst-case default rate is about 14.55%. What is the one-year 99.9% credit VaR (unexpected loss) closest to?",
      "options": [
        "USD 6.8 million",
        "USD 0.5 million",
        "USD 7.3 million",
        "USD 13.6 million"
      ],
      "answer": "A",
      "explanation": "Credit VaR is the loss at the chosen confidence level minus expected loss. The 99.9% loss is WCDR x LGD x EAD = 0.1455 x 0.5 x 100 = USD 7.27 million, and expected loss is 0.01 x 0.5 x 100 = USD 0.5 million, so credit VaR is about USD 6.8 million. This is the logic behind the Basel IRB capital formula, which holds capital for unexpected loss and covers expected loss through provisions and pricing.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Credit VaR",
      "difficulty": "hard",
      "source": "FRM Part II Credit Risk: Credit VaR; Vasicek model and worst-case default rate (Hull, Risk Management and Financial Institutions)"
    },
    {
      "stem": "A five-year credit default swap on a corporate reference entity trades at a spread of 180 basis points per year. The expected recovery rate is 40%. Using the standard approximation that links CDS spreads, hazard rates and recovery, what is the average annual hazard rate closest to?",
      "options": [
        "1.08%",
        "1.80%",
        "4.50%",
        "3.00%"
      ],
      "answer": "D",
      "explanation": "The credit triangle approximates the hazard rate as the spread divided by one minus the recovery rate: lambda = s / (1 - R). Here lambda = 0.018 / 0.60 = 3.0% per year. The spread compensates the protection seller for expected loss given default, so a lower recovery rate (higher LGD) means a lower implied default intensity for the same spread. Dividing by the recovery rate instead of the LGD gives the wrong figure of 4.5%.",
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Default risk: quantitative methodologies",
      "difficulty": "medium",
      "source": "FRM Part II Credit Risk: Default risk: quantitative methodologies (hazard rates implied by credit spreads)"
    },
    {
      "stem": "Under the Basel III standardized approach for operational risk capital, which of the following statements is correct?",
      "options": [
        "Banks may still use the Advanced Measurement Approach if their supervisor approved it",
        "Capital equals the Business Indicator Component multiplied by an Internal Loss Multiplier based on the bank's past losses",
        "Capital is a fixed 15% of the bank's average gross income over the past three years",
        "The Internal Loss Multiplier can never be less than one, so loss history only increases capital"
      ],
      "answer": "B",
      "explanation": "The Basel III standardized approach replaces all earlier methods, including the AMA. It starts from the Business Indicator, a financial-statement proxy for size, which is turned into the Business Indicator Component through marginal coefficients. That figure is then multiplied by the Internal Loss Multiplier, which depends on the Loss Component (15 times average annual losses) relative to the BIC. A bank whose losses are low relative to its BIC can have an ILM below one, and national supervisors may set the ILM to one.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Regulation and the Basel Accords",
      "difficulty": "medium",
      "source": "FRM Part II Operational Risk: Basel III: Finalising post-crisis reforms, standardized approach for operational risk (BIC and ILM)"
    },
    {
      "stem": "In the three lines of defense model for operational risk governance, which function most appropriately forms the third line?",
      "options": [
        "Internal audit, which gives independent assurance on risk management and controls",
        "Business line management, which owns and manages the risks of its activities",
        "The independent operational risk management function, which sets policy and challenges the business",
        "The compliance function, which monitors adherence to laws and regulations"
      ],
      "answer": "A",
      "explanation": "The first line is business line management, which owns the risks it creates and the controls over them. The second line includes independent risk management and compliance, which set frameworks, monitor and challenge the first line. Internal audit is the third line because it gives the board independent assurance that the first two lines are working well.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Governance of operational risk management frameworks",
      "difficulty": "easy",
      "source": "FRM Part II Operational Risk: BCBS Revisions to the principles for the sound management of operational risk (three lines of defence)"
    },
    {
      "stem": "A business unit expects annual revenue of USD 50 million and operating costs of USD 15 million. Its expected credit loss is USD 8 million and its economic capital is USD 100 million, which earns the risk-free rate of 3%. The tax rate is 25% and there are no transfer prices. What is the unit's after-tax RAROC closest to?",
      "options": [
        "20.25%",
        "26.25%",
        "22.50%",
        "30.00%"
      ],
      "answer": "C",
      "explanation": "RAROC equals after-tax risk-adjusted net income divided by economic capital. Risk-adjusted income is revenue minus costs minus expected loss plus the return on economic capital: 50 - 15 - 8 + 3 = USD 30 million. After 25% tax this is USD 22.5 million, so RAROC = 22.5 / 100 = 22.5%. Leaving out the return on capital gives 20.25%, and leaving out expected loss gives 26.25%.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Risk-adjusted return on capital (RAROC)",
      "difficulty": "medium",
      "source": "FRM Part II Operational Risk and Resilience: Risk capital attribution and risk-adjusted performance measurement (RAROC)"
    },
    {
      "stem": "According to the US supervisory guidance on model risk management (SR 11-7), which of the following is one of the core elements of a comprehensive model validation framework?",
      "options": [
        "Approval of model outputs by the front-office users who rely on the model",
        "Recalibration of model parameters by the developers at each reporting date",
        "Annual sign-off of the model inventory by the bank's external auditor",
        "Outcomes analysis, which compares model outputs with actual outcomes, for example through backtesting"
      ],
      "answer": "D",
      "explanation": "SR 11-7 names three core elements of validation: evaluation of conceptual soundness, ongoing monitoring (including process verification and benchmarking), and outcomes analysis such as backtesting. Validation must give effective challenge, so it should be done by staff independent of model development and use. Approval by users or recalibration by developers is not independent validation.",
      "topic": "Operational Risk and Resilience",
      "subtopic": "Model risk and model validation",
      "difficulty": "medium",
      "source": "FRM Part II Operational Risk: Federal Reserve/OCC SR 11-7, Supervisory guidance on model risk management (model validation)"
    },
    {
      "stem": "A bank's high-quality liquid assets, after applying the Basel III haircuts, are USD 40 million of Level 1 assets, USD 34 million of Level 2A assets and USD 10 million of Level 2B assets. There are no secured funding transactions that need to be unwound. Its total net cash outflows over the next 30 days under stress are USD 60 million. What is its liquidity coverage ratio closest to?",
      "options": [
        "66.7%",
        "111.1%",
        "140.0%",
        "166.7%"
      ],
      "answer": "B",
      "explanation": "Under Basel III, Level 2 assets may make up at most 40% of the stock of HQLA, and Level 2B at most 15%. The Level 2B cap does not bind here, but total Level 2 assets (USD 44 million) exceed what the 40% cap allows. Level 2 can be at most two-thirds of Level 1, which is USD 26.67 million, so eligible HQLA is 40 + 26.67 = USD 66.67 million. The LCR is then 66.67 / 60, or about 111.1%. Ignoring the cap gives 140%.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Liquidity risk principles and metrics",
      "difficulty": "hard",
      "source": "FRM Part II Liquidity and Treasury Risk: Basel III liquidity coverage ratio, HQLA composition and caps"
    },
    {
      "stem": "Which of the following statements about the Basel III net stable funding ratio (NSFR) is correct?",
      "options": [
        "It compares available stable funding with required stable funding over a one-year horizon and must be at least 100%",
        "It compares high-quality liquid assets with net cash outflows over a 30-day stress period",
        "It caps a bank's total exposure measure at a fixed multiple of its Tier 1 capital",
        "It measures intraday liquidity needs arising from payment and settlement systems"
      ],
      "answer": "A",
      "explanation": "The NSFR addresses structural funding mismatch. It requires available stable funding (weighted by how stable each liability and equity source is) to be at least equal to required stable funding (weighted by how liquid and long-term each asset is) over a one-year horizon. The 30-day HQLA test is the LCR, and the capital-to-exposure measure is the leverage ratio.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Liquidity risk principles and metrics",
      "difficulty": "easy",
      "source": "FRM Part II Liquidity and Treasury Risk: Basel III net stable funding ratio (NSFR)"
    },
    {
      "stem": "A bank uses a matched-maturity funds transfer pricing (FTP) framework. A business unit originates a five-year fixed-rate loan. What funding charge is the business unit most likely assigned?",
      "options": [
        "The overnight interbank rate, reset daily over the life of the loan",
        "The bank's average cost of funds across all of its liabilities, updated each quarter",
        "The five-year term funding rate including the bank's liquidity premium, fixed at origination for the life of the loan",
        "No funding charge, because the loan is assumed to be funded by the unit's own deposits"
      ],
      "answer": "C",
      "explanation": "Matched-maturity FTP charges each asset the bank's marginal funding cost for its own repricing and liquidity tenor, fixed at origination. This moves interest rate and liquidity risk out of the business unit to the treasury, and it makes the unit pay for the term liquidity it uses. Pooled average-cost methods, or charging an overnight rate, misprice long-term assets and can encourage too much maturity transformation.",
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Funds transfer pricing",
      "difficulty": "medium",
      "source": "FRM Part II Liquidity and Treasury Risk: Funds transfer pricing (matched-maturity FTP and liquidity premium)"
    },
    {
      "stem": "A portfolio earned 12% last year while its benchmark earned 10%. The risk-free rate was 2%, the portfolio's volatility was 15% and its tracking error against the benchmark was 4%. What is the portfolio's information ratio?",
      "options": [
        "0.13",
        "0.67",
        "2.00",
        "0.50"
      ],
      "answer": "D",
      "explanation": "The information ratio is active return divided by active risk (tracking error): (12% - 10%) / 4% = 0.50. It measures how much excess return over the benchmark the manager earns per unit of active risk. The figure of 0.67 is the Sharpe ratio, (12% - 2%) / 15%, which measures total excess return over the risk-free rate per unit of total volatility.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Portfolio performance measurement and analysis",
      "difficulty": "easy",
      "source": "FRM Part II Risk Management and Investment Management: Portfolio performance evaluation (information ratio, Sharpe ratio)"
    },
    {
      "stem": "A portfolio manager allocates capital using VaR-based risk budgeting. Which condition most likely shows that the portfolio's risk-return trade-off is optimal?",
      "options": [
        "Each asset contributes the same component VaR to the portfolio",
        "The ratio of each asset's excess return to its marginal VaR is the same for all assets",
        "Each asset has the same portfolio weight",
        "The marginal VaR of each asset is zero"
      ],
      "answer": "B",
      "explanation": "Marginal VaR measures how portfolio VaR changes when an asset's position increases slightly. If one asset offers more excess return per unit of marginal VaR than another, moving capital toward it raises expected return for the same risk. Allocation is optimal only when this ratio is equal for all assets. Equal component VaRs describe a risk-parity allocation, which is not optimal in the mean-VaR sense unless expected returns are proportional to marginal risk.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Risk budgeting",
      "difficulty": "medium",
      "source": "FRM Part II Risk Management and Investment Management: VaR and risk budgeting in investment management (marginal and component VaR)"
    },
    {
      "stem": "A hedge fund holds mostly illiquid assets valued with stale or model-based prices, and its reported monthly returns show strong positive serial correlation. Compared with the true economic returns, which of the following is most likely?",
      "options": [
        "Reported volatility and beta are understated and the Sharpe ratio is overstated",
        "Reported volatility and beta are overstated and the Sharpe ratio is understated",
        "Reported volatility is overstated but the Sharpe ratio is unaffected",
        "Reported volatility, beta and the Sharpe ratio are all unbiased, but mean returns are overstated"
      ],
      "answer": "A",
      "explanation": "Stale or smoothed prices spread true price changes across several periods. This makes reported returns autocorrelated and reduces their measured volatility and their measured correlation and beta with liquid markets. With mean returns largely unchanged, the Sharpe ratio looks better than it really is. Unsmoothing the returns, for example with the Getmansky-Lo-Makarov approach, or regressing on lagged market returns gives a more accurate view of risk.",
      "topic": "Risk Management and Investment Management",
      "subtopic": "Hedge funds and private markets",
      "difficulty": "hard",
      "source": "FRM Part II Risk Management and Investment Management: Illiquid assets (return smoothing and biases); hedge fund risk measurement"
    },
    {
      "stem": "Which of the following statements about private credit, specifically direct lending, is most accurate?",
      "options": [
        "It is funded mainly by demand deposits, so it faces bank-style run risk",
        "Its loans are traded on exchanges and marked to market every day",
        "It lends mainly to large investment-grade companies at fixed rates",
        "Most of its loans are floating rate, so rising policy rates raise borrowers' interest costs and default risk"
      ],
      "answer": "D",
      "explanation": "Direct lending mainly provides floating-rate senior loans to leveraged middle-market companies. When rates rise, borrowers' interest coverage weakens, which raises credit risk even though lenders' coupons increase. The sector is funded mainly by closed-end funds, business development companies and institutional investors with long lock-ups, so its run risk is lower than that of banks. Supervisors still highlight opaque, infrequent valuations and links to banks and insurers as concerns.",
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Private credit and non-bank financial intermediation",
      "difficulty": "medium",
      "source": "FRM Part II Current Issues: Private credit and non-bank financial intermediation (e.g., IMF Global Financial Stability Report on private credit)"
    },
    {
      "stem": "Which of the following is most often cited by regulators as a financial stability risk arising from widespread use of artificial intelligence in financial markets?",
      "options": [
        "AI models cannot process unstructured data such as text and images",
        "AI use removes the need for human oversight of trading and lending decisions",
        "Many firms relying on similar models, data and a few third-party providers, which can increase herding and correlated behavior",
        "AI adoption is limited to back-office tasks and has no effect on market prices"
      ],
      "answer": "C",
      "explanation": "Bodies such as the Financial Stability Board and the IMF warn that heavy reliance on a small number of AI model and cloud providers creates concentration and third-party risk. If many firms use similar models trained on similar data, their trading or lending decisions may become correlated, which can amplify procyclicality and market stress. Supervisors also stress model risk, limited explainability and the continued need for strong human oversight.",
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Artificial intelligence (AI)",
      "difficulty": "easy",
      "source": "FRM Part II Current Issues: Artificial intelligence (FSB, The financial stability implications of artificial intelligence)"
    }
  ]
}
```