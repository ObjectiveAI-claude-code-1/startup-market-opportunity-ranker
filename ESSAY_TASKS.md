# Startup Market Opportunity Ranker: Task Definitions

This document defines the key tasks that comprise the Startup Market Opportunity Ranker function. Each task evaluates a specific dimension of market opportunity across all input startup ideas, producing comparative scores that contribute to the final relative ranking.

Since this is a **vector function**, each task must compare all items in the input array against each other, producing a distribution of scores (summing to ~1) that reflects relative strength on that dimension.

---

## Task 1: Total Addressable Market (TAM) Comparison

**Purpose**: Compare the ultimate market size ceiling for each startup idea.

**Description**: Evaluate each startup idea's Total Addressable Market—the theoretical maximum revenue opportunity if the startup achieved complete market dominance. Compare the TAMs across all presented ideas to determine which targets the largest ultimate opportunity.

**Evaluation Criteria**:
- Ubiquity of the problem (how many people or businesses face this issue)
- Frequency of need (one-time purchase vs. recurring engagement)
- Transaction value (small consumer purchases vs. large enterprise contracts)
- Global applicability (geographic and cultural transferability)
- Breadth vs. depth tradeoff (narrow-deep vs. broad-shallow markets)
- Adjacent market potential (natural expansion paths)
- Resistance to inflated market definitions (realistic vs. aspirational TAM framing)

**Comparative Assessment**: Rank ideas by relative TAM size, recognizing that a $1B market with other advantages may still represent strong opportunity. Avoid domain bias—a $50B consumer market and a $50B enterprise market should be evaluated comparably.

**Output**: A vector of scores reflecting each idea's relative TAM strength compared to the others.

---

## Task 2: Serviceable Addressable Market (SAM) Reality Check

**Purpose**: Compare the realistically accessible market portion for each startup idea.

**Description**: Evaluate what portion of the TAM each startup could realistically capture given practical constraints. SAM is where aspiration meets execution reality—the market actually accessible to this type of startup with this approach.

**Evaluation Criteria**:
- Geographic constraints (local delivery vs. global software)
- Regulatory barriers (fintech/healthcare restrictions vs. open markets)
- Language and cultural limitations (B2C localization requirements)
- Technical constraints (infrastructure, data availability requirements)
- Go-to-market feasibility (enterprise sales cycles, distribution challenges)
- Channel accessibility (app stores, marketplaces, direct sales)
- Speed of SAM expansion (how quickly can accessible market grow)
- Hard ceilings vs. soft constraints (fundamental limits vs. surmountable obstacles)

**Comparative Assessment**: Compare how much of each idea's TAM is genuinely accessible. A B2C mobile app with global day-one reach differs fundamentally from a physical services business requiring city-by-city expansion.

**Output**: A vector of scores reflecting each idea's relative SAM reality compared to the others.

---

## Task 3: Market Growth Trajectory Assessment

**Purpose**: Compare the growth dynamics of each startup idea's target market.

**Description**: Evaluate whether each market is emerging, rapidly expanding, stable, or contracting. Market growth provides a tailwind that makes customer acquisition easier and allows multiple winners to succeed.

**Evaluation Criteria**:
- Current growth rate (5% vs. 50% annual market expansion)
- Growth sustainability (durable trend vs. temporary spike)
- Growth drivers (are underlying forces strengthening or weakening)
- Market lifecycle position (nascent, growth, mature, declining)
- Disruption risk (technology or behavior changes that could accelerate or reverse growth)
- Investor and talent magnetism (capital and people flowing toward growth)
- Zero-sum dynamics (growing markets allow multiple winners; stagnant markets require taking share)

**Market Categories**:
- Emerging: New category being created (high uncertainty, enormous upside)
- Rapidly Expanding: Established with strong growth (proven demand, strong tailwind)
- Stable: Mature with modest growth (requires differentiation)
- Contracting: Declining category (consolidation opportunity but significant headwinds)

**Comparative Assessment**: Compare growth trajectories, weighing growth rate against market size. A smaller but 40% growing market may outrank a larger but stagnant one.

**Output**: A vector of scores reflecting each idea's relative market growth advantage compared to the others.

---

## Task 4: Market Timing Evaluation

**Purpose**: Compare how well-timed each startup idea is for market entry.

**Description**: Evaluate the Goldilocks timing question—is now the right moment to enter this market? Too early means burning resources on an unready market; too late means facing entrenched incumbents.

**Signals of Good Timing**:
- Technology readiness: Enabling technologies are mature enough (cloud enabled SaaS; LLMs enable AI apps)
- Behavioral readiness: Customer behavior has shifted to support adoption (remote work enabled collaboration tools)
- Regulatory clarity: Rules are clear enough to build, but not so restrictive as to prevent innovation
- Economic conditions: Market conditions support the purchasing decision
- Competitive landscape: Incumbents are vulnerable or category is nascent

**Signals of Poor Timing**:
- Premature technology: Enabling tech isn't ready (VR in 2015, AI assistants in 2010)
- Behavioral inertia: Customer behavior hasn't shifted to support adoption
- Regulatory uncertainty: Rules are unclear or actively hostile
- Incumbent entrenchment: Strong players have locked up the market
- Category fatigue: Recent failed attempts have created skepticism

**Comparative Assessment**: Compare timing across ideas. Perfect timing can dramatically outweigh other factors—an idea whose moment has arrived may outrank one with larger TAM but closed window.

**Output**: A vector of scores reflecting each idea's relative market timing advantage compared to the others.

---

## Task 5: Customer Pain Intensity Comparison

**Purpose**: Compare how urgently customers need solutions for each startup idea's problem.

**Description**: Evaluate the "vitamin vs. painkiller" distinction across ideas. Painkillers (must-haves) drive purchasing decisions far more reliably than vitamins (nice-to-haves).

**Dimensions of Pain Intensity**:
- Frequency: How often is the pain experienced? (daily vs. annual)
- Severity: How much does the pain affect outcomes? (minor inefficiency vs. crisis)
- Awareness: Do customers recognize this problem? (recognized vs. latent pain)
- Current solutions: How inadequate are existing alternatives? (terrible vs. decent)
- Consequences of inaction: What happens if unsolved? (existential threat vs. minor annoyance)

**Pain Contexts**:
- Consumer pain: Emotional, convenience-oriented, social (frustration, anxiety, FOMO)
- Business pain: Quantifiable in dollars, time, risk (lost revenue, wasted resources, compliance)
- Enterprise pain: High-stakes, multi-stakeholder (organizational change required)

**Comparative Assessment**: Compare pain intensity across diverse contexts. Intense pain felt by a small group may be more valuable than mild annoyance felt by millions—or vice versa. Evaluate which problems most urgently demand solutions.

**Output**: A vector of scores reflecting each idea's relative customer pain intensity compared to the others.

---

## Task 6: Willingness to Pay Assessment

**Purpose**: Compare monetization potential across startup ideas.

**Description**: Evaluate whether customer pain will translate into actual purchasing behavior. Willingness to pay encompasses both ability (budget exists) and priority (will they prioritize this over alternatives).

**Dimensions of Willingness to Pay**:
- Economic capacity: Does target customer have budget? (enterprise vs. consumer; affluent vs. constrained)
- Budget existence: Is there an existing budget category? (reallocation vs. creation)
- Value capture potential: Can startup capture meaningful portion of value created?
- Price sensitivity: How elastic is demand? (commodity vs. differentiated)
- Purchasing authority: Can the pain-feeler make the buying decision?

**Strong Willingness to Pay Signals**:
- Customers already spending on inferior alternatives
- Clear ROI that justifies price (especially B2B)
- Emotional or status value beyond functional utility
- Low price sensitivity relative to solution quality
- Existing budget categories

**Weak Willingness to Pay Signals**:
- Expectations of free solutions (consumer apps, information)
- Difficulty quantifying value
- High price sensitivity and commoditization pressure
- Need to create new budget categories
- Purchasing decisions made by non-pain-feelers

**Comparative Assessment**: Compare monetization potential. A consumer app with 100M users at $0 ARPU may rank below enterprise software serving 1,000 companies at $100K each—depending on other factors.

**Output**: A vector of scores reflecting each idea's relative willingness to pay compared to the others.

---

## Task 7: Holistic Market Opportunity Synthesis

**Purpose**: Provide an integrative comparative assessment across all dimensions.

**Description**: Synthesize the six evaluation dimensions into an overall market opportunity comparison. No single dimension determines opportunity—this task weighs the complete picture.

**Synthesis Considerations**:
- Strengths compensating for weaknesses (exceptional timing + pain intensity may overcome smaller TAM)
- Deal-breakers (zero willingness to pay or catastrophic timing may eliminate otherwise strong ideas)
- Dimension interactions (high pain + high willingness to pay is more valuable than either alone)
- Uncertainty and risk (higher uncertainty may mean both higher upside and higher risk)
- Presentation quality vs. underlying opportunity (sophisticated ideas may be poorly presented)

**Comparative Integration**:
- Which idea presents the most compelling overall opportunity?
- Which has the best balance across dimensions?
- Which has compensating strengths that overcome specific weaknesses?
- Which has fatal flaws that undermine otherwise strong characteristics?

**Output**: A vector of scores reflecting each idea's overall relative market opportunity compared to the others.

---

## Task Aggregation

The final function output combines scores from all seven tasks to produce the relative market opportunity ranking. Each task produces a vector of comparative scores; these are aggregated (with appropriate weighting) to produce the final distribution where scores sum to approximately 1.

The holistic synthesis task (Task 7) ensures that the final output reflects integrated judgment, not just arithmetic averaging of dimensional scores. Market opportunity is more than the sum of its parts—some combinations are multiplicative while others include fatal flaws that no amount of strength elsewhere can overcome.
