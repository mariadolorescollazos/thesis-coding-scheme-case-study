# Case Study: Designing a Coding Scheme for 176 Constitutional Review Decisions on the Limits of Executive Power

*Doctoral thesis, PhD in Law and Social Sciences, École des Hautes Études en Sciences Sociales (EHESS), Paris. Defended in 2019, supervised by [Pasquale Pasquino](https://www.idref.fr/057198985) (CNRS–EHESS). Written in French. [Thesis record on theses.fr](https://theses.fr/2019EHES0069) · [Defence announcement (EHESS)](https://cespra.ehess.fr/soutenance/le-role-des-courts-constitutionnels-vis-vis-du-pouvoir-executif-en-amerique-latine-1)*

## Summary

My doctoral thesis (EHESS, 2019) examined whether constitutional reforms in Colombia (1991), Mexico (1994) and Chile (2005), designed to strengthen the independence and powers of constitutional courts, actually enabled those courts to constrain executive power.

Answering this question required operationalising an open legal concept — an "effective" constitutional court — across three different legal systems. There was no settled doctrinal definition of judicial effectiveness that I could simply apply. So, before examining the decisions, I established a working definition: for the purposes of the study, a court exercised its powers effectively when, given a genuine opportunity to constrain the executive, it issued a decision that went against the executive's position.

I translated this definition into a research methodology: a 0/1 scoring framework for assessing institutional design, and a database of 176 judicial decisions, with explicit inclusion criteria and consistent coding rules.

The findings showed that institutional design was necessary but not sufficient to ensure that constitutional courts constrained executive power.

The methodological relevance to legal AI evaluation is direct: both require defining the evaluation standard before examining the output, establishing clear criteria for selecting and assessing cases, and applying those criteria consistently. The central lesson from my doctoral research is that evaluation is only as reliable as the standard against which it is conducted.

## Research question

Did constitutional reforms in Colombia (1991), Mexico (1994) and Chile (2005) make constitutional courts more effective in constraining executive power?

I tested the assumption that institutional design determines judicial behaviour through a comparative analysis of the three legal frameworks and an empirical study of 176 judicial decisions.

The question matters because Latin American constitutions had provided for judicial review since the nineteenth century, yet in practice it seldom held presidents back. The reforms were meant to close that gap, so whether the courts actually used their new powers is a direct test of whether the reforms delivered what they promised.

## 1. Defining what is being measured

The literature offers several general accounts of constitutional efficacy. Some link it to the external support a court needs for its rulings to be obeyed (Przeworski), others to how far review mechanisms succeed in curbing arbitrary acts (Kokott and Kaspar), others to the authority a court commands when it settles major disputes (Stone Sweet). None of them could be applied to a single decision. I therefore tied the concept to observable behaviour: what the court decides when the executive's interests are directly at stake. That made efficacy something I could record decision by decision, in the same way in all three countries.

This definition had two consequences. It told me which decisions to collect (only those where the court actually had that opportunity), and it told me how to label them (by whether the outcome favoured or limited the executive). Everything else in the design follows from it.

## 2. Scoring institutional design with a grid

To compare how far each reform provided for judicial independence, I built a grid covering five institutional factors:

- the appointment method,
- whether judges' terms coincided with those of the appointing authorities,
- the removal procedure,
- the legal instrument determining the number of judges, and
- the legal instrument determining their term of office.

For each factor, I formulated one evaluation question with two predefined answers, scored 0 or 1. For example, a judicial term established in the Constitution scored 1, while one established in ordinary legislation scored 0.

I applied the same five questions and the same scoring rules to all three countries, so that any difference in the results reflected a difference between the reforms, not a difference in how they were assessed. The resulting scores provided a consistent basis for comparing the institutional safeguards across the three reforms.

This follows the logic of a binary evaluation rubric: one criterion, predefined answer options, and a consistent scoring rule designed to minimise subjective assessment.

| Factor (1 = favours independence) | Chile | Mexico | Colombia |
| --- | --- | --- | --- |
| Appointment method | 1 | 1 | 1 |
| Judges’ terms do not coincide with those of the appointing authorities | 1 | 1 | 1 |
| Removal procedure | 1 | 1 | 1 |
| Number of judges set in the Constitution | 1 | 1 | 0 |
| Term of office set in the Constitution | 1 | 1 | 1 |
| **Total** | **5** | **5** | **4** |

*Source: the thesis, Tables 1 and 2. Colombia lost one point because its Constitution requires only an odd number of judges; the exact number, nine, is set by statute.*

The three reforms scored almost the same, 5, 5 and 4. Yet, as section 5 shows, the courts used their powers against the executive in very different ways. That gap between similar designs and different behaviour is the basis of the finding that institutional design was necessary but not sufficient.

## 3. Defining the dataset inclusion criteria

A decision entered the database only if it met five predefined conditions:

1. **Abstract constitutional review with erga omnes effects.** Only decisions reviewing the constitutionality of a norm in the abstract, with effects extending beyond the parties to the case. Individual remedies such as amparo and tutela were excluded.
2. **Officially published full text.** The complete decision had to be available on the court's official website, ensuring that every coding choice could be verified against the original source.
3. **A direct challenge to the executive, decided in the ratio decidendi.** The question before the court had to be an explicit challenge to the executive, one on which the court could choose whether or not to favour the executive’s interests. The court's reasoning on the limits of executive power also had to ground the final decision, rather than appear only as obiter dicta.
4. **Plenary decisions.** Only decisions adopted by the full court were included, ensuring that the analysis focused on the court as an institution rather than on individual chambers.
5. **A determinate legal outcome.** The decision had to contain substantive legal reasoning leading to a ruling either invalidating the challenged norm or upholding its constitutionality.

To build the database, I reviewed every decision published under the relevant mechanism in each country, year by year across the whole period, and applied the five conditions to each one.

**Technical challenge:** In Mexico, the court's official search engine did not allow filtering by keyword, so I worked with a developer who built a crawler to download every published decision and an index to search them by term. That made it possible to screen the full Mexican universe rather than rely on what the official search happened to return.

The database is therefore not a sample: it covers every decision within the defined universe that met the criteria. I also documented the limits of that universe. Decisions published only in official gazettes or specialised legal reviews fell outside it, so the database reflects all officially published decisions, not every decision the courts ever issued.

## 4. Establishing comparability across three legal systems

The three courts did not have identical powers, and no single mechanism existed in all three systems. I therefore did not treat the three mechanisms as equivalent. Instead, I used a functional comparison: in each system, I selected the mechanism that most directly gave the court an opportunity to rule against the executive's interests, and applied the same outcome rule to all three.

| Country | Mechanism examined | Who could initiate review? | What counted as constraining the executive? | Period |
| --- | --- | --- | --- | --- |
| Chile | Presidential supreme decrees | Either chamber of Congress or one-quarter of its members | The Court declared the decree unconstitutional | 1990–2014 |
| Mexico | Electoral laws (proxy) | Political parties, through their leadership | The Court declared the electoral law unconstitutional | 1996–2006 |
| Colombia | Decrees declaring or extending a state of exception | Automatic: the government must send the decree to the Court the day after adoption | The Court declared the decree unconstitutional | 1991–2010 |

**Proxy and its limitation (Mexico):** Mexico required an additional step and carries a specific limitation. Before 2014, the only executive acts subject to abstract review in Mexico were international treaties, and none had been challenged. I therefore used electoral laws as a proxy: rules governing electoral competition could directly affect the governing party's ability to retain power, so a ruling invalidating them could constrain executive interests. The link is indirect, however. Many of the challenged laws were state laws, and after 2000 the party that benefited from them was not always the President's. The Mexican results therefore measure the Court's willingness to correct the rules of political competition against the dominant party, rather than its review of executive acts as such. The third inclusion criterion was applied in the same way: the executive's interests were read through the governing party, so a decision entered the database when the challenged electoral rule favoured the party in power and its validity was the core of the ruling. Choosing a proxy, justifying it and stating where it weakens were all part of the method.

**Why Colombia has only 12 decisions:** Review of state-of-exception decrees in Colombia is automatic and covers every decree, including the many legislative decrees issued under each declaration. I included only the decisions on the decrees that declared or extended a state of exception, because that is where the Court most clearly decides whether to set limits on the executive: it rules on whether the President had grounds to take exceptional powers at all. Between 1991 and 2010 that produced 12 decisions. The plenary criterion excluded none, since the Court reviews these decrees in full session.

## 5. Coding outcomes and handling cases that did not fit the binary rule

The core coding rule was the same in all three countries: a declaration of unconstitutionality counted as the court limiting the executive; a declaration of constitutionality counted as a decision in the executive's favour.

The data did not stay binary. Many decisions upheld part of a norm and struck down the rest, and others ended without a ruling on the merits. Excluding them would have distorted the picture, especially in Mexico, where partial rulings were a third of the cases. I kept them as separate categories:

| Outcome | Chile | Mexico | Colombia |
| --- | --- | --- | --- |
| Constitutional (favours the executive) | 12 | 51 | 6 |
| Unconstitutional (limits the executive) | 8 | 14 | 4 |
| Partially constitutional | 2 | 47 | 2 |
| Inadmissible or dismissed without a ruling on the merits | 5 | 25 | 0 |
| **Total** | **27** | **137** | **12** |

*In all three countries, part of the decisions did not fit a yes-or-no coding. Source: the thesis, Tables 6 to 8 (Chile 1990–2014, Mexico 1996–2006, Colombia 1991–2010).*

One in three Mexican decisions was a partial ruling, and that changed how the Mexican results should be read. Full declarations of unconstitutionality were only 10.2% of the Mexican decisions, but partial rulings were 34.3%, which showed a court willing to engage with the challengers' arguments and give them part of what they asked for.

**Knowing when a binary scheme stops working:** The core rule was binary, and it remained the reference point throughout. The skill lay in recognising, from the decisions themselves, the point at which it no longer described what the courts were actually doing, and in adding categories without abandoning the rule. The same judgement applies to evaluating legal AI: a pass/fail score is useful until a large share of answers is partly right. Past that point, a binary label hides the very information the evaluation is meant to capture.

## 6. What the data showed

All three courts used their constitutional powers to invalidate government-related measures, but the patterns differed, and institutional design alone could not explain them. Reading those patterns required keeping two questions apart: what the numbers showed, and what the courts' legal reasoning explained.

**The quantitative result:** In Mexico, the number of electoral-law decisions rose sharply from 2000, the year the governing party lost the presidency. This suggests that the fragmentation of political power played an important role in shaping the Court's behaviour, as the literature on power fragmentation predicts (Helmke and Ríos-Figueroa). In Chile and Colombia, the number of decisions was too small to show a trend on its own. The counts could establish how often a court ruled against the executive's interests, but not why, or on what legal grounds.

**The legal explanation:** The quantitative analysis was complemented by close readings of key decisions, such as the Mexican Court's 1998 ruling striking down a "governability clause" that guaranteed the largest party a majority in a state legislature, the Chilean ruling on the Transantiago financing decrees, and the Colombian Court's decision blocking a referendum on a third presidential term. The reasoning in these cases showed how the courts justified limiting the executive: by invoking proportional representation, the separation of powers in public spending, and the procedural guarantees of democratic participation. In Chile and Colombia, these close readings therefore carried much of the analysis, and they point more strongly to the role of judges' own understanding of their institutional position and responsibility in a democracy.

Keeping the two apart mattered. A count can show that a court ruled against the executive; only the reasoning shows whether that ruling reflects a change in how the court understood its own role.

The overall finding was that institutional design was necessary, but not sufficient, to explain when constitutional courts acted as effective checks on executive power.

## 7. What I would do differently today

The methodology produced useful findings, but with hindsight I would strengthen its reproducibility and auditability:

- **A written codebook before coding begins.** Each category would have a clear definition, a label and an example. Country-specific legal differences would be documented, while coding labels and decision rules would remain consistent wherever the categories were comparable.
- **A log of methodological changes.** The fifth inclusion criterion aimed to capture decisions with clear outcomes, but partial and inadmissibility rulings ultimately required separate categories. That was the right methodological adjustment. Today, I would document the change as it occurred, including the reason for it and its implications for the analysis.
- **A second coder for a sample of decisions.** Having another researcher independently code a sample and measuring inter-coder agreement would help establish whether the rules were applied consistently, rather than merely being clearly written.

## Why this matters for evaluating legal AI

Evaluating a legal AI system raises methodological challenges similar to those I faced in my thesis:

| In my thesis | In legal AI evaluation |
| --- | --- |
| A 0/1 grid with one question per institutional factor | Binary rubric criteria, each with one question and predefined answers, applied identically to every response |
| Separate categories for partial and inadmissible rulings | Scoring systems that distinguish fully correct, partially correct and non-responsive answers |
| Using electoral laws as a proxy for constraints on the executive, and stating where that proxy weakens | Showing that evaluation criteria actually measure the legal research capabilities they are intended to assess, and identifying where they fall short |
| Documenting coding rules and reflecting on the need for a second coder | Codebooks, evaluator calibration, agreement checks and traceable scoring decisions |

My doctoral research did not involve evaluating AI systems. It did, however, require me to solve a closely related methodological problem: translating complex legal questions into explicit evaluation criteria, applying them systematically to a body of evidence, and making the resulting judgments transparent and reproducible.

## Key references

- Helmke, G. and Ríos-Figueroa, J. (eds), *Courts in Latin America*, Cambridge University Press, 2011.
- Kokott, J. and Kaspar, M., "Ensuring Constitutional Efficacy", in M. Rosenfeld and A. Sajó (eds), *The Oxford Handbook of Comparative Constitutional Law*, Oxford University Press, 2012.
- Przeworski, A., Foreword, in R. Barros, *Constitutionalism and Dictatorship: Pinochet, the Junta, and the 1980 Constitution*, Cambridge University Press, 2002.
- Stone Sweet, A., "The politics of constitutional review in France and Europe", *International Journal of Constitutional Law*, vol. 5, no. 1, 2007.

---

*Author: María Collazos.*
