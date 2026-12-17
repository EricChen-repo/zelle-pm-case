# Zelle Group Split: A Business Case for Bill Splitting

### Business Task
Propose a bill-splitting feature for Zelle and build the business case for it. The team's insight is that people don't get paid back after group payments because a Zelle request is "a number without context," not because they are lazy or forgetful. The case covers customer need, competitive position, financial impact, success metrics and a rollout plan.

### Research and Data
- Survey of 32 UC Davis students (May 2026) on how they split costs and what they find inconvenient - View [raw responses](https://docs.google.com/spreadsheets/d/1EIjJPGhr2y6rpnvqmytVD9Xd26pFQ9bb57hUSaMvWgE/edit?usp=sharing)
- Market context from Zelle's first-half 2025 results: about $3.4B moved per day across about 2,300 partner institutions.
- Competitor comparison of Venmo, Splitwise, Zelle today and the proposed Zelle.
- Revenue model with best, base and worst scenarios - View [financial model](https://docs.google.com/spreadsheets/d/1mn0M8a1Cx4lZTerokoZMqMC-ORPM6nRBj0hkD16GFEE/edit?gid=0#gid=0)

### Tools
- Google Sheets for the survey data and financial model
- FigJam for low-fidelity wireframes - View [wireframes](https://www.figma.com/board/useoYB7cJUaXKclKnVAY49/Lowfi-Frameworking-for-Zelle?node-id=0-1&t=1lHrEPAU02gNhlfO-1)
- High-fidelity mockups of the new split flow

### The Proposal
An improved Split Bill, promoted to Zelle's main page:
- Automated receipt scanning, so nobody does the math by hand
- Selectable past transactions to split
- Smart payment groups for recurring contacts
- A status view showing who has paid and who owes, with one-tap reminders

Later phases add Automated Bill Paying (ABP) and a Paze integration.

### Key Findings
- **The pain is in the follow-up.** Of 32 students surveyed, 78% use Zelle to pay friends, 6% use Venmo and 16% split by hand or calculator. 72% felt uncomfortable following up with someone who hadn't paid. Respondents could pick several pain points: following up with non-payers (72%), doing the math (47%) and deciding who bought what (44%). Only 19% reported no problem.
- **Zelle is well placed.** Venmo charges fees for instant transfers and keeps balances in its own app, and Splitwise tracks splits but doesn't move money. Zelle already settles instantly between bank accounts at no fee, but its split tool is basic and hidden away.
- **Cost:** $4.9M over eight quarters: legal compliance $1.5M, software engineer $1.2M, development, QA and deployment $1.3M, UI/UX designer $0.6M and product manager $0.31M.
- **Revenue model:** $\text{Revenue} = (\text{Total Volume} - \text{Baseline Volume}) \times 0.625$. Baseline volume is an assumed 5% of Zelle's average 2025 quarterly transactions (52.5M), and projected volume grows 0.7%, 2% or 5% per quarter in the worst, base and best cases.
- **Return:** Accumulated revenue by year 2, quarter 4 is $50.8M (best), $19.1M (base) and $6.5M (worst). In the base case, $\text{ROI} = \frac{19.13 - 4.91}{4.91} \approx 290\%$. The best case returns about 935% and the worst about 33%. The cumulative result turns positive in year 1, quarter 3 (best), year 1, quarter 4 (base) and year 2, quarter 3 (worst).
- **Success metrics:** a north star of 15% more transaction volume by year 2, quarter 4 (the base case projects about 14.9%), plus a 60% feature adoption rate, an 85% split completion rate and a 40% repeat usage rate.
- **Rollout:** 13 months: 12 weeks to build the feature with compliance and QA, 4 weeks of internal deployment, 8 weeks of partner bank deployment (such as BofA and JPMC), then 12 weeks each for ABP development and for the Paze integration with ABP deployment.

**Limits:** The survey is a small sample of UC Davis students. The baseline share and the $0.625 revenue per net new transaction are assumptions. The cost estimate covers salaries, legal compliance and development only, and ROI covers eight quarters.

### Presentation
- View the full deck: [Group Transfers, Without the Drama](Zelle-Presentation.pdf)
