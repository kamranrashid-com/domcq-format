```json
{
  "format": "domcq/1",
  "exam": "frm-p2",
  "set": "FRM Exam Part II practice – Mixed Topics Set A",
  "questions": [
    {
      "stem": "A trading desk's daily P&L is normally distributed with a mean of zero and a standard deviation of USD 1 million. The desk's risk is measured with a 1-day expected shortfall (ES) at the 97.5% confidence level, as under the FRTB internal models approach. Given that the standard normal density at z = 1.96 is 0.0584, the 1-day 97.5% ES is closest to:",
      "options": [
        "USD 1.96 million",
        "USD 2.34 million",
        "USD 2.67 million",
        "USD 2.58 million"
      ],
      "answer": "B",
      "explanation": "For a normal distribution with mean zero, ES at confidence level α equals σ × φ(z_α) / (1 − α). Here ES = 1 × 0.0584 / 0.025 = USD 2.34 million. This is almost the same as the 99% VaR (2.33σ), which is why the Basel Committee chose 97.5% ES as a roughly equivalent replacement for 99% VaR in FRTB while also capturing tail severity.",
      "rationales": {
        "A": "Incorrect: USD 1.96 million is the 97.5% VaR, the loss threshold, not the average loss beyond it.",
        "B": "Correct: ES = σ × φ(1.96) / 0.025 = 0.0584 / 0.025 ≈ USD 2.34 million.",
        "C": "Incorrect: USD 2.67 million is the 99% ES (σ × 0.0267 / 0.01), not the 97.5% ES.",
        "D": "Incorrect: USD 2.58 million is the 99.5% VaR, a quantile at a different confidence level."
      },
      "topic": "Market Risk Measurement and Management",
      "subtopic": "VaR and other risk measures",
      "difficulty": "medium",
      "source": "FRM Part II Market Risk: VaR and other risk measures – expected shortfall under normality; BCBS FRTB MAR33 (97.5% ES)"
    },
    {
      "stem": "A risk manager is choosing a copula to model the joint behavior of two equity portfolios that tend to suffer large losses at the same time. Which of the following statements about copulas is correct?",
      "options": [
        "The Gaussian copula has strong lower-tail dependence, so it is well suited to modeling joint crashes.",
        "A copula can only be applied when the marginal distributions of the variables are normal.",
        "The Student's t copula has positive tail dependence, whereas the Gaussian copula has none for correlations below one.",
        "A copula determines the marginal distributions of the variables but not the dependence between them."
      ],
      "answer": "C",
      "explanation": "A copula separates the dependence structure from the marginal distributions, so any marginals can be joined. The Gaussian copula has zero tail dependence for any correlation below one, meaning extreme joint events become asymptotically independent. The Student's t copula has positive upper and lower tail dependence that increases as the degrees of freedom fall, making it better suited to joint crash risk.",
      "rationales": {
        "A": "Incorrect: the Gaussian copula has zero tail dependence for correlation below one, so it understates joint extreme losses.",
        "B": "Incorrect: copulas can join marginals of any form; separating marginals from dependence is their main advantage.",
        "C": "Correct: the t copula has positive tail dependence, while the Gaussian copula's tail dependence is zero when correlation is below one.",
        "D": "Incorrect: it is the reverse; the copula describes the dependence structure, while the marginals are specified separately."
      },
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Modeling dependence: correlations and copulas",
      "difficulty": "easy",
      "source": "FRM Part II Market Risk: Modeling dependence – correlations and copulas; tail dependence of Gaussian and Student's t copulas"
    },
    {
      "stem": "Under the Vasicek model, the short rate follows dr = k(θ − r)dt + σdw. The current short rate is 2%, the long-run mean θ is 5%, and the speed of mean reversion k is 0.25 per year. The expected short rate two years from today is closest to:",
      "options": [
        "3.50%",
        "3.82%",
        "5.00%",
        "3.18%"
      ],
      "answer": "D",
      "explanation": "In the Vasicek model the expected short rate decays exponentially toward the long-run mean: E[r_T] = θ + (r_0 − θ)e^(−kT). Here E[r_2] = 5% + (2% − 5%) × e^(−0.5) = 5% − 3% × 0.6065 = 3.18%. Because the gap to the mean shrinks by a factor e^(−kT), only about 39% of the 3% gap closes in two years, consistent with a half-life of ln(2)/k ≈ 2.77 years.",
      "rationales": {
        "A": "Incorrect: 3.50% applies the drift linearly (k × T × gap) and ignores that the drift shrinks as the rate approaches θ.",
        "B": "Incorrect: 3.82% adds 3% × e^(−0.5) to the current rate, wrongly treating the remaining gap as the closed portion.",
        "C": "Incorrect: 5.00% is the long-run mean, which the rate approaches only as the horizon goes to infinity.",
        "D": "Correct: E[r_2] = 5% − 3% × e^(−0.25 × 2) = 5% − 1.82% ≈ 3.18%."
      },
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Term structure models of interest rates",
      "difficulty": "hard",
      "source": "FRM Part II Market Risk: Term structure models of interest rates – the Vasicek model and mean reversion (Tuckman and Serrat)"
    },
    {
      "stem": "Which of the following statements regarding the internal models approach (IMA) under the Fundamental Review of the Trading Book (FRTB) is correct?",
      "options": [
        "Risk factors that fail the risk factor eligibility test are capitalized through a stressed scenario charge outside the ES model.",
        "Expected shortfall is calculated at the 99% confidence level using a uniform 10-day liquidity horizon for all risk factors.",
        "Banks with internal model approval for all desks are no longer required to calculate the standardized approach charge.",
        "Model approval is granted to the bank as a whole, so desk-level backtesting and P&L attribution tests are not required."
      ],
      "answer": "A",
      "explanation": "Under the FRTB IMA, only modellable risk factors that pass the risk factor eligibility test enter the expected shortfall model. Non-modellable risk factors are capitalized separately through a stressed scenario capital charge. ES is calculated at 97.5% with liquidity horizons from 10 to 120 days, approval is granted desk by desk based on backtesting and P&L attribution tests, and all banks must also calculate the standardized approach.",
      "rationales": {
        "A": "Correct: non-modellable risk factors are excluded from ES and capitalized with a stressed scenario capital charge.",
        "B": "Incorrect: FRTB uses 97.5% ES with liquidity horizons of 10, 20, 40, 60 or 120 days depending on the risk factor.",
        "C": "Incorrect: IMA banks must still calculate the standardized approach for all desks, which acts as a fallback and benchmark.",
        "D": "Incorrect: FRTB approves models desk by desk, and each desk must pass backtesting and P&L attribution tests."
      },
      "topic": "Market Risk Measurement and Management",
      "subtopic": "Fundamental Review of the Trading Book (FRTB)",
      "difficulty": "medium",
      "source": "BCBS Minimum capital requirements for market risk (FRTB), MAR30–MAR33: IMA, risk factor eligibility test, NMRF capital"
    },
    {
      "stem": "A bank holds a loan with exposure at default of USD 1,000,000, a probability of default (PD) of 4%, an expected loss given default (LGD) of 50%, and an LGD standard deviation of 20%. Assuming default is a Bernoulli event and PD and LGD are independent, the loan's unexpected loss is closest to:",
      "options": [
        "USD 20,000",
        "USD 97,980",
        "USD 105,830",
        "USD 40,000"
      ],
      "answer": "C",
      "explanation": "With independent PD and LGD, UL = EAD × sqrt(PD × σ_LGD² + LGD² × σ_PD²), where σ_PD² = PD × (1 − PD) = 0.0384. So UL = 1,000,000 × sqrt(0.04 × 0.04 + 0.25 × 0.0384) = 1,000,000 × sqrt(0.0112) ≈ USD 105,830. Unexpected loss reflects uncertainty in both whether default happens and how severe the loss is, and it is much larger than the expected loss of USD 20,000.",
      "rationales": {
        "A": "Incorrect: USD 20,000 is the expected loss (EAD × PD × LGD), not the standard deviation of loss.",
        "B": "Incorrect: USD 97,980 ignores LGD uncertainty, using only LGD × sqrt(PD × (1 − PD)).",
        "C": "Correct: UL = EAD × sqrt(0.04 × 0.2² + 0.5² × 0.04 × 0.96) = 1,000,000 × sqrt(0.0112) ≈ USD 105,830.",
        "D": "Incorrect: USD 40,000 is EAD × PD × 100% LGD, which is neither the expected nor the unexpected loss."
      },
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Expected and unexpected loss",
      "difficulty": "medium",
      "source": "FRM Part II Credit Risk: Expected and unexpected loss – UL with independent PD and LGD"
    },
    {
      "stem": "Under the Merton model, a firm's assets are worth USD 100 million, with an expected return of 8% per year and a volatility of 25% per year. The firm has a single zero-coupon debt issue with face value USD 80 million maturing in one year. The firm's real-world probability of default over the year is closest to:",
      "options": [
        "13.8%",
        "18.6%",
        "11.3%",
        "21.2%"
      ],
      "answer": "A",
      "explanation": "In the Merton model, the firm defaults if asset value at maturity falls below the face value of debt. The distance to default is [ln(V/D) + (μ − σ²/2)T] / (σ√T) = [ln(1.25) + (0.08 − 0.03125)] / 0.25 = (0.2231 + 0.0488) / 0.25 ≈ 1.09. The real-world PD is N(−1.09) ≈ 13.8%. Using the expected asset return μ gives a real-world PD; using the risk-free rate would give a risk-neutral PD.",
      "rationales": {
        "A": "Correct: DD = (ln(1.25) + 0.08 − 0.03125) / 0.25 ≈ 1.09, and N(−1.09) ≈ 13.8%.",
        "B": "Incorrect: 18.6% omits the drift term, using only ln(V/D) / σ ≈ 0.89.",
        "C": "Incorrect: 11.3% omits the −σ²/2 adjustment, giving DD ≈ 1.21 and too low a PD.",
        "D": "Incorrect: 21.2% uses the simple (V − D) / (σV) = 0.8 distance, ignoring the lognormal asset dynamics and drift."
      },
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Default risk: quantitative methodologies",
      "difficulty": "hard",
      "source": "FRM Part II Credit Risk: Default risk – quantitative methodologies; Merton structural model and distance to default"
    },
    {
      "stem": "Which of the following positions most likely exposes a bank to wrong-way counterparty risk?",
      "options": [
        "Entering an interest rate swap cleared through a central counterparty that collects daily variation margin.",
        "Selling equity index put options, with the premium paid up front, to a well-diversified pension fund.",
        "Lending to an exporter whose revenues rise when the currency in which the loan is denominated weakens.",
        "Buying CDS protection on a bank from another bank whose credit quality is highly correlated with it."
      ],
      "answer": "D",
      "explanation": "Wrong-way risk arises when exposure to a counterparty tends to increase as that counterparty's credit quality worsens. If the protection seller's credit is highly correlated with the reference entity, the CDS is most valuable (exposure is highest) exactly when the seller is most likely to default. The protection is then least reliable when it is needed most.",
      "rationales": {
        "A": "Incorrect: daily variation margin through a CCP limits exposure; nothing links exposure to the counterparty's default.",
        "B": "Incorrect: as option seller with the premium received up front, the bank has essentially no exposure to the buyer.",
        "C": "Incorrect: the exporter's ability to pay improves as its debt burden falls in value terms, which is closer to right-way risk.",
        "D": "Correct: the CDS gains value as the reference bank weakens, exactly when the correlated protection seller is likely to default."
      },
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Counterparty risk",
      "difficulty": "easy",
      "source": "FRM Part II Credit Risk: Counterparty risk – wrong-way risk (Gregory, The xVA Challenge)"
    },
    {
      "stem": "Holding each loan's probability of default constant, an increase in the default correlation among the loans in a CDO's collateral pool would most likely:",
      "options": [
        "Decrease the value of both the equity tranche and the senior tranche.",
        "Increase the value of the equity tranche and decrease the value of the senior tranche.",
        "Decrease the value of the equity tranche and increase the value of the senior tranche.",
        "Leave tranche values unchanged, because the expected pool loss is unchanged."
      ],
      "answer": "B",
      "explanation": "Higher default correlation does not change expected pool loss, but it widens the loss distribution: scenarios with very few defaults and with very many defaults both become more likely. The equity tranche benefits because the chance of small losses rises, while the senior tranche suffers because extreme losses that reach it become more likely. Equity is therefore long correlation and senior tranches are short correlation.",
      "rationales": {
        "A": "Incorrect: total expected loss is unchanged, so it is redistributed across tranches rather than reducing all values.",
        "B": "Correct: higher correlation fattens both ends of the loss distribution, helping equity and hurting senior tranches.",
        "C": "Incorrect: this reverses the effect; equity is long correlation and senior tranches are short correlation.",
        "D": "Incorrect: expected pool loss is unchanged, but the shape of the loss distribution changes, which reprices tranches."
      },
      "topic": "Credit Risk Measurement and Management",
      "subtopic": "Structured finance and securitization",
      "difficulty": "medium",
      "source": "FRM Part II Credit Risk: Structured finance and securitization – tranche sensitivity to default correlation"
    },
    {
      "stem": "Under the Basel III standardized approach for operational risk, the business indicator component (BIC) applies marginal coefficients of 12% to the portion of the business indicator (BI) up to EUR 1 billion, 15% to the portion from EUR 1 billion to EUR 30 billion, and 18% to the portion above EUR 30 billion. For a bank with a BI of EUR 20 billion, the BIC is closest to:",
      "options": [
        "EUR 2.97 billion",
        "EUR 3.00 billion",
        "EUR 2.40 billion",
        "EUR 3.60 billion"
      ],
      "answer": "A",
      "explanation": "The coefficients are marginal, so each applies only to the slice of BI in its bucket: BIC = 1 × 12% + 19 × 15% = 0.12 + 2.85 = EUR 2.97 billion. Operational risk capital is then the BIC multiplied by the internal loss multiplier (ILM), which reflects the bank's own loss history (loss component equal to 15 times average annual losses) and may be set to 1 at national discretion.",
      "rationales": {
        "A": "Correct: marginal coefficients give 1 × 12% + 19 × 15% = EUR 2.97 billion.",
        "B": "Incorrect: EUR 3.00 billion applies 15% to the whole BI instead of 12% to the first EUR 1 billion.",
        "C": "Incorrect: EUR 2.40 billion applies the 12% bucket-1 coefficient to the whole BI.",
        "D": "Incorrect: EUR 3.60 billion applies the 18% coefficient, which only applies to BI above EUR 30 billion."
      },
      "topic": "Operational Risk and Resilience",
      "subtopic": "Regulation and the Basel Accords",
      "difficulty": "medium",
      "source": "BCBS Basel III: Finalising post-crisis reforms (2017); Basel Framework OPE25 standardised approach for operational risk"
    },
    {
      "stem": "According to the US supervisory guidance on model risk management (SR 11-7), which of the following is a core element of an effective model validation framework?",
      "options": [
        "Validation performed mainly by the model developers, since they best understand the model's design.",
        "Exempting vendor models from validation, since the vendor is responsible for their performance.",
        "A one-time validation at development, after which the model is reviewed only if it visibly fails.",
        "Ongoing monitoring and outcomes analysis, such as backtesting, alongside review of conceptual soundness."
      ],
      "answer": "D",
      "explanation": "SR 11-7 names three core elements of validation: evaluation of conceptual soundness, ongoing monitoring, and outcomes analysis such as backtesting. Validation should provide effective challenge from staff independent of model development, should cover vendor models as well as internal ones, and must continue throughout the model's life rather than stopping at implementation.",
      "rationales": {
        "A": "Incorrect: SR 11-7 requires effective challenge from parties independent of model development.",
        "B": "Incorrect: vendor models must also be validated; banks should obtain enough information and do their own testing.",
        "C": "Incorrect: validation is ongoing, with periodic reviews at least annually and continuous performance monitoring.",
        "D": "Correct: conceptual soundness, ongoing monitoring and outcomes analysis are the three core validation elements in SR 11-7."
      },
      "topic": "Operational Risk and Resilience",
      "subtopic": "Model risk and model validation",
      "difficulty": "easy",
      "source": "Federal Reserve/OCC SR 11-7, Supervisory Guidance on Model Risk Management, Section V: Model Validation"
    },
    {
      "stem": "A bank is evaluating a corporate loan with expected annual revenues of USD 5.0 million, annual operating costs of USD 1.5 million and expected loss of USD 1.0 million. The economic capital allocated to the loan is USD 8.0 million and is assumed to be invested at the risk-free rate of 4%. The tax rate is 30%. The loan's after-tax RAROC is closest to:",
      "options": [
        "21.9%",
        "24.7%",
        "35.3%",
        "31.3%"
      ],
      "answer": "B",
      "explanation": "RAROC = (revenues − costs − expected loss + return on economic capital) × (1 − tax rate) / economic capital. Here: (5.0 − 1.5 − 1.0 + 0.04 × 8.0) × 0.7 / 8.0 = 2.82 × 0.7 / 8.0 = 1.974 / 8.0 ≈ 24.7%. Expected loss is deducted as a cost of doing business, while economic capital, which covers unexpected loss, is the denominator and earns the risk-free rate.",
      "rationales": {
        "A": "Incorrect: 21.9% leaves out the USD 0.32 million return earned on economic capital.",
        "B": "Correct: (5.0 − 1.5 − 1.0 + 0.32) × 0.7 / 8.0 ≈ 24.7%.",
        "C": "Incorrect: 35.3% is the pre-tax RAROC; it does not apply the 30% tax rate.",
        "D": "Incorrect: 31.3% is pre-tax and also leaves out the return on economic capital."
      },
      "topic": "Operational Risk and Resilience",
      "subtopic": "Risk-adjusted return on capital (RAROC)",
      "difficulty": "medium",
      "source": "FRM Part II Operational Risk and Resilience: Risk-adjusted return on capital (RAROC) – after-tax RAROC calculation"
    },
    {
      "stem": "Which of the following approaches is most consistent with the Basel Committee's Principles for Operational Resilience?",
      "options": [
        "Focusing efforts on preventing every disruption, since a well-controlled bank should not suffer any.",
        "Treating operational resilience as the IT function's sole job, separate from business continuity planning.",
        "Identifying critical operations, mapping their dependencies and testing delivery within tolerance for disruption.",
        "Setting tolerance for disruption only for in-house operations, as outsourced work is the provider's responsibility."
      ],
      "answer": "C",
      "explanation": "The BCBS principles assume that disruptions will occur and focus on a bank's ability to keep delivering critical operations through them. Banks should identify critical operations, map the people, processes, technology and third parties they depend on, set a tolerance for disruption, and test against severe but plausible scenarios. Responsibility sits with the board and senior management and covers third-party dependencies.",
      "rationales": {
        "A": "Incorrect: the principles assume disruptions will happen and emphasize the ability to withstand and recover from them.",
        "B": "Incorrect: resilience is a firm-wide responsibility overseen by the board and builds on business continuity planning.",
        "C": "Correct: identifying critical operations, mapping interdependencies and testing against tolerance for disruption are central principles.",
        "D": "Incorrect: banks remain responsible for critical operations that depend on third parties, which must be in scope."
      },
      "topic": "Operational Risk and Resilience",
      "subtopic": "Cyber-resilience and operational resilience",
      "difficulty": "easy",
      "source": "BCBS Principles for Operational Resilience (March 2021)"
    },
    {
      "stem": "A bank holds high-quality liquid assets (after haircuts and caps) of USD 120 million. Over a 30-day stress period, its total expected cash outflows are USD 200 million and its total expected cash inflows are USD 180 million. Under the Basel III rules, the bank's liquidity coverage ratio (LCR) is closest to:",
      "options": [
        "60%",
        "600%",
        "300%",
        "240%"
      ],
      "answer": "D",
      "explanation": "LCR = HQLA / total net cash outflows over 30 days, where net outflows = outflows − min(inflows, 75% × outflows). Inflows are capped at 0.75 × 200 = USD 150 million, so net outflows are 200 − 150 = USD 50 million and LCR = 120 / 50 = 240%. The cap ensures the bank holds HQLA against at least 25% of gross outflows instead of relying entirely on inflows during stress.",
      "rationales": {
        "A": "Incorrect: 60% divides HQLA by gross outflows and ignores inflows altogether.",
        "B": "Incorrect: 600% uses uncapped inflows (net outflows of USD 20 million), ignoring the 75% cap.",
        "C": "Incorrect: 300% applies an 80% inflow cap; the Basel III cap is 75% of total outflows.",
        "D": "Correct: net outflows = 200 − min(180, 150) = 50, so LCR = 120 / 50 = 240%."
      },
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Liquidity risk principles and metrics",
      "difficulty": "medium",
      "source": "Basel Framework LCR standard (LIQ30–LIQ40): total net cash outflows and the 75% cap on inflows"
    },
    {
      "stem": "Which of the following statements about a matched-maturity funds transfer pricing (FTP) framework is correct?",
      "options": [
        "A five-year fixed-rate loan is charged the five-year funding curve rate, moving interest rate risk from the lending unit to treasury.",
        "All assets and liabilities are charged the same overnight rate, which keeps interest rate risk with the business units.",
        "Deposit-gathering units receive no FTP credit, because deposits are liabilities rather than income-generating assets.",
        "Transfer rates exclude any liquidity premium, because liquidity costs are already recovered through the capital charge."
      ],
      "answer": "A",
      "explanation": "Matched-maturity FTP charges each asset, and credits each liability, at a rate taken from the funding curve at the point matching its repricing and liquidity profile. This locks in the business unit's margin and moves interest rate and liquidity risk to a central treasury (ALM) unit that can manage them. Business units are then judged on the credit and commercial risks they actually control.",
      "rationales": {
        "A": "Correct: matched-maturity FTP transfers the loan's interest rate risk to treasury at the matching point of the funding curve.",
        "B": "Incorrect: a single overnight rate leaves business units with maturity mismatch risk, which matched-maturity FTP is designed to avoid.",
        "C": "Incorrect: deposit units receive an FTP credit reflecting the funding value of their deposits.",
        "D": "Incorrect: sound FTP includes a liquidity premium so that business units bear the cost of the liquidity they use."
      },
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Funds transfer pricing",
      "difficulty": "easy",
      "source": "FRM Part II Liquidity and Treasury Risk: Funds transfer pricing – matched-maturity FTP and liquidity premium"
    },
    {
      "stem": "The 3-month EUR/USD cross-currency basis is −30 basis points, quoted as a spread on the EUR leg of a swap that exchanges EUR interest for USD interest flat. A euro-area bank that funds itself in euros wants to obtain 3-month USD funding by swapping euros into dollars. Which of the following statements is correct?",
      "options": [
        "The bank's synthetic USD funding cost is about 30 basis points below the direct USD money-market rate.",
        "A negative basis shows that covered interest parity holds, as the forward rate fully reflects the rate differential.",
        "The bank's synthetic USD funding cost is about 30 basis points above the direct USD money-market rate.",
        "The basis affects only the principal exchange at initiation, so the bank's USD funding cost is the money-market rate."
      ],
      "answer": "C",
      "explanation": "A negative EUR/USD basis means the party lending euros and borrowing dollars receives the EUR rate minus 30 basis points on the euros it lends while paying the USD rate flat. Its effective cost of synthetic dollars is therefore about 30 basis points above the direct USD rate. A nonzero basis is a deviation from covered interest parity and reflects strong demand for dollar funding and limits on arbitrage capital.",
      "rationales": {
        "A": "Incorrect: a negative basis makes synthetic dollars more expensive, not cheaper, for the party swapping euros into dollars.",
        "B": "Incorrect: under covered interest parity the basis would be zero; a nonzero basis is a deviation from CIP.",
        "C": "Correct: receiving EUR minus 30 bp while paying USD flat raises the effective USD cost by about 30 bp.",
        "D": "Incorrect: the basis is paid on the periodic interest flows over the life of the swap, so it changes the funding cost."
      },
      "topic": "Liquidity and Treasury Risk Measurement and Management",
      "subtopic": "Cross-currency funding",
      "difficulty": "hard",
      "source": "FRM Part II Liquidity and Treasury Risk: Cross-currency funding – FX swaps, cross-currency basis and CIP deviations"
    },
    {
      "stem": "Over the past five years, a portfolio manager's average annual return in excess of the benchmark was 1.8%, and the annualized tracking error was 3.6%. The portfolio's information ratio is closest to:",
      "options": [
        "2.00",
        "0.50",
        "0.14",
        "0.25"
      ],
      "answer": "B",
      "explanation": "The information ratio is active return divided by tracking error (the standard deviation of active return): 1.8% / 3.6% = 0.50. It measures how much excess return the manager earns per unit of active risk taken against the benchmark, making it the key measure of active management skill, in contrast to the Sharpe ratio, which uses total risk and the risk-free rate.",
      "rationales": {
        "A": "Incorrect: 2.00 inverts the ratio, dividing tracking error by active return.",
        "B": "Correct: IR = 1.8% / 3.6% = 0.50.",
        "C": "Incorrect: 0.14 divides active return by tracking error squared (variance) instead of tracking error.",
        "D": "Incorrect: 0.25 does not follow from the IR definition; it halves the correct ratio."
      },
      "topic": "Risk Management and Investment Management",
      "subtopic": "Portfolio performance measurement and analysis",
      "difficulty": "easy",
      "source": "FRM Part II Risk Management and Investment Management: Portfolio performance measurement – information ratio and tracking error"
    },
    {
      "stem": "In a risk budgeting framework based on VaR, which of the following conditions indicates that a portfolio's allocation across assets is optimal, in the sense of maximizing the portfolio's Sharpe ratio?",
      "options": [
        "Each asset's component VaR is equal across all assets in the portfolio.",
        "Each asset's marginal VaR is equal to zero for every position held.",
        "Each asset's weight is proportional to the inverse of its standalone VaR.",
        "Each asset's ratio of excess return to marginal VaR is equal across all assets."
      ],
      "answer": "D",
      "explanation": "At the optimal portfolio, the extra return gained per unit of extra risk must be the same for every asset; otherwise moving funds from an asset with a low ratio to one with a high ratio would raise the Sharpe ratio. Since marginal VaR measures the change in portfolio VaR from a small increase in a position, optimality requires that excess return divided by marginal VaR be equal for all assets.",
      "rationales": {
        "A": "Incorrect: equal component VaR describes a risk parity portfolio, which ignores expected returns and is not generally Sharpe-optimal.",
        "B": "Incorrect: zero marginal VaR for every asset describes the minimum-risk portfolio, not the maximum Sharpe ratio portfolio.",
        "C": "Incorrect: inverse-volatility weighting ignores both correlations and expected returns, so it is not optimal in general.",
        "D": "Correct: the portfolio is optimal when excess return per unit of marginal VaR is equal across all assets."
      },
      "topic": "Risk Management and Investment Management",
      "subtopic": "Risk budgeting",
      "difficulty": "medium",
      "source": "FRM Part II Risk Management and Investment Management: Portfolio risk – marginal, incremental and component VaR; risk budgeting"
    },
    {
      "stem": "The reported quarterly returns of a private real estate fund are believed to be smoothed according to R*(t) = (1 − φ) × R(t) + φ × R*(t − 1), where R*(t) is the reported return, R(t) is the true return (serially uncorrelated) and φ = 0.5. If the standard deviation of reported returns is 10%, the standard deviation of true returns is closest to:",
      "options": [
        "17.3%",
        "20.0%",
        "14.1%",
        "11.5%"
      ],
      "answer": "A",
      "explanation": "Smoothing makes reported returns an average of current and past true returns, which lowers their variance: Var(R*) = Var(R) × (1 − φ)² / (1 − φ²) = Var(R) × (1 − φ) / (1 + φ). With φ = 0.5, Var(R*) = Var(R) / 3, so the true standard deviation is 10% × √3 ≈ 17.3%. Unsmoothing shows that the reported volatility of illiquid assets understates true risk, which overstates Sharpe ratios and understates correlation with public markets.",
      "rationales": {
        "A": "Correct: Var(R) = Var(R*) × (1 + φ) / (1 − φ) = 3 × Var(R*), so σ = 10% × √3 ≈ 17.3%.",
        "B": "Incorrect: 20.0% simply divides by (1 − φ), ignoring that the smoothed series averages many past true returns.",
        "C": "Incorrect: 14.1% multiplies by √2, which does not match the variance ratio implied by φ = 0.5.",
        "D": "Incorrect: 11.5% makes only a small adjustment and still materially understates the true volatility."
      },
      "topic": "Risk Management and Investment Management",
      "subtopic": "Hedge funds and private markets",
      "difficulty": "hard",
      "source": "FRM Part II Risk Management and Investment Management: Illiquid assets – unsmoothing reported returns of private markets"
    },
    {
      "stem": "A bank plans to deploy a vendor-supplied large language model (LLM) to draft first versions of credit memos, which analysts then review and finalize. Which of the following approaches is most appropriate from a risk management perspective?",
      "options": [
        "Exclude the tool from model risk management, because it produces text rather than numerical estimates.",
        "Rely on the vendor's testing and skip internal review, because the bank cannot access the model's weights.",
        "Bring the tool under model risk governance, with human review of outputs and ongoing monitoring for errors.",
        "Validate the tool once before deployment, because a model with fixed weights cannot change its behavior."
      ],
      "answer": "C",
      "explanation": "Generative AI tools that inform business decisions carry model risk: they can hallucinate plausible but false content, are hard to explain, and can change as vendors update them or as inputs shift. Sound practice brings them into the model risk and governance framework, keeps a human in the loop to review outputs, and monitors performance continuously. Vendor provenance does not remove the bank's responsibility for the tool's use.",
      "rationales": {
        "A": "Incorrect: tools whose outputs inform credit decisions carry model risk whether the output is text or numbers.",
        "B": "Incorrect: the bank remains responsible for vendor tools and must test them for its own use even with limited transparency.",
        "C": "Correct: governance, human-in-the-loop review and ongoing monitoring address hallucination, opacity and drift risks.",
        "D": "Incorrect: behavior can change through vendor updates, prompt changes and shifting inputs, so monitoring must be ongoing."
      },
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Artificial intelligence (AI)",
      "difficulty": "medium",
      "source": "FRM Part II Current Issues: Artificial intelligence – model risk and governance of generative AI; SR 11-7 principles"
    },
    {
      "stem": "Which of the following statements about the private credit market is most accurate?",
      "options": [
        "Private credit loans are mostly fixed-rate, so borrowers were largely shielded from the rise in policy rates in 2022–2023.",
        "Private credit loans are mostly floating-rate, so higher policy rates raise the debt-service burden of leveraged middle-market borrowers.",
        "Private credit funds are mostly open-ended with daily redemptions, which creates large liquidity mismatches for investors.",
        "Private credit portfolios are marked to market daily using observable prices, which makes their valuations highly transparent."
      ],
      "answer": "B",
      "explanation": "Private credit consists mainly of floating-rate, senior secured direct loans to leveraged middle-market companies. When policy rates rise, interest costs pass straight through to borrowers, reducing interest coverage and raising default risk. Funds are mostly closed-ended or have long lock-ups, which limits run risk, but valuations are infrequent and model-based, so losses may be recognized slowly and risks are harder for supervisors to assess.",
      "rationales": {
        "A": "Incorrect: most private credit loans are floating-rate, so rate increases passed directly to borrowers.",
        "B": "Correct: floating-rate terms pass higher policy rates through to leveraged borrowers, raising debt-service burdens.",
        "C": "Incorrect: most private credit vehicles are closed-ended or have long lock-ups, limiting liquidity mismatch.",
        "D": "Incorrect: private credit loans are rarely traded and are valued infrequently with models, so valuations are opaque."
      },
      "topic": "Current Issues in Financial Markets",
      "subtopic": "Private credit and non-bank financial intermediation",
      "difficulty": "medium",
      "source": "FRM Part II Current Issues: Private credit and non-bank financial intermediation (IMF Global Financial Stability Report, April 2024)"
    }
  ]
}
```
