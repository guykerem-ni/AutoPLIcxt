# Status

# Status

Notes

1. Audience configuration  
   1. List of all audiences  
      1. Audience definition \- Filters \== Result Id  
      2. Audience name \== Result name  
      3. Product List Variant (Automation)  
   2. Consults with [Tatiana Zolotukhina](mailto:tatiana.zolotukhina@cappsool.com)(Cappsool)  
2. Real-time  
   1. Get API requirements from [Eyal Matzlavi](mailto:eyal.matzlavi@naturalint.com)  
3. Ideally, Automation needs to “see” all budget spending  
   1. If one result is not automation \- will confound model performance  
   2. For 1 result \=  1 partner, preferred: Automation PLI with only one partner  
4. ETL update: bring result fields to Chart\_Funnel  
   1. **Fact\_Events** to Chart\_Funnel table  
      1. Result Id  
   2. Result Set Match fact events?  
5. Analytics dashboard \- talk with [Natalie Zeller](mailto:natalie.zeller@naturalint.com)

## Next steps

- [ ] Follow up with [Eyal Matzlavi](mailto:eyal.matzlavi@naturalint.com)data science  
      - [ ] Verify automated audience creation based on result set match (winner ID, PLI)  
- [ ] Research ticket [Daiana Lakritz](mailto:daiana.lakritz@naturalint.com)understanding how we resolve automation PLIs

November

- [ ] Model test to ensure in-day distribution of partners (not just 1 partner)

## Open questions

1. When do the rules apply to hide / show products from the PLI?  
2. Do we need to send PLI with the result to create the audience automatically?  
3. How are the Automation type PLIs resolved in pages? (webapps)

# PRD

# Funnel Automation PRD \[In progress\]

# Background

Currently, in marketplaces like Business Loans and Car Loans, users completing a funnel are presented with one top partner recommendation.  
This recommendation is chosen randomly from a limited list of partners due to constraints in our A/B variant system.  
This manual and limited approach restricts the number of partners that can be shown to users and makes it difficult to fully utilize monthly partner budgets and ensure a steady traffic stream.

# Pain

* Difficulty fully utilizing monthly partner budgets  
  1. Spend it all: reach full budget without going over  
  2. Not all-at-once: spreading out spend across month  
  3. Keep consistent pace: don’t drop and rise too sharply  
* Time-consuming manual changes to rotation logic  
* Limited partner recommendations (up to 5\) due to A/B variant system constraints.

## 

## Goals

The primary goal of this project is to leverage the Chart Automation (CA) model to:

| Index | Title | Description |
| :---- | :---- | :---- |
| G1 | Utilize budgets | Ensure that we reach target monthly spend for partners. |
| G2 | Steady traffic | Avoiding situations where budgets are "burned through" too quickly or lead volume drops suddenly. |
| G3 | Automate manual work | Reduce the manual effort currently required by BizDevs and ProductOps in managing partner rotations in PLI. |
| G4 | Enable more result partners | Overcome the 5-partner limitation to provide more variety and potentially increase partner spend. |
| G5 | Model visibility | Provide clear monitoring to business on how automation is performing and budget is spent. |

## Ideal Process

![][image1]

**Process Flow**

1. **Inputs**  
   1. **Budget Input**: Business enters each partner’s monthly budget, which the system uses as the spending target.  
   2. **PLI Input:** Business selects the partners to be presented at the end of each funnel result (using xFunnel), using an “Automation PLI”.  
   3. **Funnel completion**: A visitor finishes the funnel and we capture the final recommended partner as the outcome.  
   4. **Result to Audience**: That outcome becomes the “audience” the system uses to decide who to show next time. Audience connected to the result PLI (both result ID and PLI available in the result\_set\_match)  
2. **Model Calculation**  
   1. **Partner Show/Hide**: Only partners that meet the rules (like country, device, or product) are allowed to be shown.  
   2. **Budget Pacing**: The system breaks each monthly budget into daily goals so spend spreads smoothly through the month.  
   3. **Forecast and shift**: If a partner looks behind or ahead of plan, the system moves exposure to keep budgets on track.  
   4. **Exposure Bounds**: The system caps how much a partner may appear in a day to prevent burn‑through or starvation.  
   5. **Consistent Exposure:** The system ensures partner exposure \- and resulting lead flow volume \- is consistent without sharp rises or drops to provide partners with optimal consistency.  
3. **Serving**  
   1. **Ranking and serve:** A fast API picks the best eligible partner and returns it to the page for the visitor.  
   2. **Delivery and clicks**: The partner is shown, clicks are tracked, and we tie them back to the audience and click-value.  
   3. **Spend and gap**: We update spend and compare it to plan to see who’s ahead or behind budget.  
4. **Conclusion**  
   1. **Cap and control**: Partners stop appearing once they hit their monthly cap, and underspend is minimized by pacing.  
   2. **Hands‑off rotation**: The system keeps adjusting on its own, without daily manual shuffling.  
   3. **Reporting: Dashboards:** show planned vs actual vs forecast with simple drilldowns so teams can monitor at a glance.  
   4. **Test mode**: Changes run in a safe test path before they go live, so we can validate outcomes without risk.

## Requirements

| index | Requirement | DoD (definition of done) | Team | Priority |
| ----: | ----- | ----- | ----- | :---- |
| 1 | “Automation PLI” setting | "Automation PLI" for audience is based on the PLI configured for the result (result set match) | Tucana, ML | Must |
| 2 | Funnel completion capture | On result, emit event with all result set match properties for model use{result\_id, audience\_key, pli\_id, partner\_shown, timestamp, device, geo}. | Tucana | Must |
| 3 | Audience configuration | Use API to turn result \+ PLI variant →audience | Tucana, ML | Must |
| 4 | Audience fields sourced (ETL) | All required audience fields brought to the **chart\_funnel** table, through **fact\_events** | Data/ML | Must |
| 5 | Daily pacing plan calc | Model calculates per-partner daily spend targets for the month (handles month length & proration); plan recomputes after budget changes. | ML | Must |
| 6 | Automation respects rules | Product rules apply. Automation always presents "valid" product selected from the PLI | ML | Must |
| 7 | Daily rebalancing | Daily compares actual vs plan; weights adjust to close gap to budget. | ML | Must |
| 8 | Daily pacing tracking | Surface "plan" table of calculated partner run-rates. For tracking in dashboard. | ML | Should |
| 9 | Consistency smoothing | Rate limiter caps change in share; no partner sharp drops / increases in partner volume, | ML | Must |
| 10 | Rank & Serve API | Single endpoint returns {partner\_id, reason, weights, audience\_key}, | Tucana, ML | Must |
| 11 | xFunnel integration | Funnel calls API on result; renders returned partner; handles fallback gracefully; e2e test path green in CI. | Tucana | Must |
| 12 | Click & value attribution | Track impression/click with audience\_key and partner. Enable dashboard tracking of performance. | ML | Must |
| 13 | Cap enforcement | When spend ≥ monthly budget, partner is automatically excluded from eligibility; re-entry only on next cycle or budget update. | ML | Must |
| 14 | Hands-off rotation | System operates without daily manual edits; manual override exists and logs every change; 2-week pilot shows zero required human tweaks. | ML | Must |
| 15 | Reporting dashboards | Live dashboards for model performance tracking; drilldowns by funnel, partner, segment. | ML | Must |
| 16 | Model Alerts | Alerts for sharp drop / increase in partner volume | ML | Must |
| 17 | API Alerts | Alerts for API errors. | Tucana | Must |
| 18 | Scalability beyond 5 partners | System supports up to 10 partners per PLI. | ML | Must |

# Appendix

## Technical details

1. CCP details  
   1. Vertical\_Name \= Merchant Services  
   2. Vertical\_Id \= “5b3f29ece84497426256d3ae”  
   3. Site\_id \= “

# Log

# PLI Automation Log

# 11/2/2026

Notes

1. Budget set on the Deal (LG deal as opposed to Channel)  
2. Separate budget for MC deal  
   1. PPC 130K \- Simplified Decisions  
   2. MC 30K \- BestMoney  
3. Hierarchy  
   1. 1 brand  
   2. Channel vs. Funnel  
   3. Multiple deals \- per **Site**  
4. In-month changes  
   1. Moving from PPC to MC  
5. Flow  
   1. Daily \- reviewing run-rates  
   2. Assessing run-rate vs. budget (%) to see over/under  
   3. Updating logic  
      1. Rotation logic in PLIs  
      2. Moving budgets  
6. “Lead Tier” \- learn from funnel what is the “Tier” and send to partner based on this  
   1. Talk to [Avital Granot](mailto:avital.granot@naturalint.com)on how to integrate with AutoPLI  
   2. Talk about timelines / integration  
   3. Movement from PLI per-result to PLI per-tier

What does a successful test look like

1. We will work only with Simplified Decisions \- PPC  
   1. Make sure we can support the budget [Eyal Matzlavi](mailto:eyal.matzlavi@naturalint.com)  
2. We need to meet certain standards  
   1. PPC reference (CCP-Rotation-Logics)  
3. Prioritization  
   1. 100% Leaders & 50% Curve is better  
   2. Prioritization may change within month  
   3. Using “Min Budgets”  
4. Model supports EPV (EPFC)

Sync with [Noam Weisman](mailto:noam.weisman@naturalint.com)(CCP BizDev) on next steps

1. Simulated test was inconclusive  
2. We want to test for a week in production  
3. We need to reiterate our goals / pains here  
4. Our overall objective is to adapt the AutoPLI model to help manage CCP PLIs:  
   1. Less time on manual changes / checks  
   2. Higher EPV outcomes

# 25/1/2026

Next Round of Testing with CCP

1. Previous testing was limited because the model could only observe the actual partner impression-share, without controlling it  
2. We recommend a week of testing in production to see the model-based partner proportions  
3. The model optimizes for EPV based on budget constraints

General Recommendations:

1. Set Max Budget for all partners  
2. Set Min Budget ***only*** for key business partners that must hit target  
3. Set fixed positions on all partners in first 2 days of month to “jumpstart” model

Next steps

1. Setup call with business (BizDev [Noam Weisman](mailto:noam.weisman@naturalint.com), PPC [Nimrod Macover](mailto:nimrod.macover@naturalint.com)) and data science ([Omri Bouchnick](mailto:omri.bouchnick@naturalint.com))  
2. First priority: establish “Goal”  
   1. Optimize EPV in vertical \-\> General Recommendations  
   2. Evenly spend all partners \-\> Fixed positions  
   3. Spend all Leaders budget \-\> Fixed position \+ min budget

# 21/1/2026

## AutoPLI for Budget automation in funnels

1. Main issue is not spending all budgets  
   1. Can’t meet Max budget for all partners  
   2. Need Min budgets  
2. Model recommends next day action  
   1. It looks at what actually happened MTD  
   2. Not what would have happened if our recommendations were applied  
3. Caring / controlling   
4. Recommendation: Testing in production for 3rd week of the month

How model works

1. Model does optimize for EPV   
2. Model looks at 28 days back  
3. Only recognizes EPV of partners that were shown in the last 28 days   
4. Min/Max budget for everyone “breaks” the optimization because there are too many constraints  
5. Suggested:  
   1. Only place Min budget for key partners that must be met (these are hard constraints)  
   2. Fixed positions on new partners

Action items

1. Q: Are we optimizing just for budget spend or also EPV  
2. Charts  
   1. 

# 22/12/2025

1. When scale doesn’t meet thresholds, model defaults to static positions \- in effect will always show the same partner in \#1  
   1. \<10 weekly conversions  
   2. \>15 weekly conversion   
2. 

# 17/12/2025

1. We need to bring the partner\_id to chart\_funnel (in addition to all the other clickout fields): [https://naturalintelligence.atlassian.net/browse/DAI-25099](https://naturalintelligence.atlassian.net/browse/DAI-25099)  
2. 

# 15/12/2025

Dev Sync open questions

1. How do we identify in which verticals and which audiences we need to configure?  
   1. **Decision:** Where PLI has one variant of type automation  
   2. Follow-up: How do we scale this?  
2. Real-time API  
3. 

# 10/12/2025

POM sync

# 03/12/2025

### Sync

[Roi Livne](mailto:roi.livne@naturalint.com), [Eyal Matzlavi](mailto:eyal.matzlavi@naturalint.com)

1. Audience configuration \- defining the right payload  
   1. Vertical Id  
   2. Spl\_var\_id  
   3. PLI id  
2. Real-time API \- likely already supported through xsite event

Follow-up considerations

1. No more than 1 result in result set match where we would like to use PLI

# 26/11/2025

What do we still need to run the test? [Eyal Matzlavi](mailto:eyal.matzlavi@naturalint.com)

1. PLI automation config  
   1. We need automation for each unique PLI to appear in results  
   2. Total number of products \- how many to return (should be 1\)  
   3. All products should be only on \#1 or Hide  
2. Budgets for Dec  
3. Chart Funnel data  
   1. Site\_id  
   2. Vertical\_id  
   3. Segment\_id  
   4. Result\_id \= STEP\_WINNER\_ID (need to bring)  
4. See example flow with test parameter here:  
   [https://www.simplifiedecisions.com/merchant-services?test=automation](https://www.simplifiedecisions.com/merchant-services?test=automation)  
5. 

# 25/11/2025

PLI Automation for MPs sync with

1. Main issue: at the end of the funnel there’s just a single-partner result

Configuring xFunnel & xBox PLIs

1. https://ni-xbox.naturalint.com/dashboard/productLists/edit/6925c288d42b9cd7deee58ba?siteId=6304870b72eb8ca638e05be4\&verticalId=6419a3e82c13484f48601704\&reload=true\&backTo=%2Fdashboard%2FproductLists\&resetEntity=true\&varId=6925c288d42b9cd7deee58b9

# 24/11/2025

Sync with Daiana  
שיחה קצרה על העתיד של  PLI Automation

**מטרה**  
תמונה משותפת של PLI  
טווח ארוך וטווח קצר

**היום**

1. שימוש נמוך מאוד ב-charts  
2. ניסוי להשמיש לאוטומציה של budgets ב-funnels  
3. להסביר את הערך ל-PMs (שני / אביטל)

**טווח קצר**  
לייצר אוטומציה יציבה של budgets עבור ה-marketplaces, שלא דורשת מאמץ ידני

1. ניסוי מוצלח ב-marketplaces, הרחבה מ-ccp ל-business loans  
   1. אודיינסים אוטומטים  
   2. קינפוג פשוט של PLIs (לתאם עם Ops)  
   3. שקיפות של ביצועים (סגנון xfunnel?)  
2. מחקר על גרסה מחודשת ב-charts, ב-2 כיוונים…

**טווח ארוך**  
פיצול ל-2 מערכות נפרדות לשיפור עבודת הביזנס, עם דגש על שקיפות ושליטה על ביצוע שינויים

1. מערכת ניהול budgets אוטומטית \- הרחבה של יכולות הביזנס  
   1. לראות מה ה-run rate של כל פרטנר ואיך זה מתכנס עם ה-budget  
   2. לזהות אוטומטית פערים  
   3. להמליץ על שינויים ב-PLIs ספציפיים  
   4. לאפשר שינוי במהירות (בלי מלא טסטים)  
2. מערכת התראה על פערי EPC  
   1. מצב בו \#1 עם EPC יותר נמוך מ-\#2  
   2. זיהוי של שינויים שיכולים להביא ל-revenue/VMM יותר גבוה  
   3. התראה על הזדמנות במקום משחק אוטומטי של ה-chart \- ברמת PLIs  
   4. רק על פערים משמעותיים (פער של הממוצע של ה-30 ימים האחרונים)

שאלות

1. מה אנחנו יכולים ללמוד מ-xfunnel?  
   1. שליטה ושקיפות ב-״flow״ של טראפיק ל-PLIs שונים  
2. האם היינו יכולים לבנות את צד הפלטפורמה מחדש? לעטוף מחדש את המודל  
   1. מה המשמעות של Automation PLI? שזה מאפשר fixed positions / עוד?  
   2. אודיינסים יהיו מוגדרים אחרת בשביל מימוש אילוצים?  
3. מי צד הפיתוח בפלטפורמה? אטלס רק על funnels?

ניהול מוצר \- אטלס

1. מה העדיפות / חשיבות של המשימות  
   1. פריוריטי  
   2. עלות  
2. השאלות:  
   1. איך הן יכולות להשתמש בזה?  
   2. חסכון זמן קונפיגורציה, זמן, אנליזה  
3. איך משיגים ״כן״ \- מראים  
   1. איך זה ייעל / ייראה  
   2. להראות ויזואלית על המערכת \- לא תאורטית (xfunnel staging)  
   3. ב-personal loans \- אם נכניס אוטומציה

# 25/11/2025

1. Does chart automation work with Vendors?  
2. How will it work with Car Insurance?  
   1. Partners (direct) \- Deals / revshare  
   2. Vendors \-   
3. Budget automation  
   1. [Shani Priel](mailto:shani.priel@naturalint.com) \- less relevant  
   2. [Avital Granot](mailto:avital.granot@naturalint.com)\- more relevant  
4. Because chart automation couldn’t work for Car Insurance, developed their own method (Manual Bid, estimated, PLI variant)  
   1. Manually calculated estimated EPC for Directs/RevShare \- place at PLI, then all partners have EPC or estimated, charted sorted by (estimated) EPC  
   2. Need to recalculate manually, consider credit scores to break traffic  
   3. EPC optimization doesn’t consider CTR / CR  
5. Ideally \- arrange chart (partner to show) to optimize EPV

# 20/11/2025

## Data ETL sync

1. PLI context  
   1. Chart component filtered \- taxonomy\_context\_header  
   2. **Xsite component \- complimentary event**

## Sync with Atlas

Scope: only for use-cases rendered in the funnel

1. Result ID \- RESULT SET MATCH  
   1. STEP\_WINNER\_ID  
   2. PLI ID  
   3. Taxonomy context header  
      1. Site  
      2. Vertical  
      3. Segment \- DON’T HAVE  
2. Chart / PLI component filtered \- chart event  
3. Single partner / thank you

Options:

1. Report “chart\_component\_filtered” event  
2. Use the existing context data from result\_set\_match  
3. Hybrid \- start with ad-hoc fill-in and then 

# 19/11/2025

Notes for retro

1. We were not aware of all requirements for test early enough \- Data Science did not do necessary checks to communicate the full requirements from the xFunnel team  
   1. PLIs to create  
   2. Event fields to bring (beside result\_id)  
2. Delay caused by team changes between Tucana and Atlas (new) caused PMs to “block” development and delay sprint  
3. No ownership from frontend side for long time  
4. PRD kick-off did not successfully transfer responsibility and ownership to both teams (xFunnel, Data Science)

# 16-11-2025

1. What exactly do you need to get from the funnel completion?  
   1. Send event  
   2. Audience configuration  
   3. PLI configuration

# 09-11-2025

1. Business loans \- different lead quality, different rotation  
   1. Monthly revenue  
   2. Credit score  
   3. Business age  
2. How do we make sure we give partners a good distribution of quality (high, mid, low)  
3. How do we make sure we don’t spend all budgets on low quality leads?  
4. Eligibility \- this partner can only show if these answers were selected. Eligibility requirements for each partner.  
   1. Using this alongside different funnel variants (flows) to manage the traffic volume to each partner  
5. Types of control  
   1. 38% of leads should be high-quality \- Fundera  
   2. Typical: see total amount spent, only 8% of total funded (Funded Loan Amounts)

# Wednesday, 29 October 2025

Scope and intent

* Build a Funnel Automation capability that uses Chart Automation (CA) modeling to select and pace result partners after users complete funnels (e.g., Business Loans, Car Loans).

* Replace random “top partner” selection (limited by 5-variant constraint) with budget-aware, steady-pacing, rules-compliant serving.

Core pains we’re solving

* Budget utilization: hit monthly targets without overspend.

* Pacing: spread spend smoothly; avoid spikes/drops.

* Rotation effort: remove manual shuffle work.

* Partner variety: overcome 5‑partner cap to increase partner exposure and spend.

* Visibility: provide clear monitoring of planned vs. actual vs. forecast; add test/safe mode before prod.

Goals

* G1 Utilize budgets: Reach monthly spend targets.

* G2 Steady traffic: Keep partner exposure and lead flow consistent.

* G3 Automate manual work: Reduce BizDev/ProductOps overhead.

* G4 Enable more result partners: Lift the 5‑partner limit for end-of-funnel results.

* G5 Model visibility: Provide dashboards/alerts that explain decisions and spend.

Ideal process (end state)  
 Inputs

1. Budgets: Monthly per partner. These become spend targets.

2. Automation PLI: Per funnel result, define eligible partners through xFunnel.

3. Funnel completion: Capture final recommended partner (outcome).

4. Audience linkage: Outcome (STEP\_WINNER\_ID) defines the audience used for next-time serving.

Model calculation

* Eligibility: Enforce rules (geo, device, product) per partner.

* Budget pacing: Convert monthly budgets to daily goals; monitor plan vs. actual.

* Forecast & shift: Increase/decrease exposure when behind/ahead of plan.

* Exposure bounds: Cap daily share to prevent burn-through/starvation.

* Consistency: Smooth exposure to keep lead flow stable (minimize sharp swings).

Serving

* Rank & serve: Low-latency API returns best eligible partner per audience.

* Track: Attribute page delivery, clicks, and value to audience/partner.

* Spend & gap: Update spend, monitor deltas vs. plan.

Conclusion & controls

* Cap on hit: Stop serving once a partner reaches its monthly cap; minimize underspend through pacing.

* Hands-off rotation: The system continuously adjusts; no daily manual shuffling.

* Reporting: Dashboards with planned vs. actual vs. forecast and drilldowns.

* Test mode: Run changes safely before prod to validate logic and impact.

Technical context

* Primary audience dim: STEP\_WINNER\_ID (result served at funnel end).

* Related dims: STEP\_WINNER\_PLI\_ID, STEP\_WINNER\_PLI\_VAR\_ID.

* Source: PUBLIC.V\_XFUNNEL\_FLAT.

* Data additions: Add fields to DLK\_VISITOR\_FUNNEL\_DWH\_PRODUCTION.CHART\_FUNNEL\_DATA; calling model via TUCANA.

* Question: Auto-create audience per STEP\_WINNER\_ID? Evaluate Cappsool’s API approach to avoid manual audience config.

Known constraints and rules

* Budgets: Monthly; Min \= Max \= Target supported; update intra-month via row append.

* Partner weight/priority: Optional selector for dynamic verticals.

* Consistency guardrail: Ensure % drop isn’t above a limit to keep steady lead volume.

* CTR counting: Align Top3/Carousel attribution with CA behavior so off‑chart conversions are counted correctly.

* Multiple conversion types supported: click-through, lead, QL, sale (lag considerations: ≈1.5 days; weekends longer).

Next steps (near term)

1. Define and create STEP\_WINNER\_ID audiences (auto or assisted).

2. Set up new “Automation PLIs” per result.

3. Test mode: Validate outputs pre‑prod (API eligibility, pacing curves, exposure caps).

4. Connect to production: Enable serving, monitoring, and alerts.

Reporting & alerts (MVP)

* Planned vs. actual vs. forecast spend by audience/partner.

* Run-rate vs. time-in-month with risk flags (behind/ahead of plan).

* Exposure stability: Alert on sharp increases/drops; steady‑flow checks.

* Configuration QA: Empty audiences, “Other” share \>20%, non-model visit spikes.

Appendix

* CCP Merchant Services

  * Vertical\_Name: Merchant Services

  * Vertical\_Id: 5b3f29ece84497426256d3ae

# Friday, 24 October 2025

Design clarifications

* “Result \= audience” approach endorsed: Outcome STEP\_WINNER\_ID defines the serving audience.

* New PLI type: “Automation PLI” per funnel result to enable more than 5 partners.

* Budget input: Support Min \= Max \= Target; allow intra-month update (new row).

* Testing: Add explicit test path to validate serving and pacing before production traffic.

Data & platform actions

* Add fields (STEP\_WINNER\_ID and related) into Chart Funnel DWH.

* Evaluate Tucana for audience auto-creation and model calls.

* Confirm how to bypass manual audience config where feasible (Cappsool-like API).

Open questions

* Can we auto-create audiences per STEP\_WINNER\_ID at scale?

* How do we count CTR across Top3/Carousel components to avoid under-attribution?

* What’s the allowable max % drop for consistency without harming budgets?

# Thursday, 23 October 2025

Model and configuration notes

* Rotation PLIs per funnel outcome; “Rotation” type in xFunnel configured.

* Shift from percentage-based rotation toward budget spend as primary lever.

* Audiences source: PUBLIC.V\_XFUNNEL\_FLAT; dims as above.

* Business rules: Min audience size thresholds, fallback “Other” behavior documented.

# Monday, 15 September 2025

## Audience definition parameters (Daiana sync)

* Flow profile fields, Result (RESULT\_WINNER\_ID), PLI/variant included as audience keys.

* Preference: Use result as the audience key to minimize manual rework when flows change.

# Wednesday, 10 September 2025

## Implementation direction

* Result \== audience formalized.

* “Automation PLI” concept agreed for funnels (more than 5 result partners).

* Add “result” event and propagate through data pipeline.

# Whiteboard

AutoPLI for Funnels sync with POM

1. Goal  
   1. Shared understanding  
   2. Why AutoPLI matters here  
   3. How to work together  
2. Why   
   1. Higher profit with less manual work  
   2. **Today:** Budget automation  
   3. **Future:** Higher EPV by optimizing partner to present  
3. How  
   1. Attach PLI to result  
4. Questions for POM  
   1. Current work with results / PLIs  
   2. Other pains to recognize  
      1. Can’t archive PLIs  
   3. Current methods of managing traffic  
      1. Flows  
      2. Question \- Results  
5. Suggestions  
   1. One PLI Automation with multiple variants

# deck

Here’s a focused PM‑oriented slide outline for the PLI Automation Model.

**1\. Pains Today**

* **Budget utilization:** Hard to hit monthly targets without overspend or underspend.  
* **Volatility:** Traffic and exposure swing day‑to‑day; partners see spikes and droughts.  
* **Manual rotation:** Time‑consuming edits; limited to up to 5 partners per result.  
* **Low visibility:** Limited monitoring of planned vs actual vs forecast; slow feedback loops.

**2\. Solution: PLI Automation Model**

A lightweight serving layer that automatically selects the end‑of‑funnel partner using budgets, rules, and pacing. It turns each result’s audience into a controllable rotation, smooths exposure, and operates hands‑off with a test mode.

**3\. Value Proposition**

* **Maximize budgets:** Daily pacing plan keeps spend on track through the month.  
* **Steady flow:** Consistency guardrails reduce sharp exposure changes.  
* **Scale partners:** Support beyond the 5‑partner cap for richer rotations.  
* **Rule‑compliant:** Always shows eligible products (geo, device, product).  
* **Operational ease:** Hands‑off rotation with clear dashboards and alerts.

**4\. How It Works (High‑Level)**

* **Inputs:** Monthly budgets; “Automation PLI” per funnel result; funnel completion outcome.  
* **Audience linkage:** Result outcome defines the audience used for next‑time serving.  
* **Model logic:** Valid partners only; daily plan; rebalancing if ahead/behind; exposure caps; smoothing.  
* **Serving:** Fast API ranks and returns a partner; clicks and value are attributed to the audience.  
* **Monitoring:** Planned vs actual vs forecast; budget caps stop serving automatically; alerts flag anomalies.

**5\. Final Slide: The Ask (xFunnel PMs)**

* **Task 1: Real‑time API connection**  
  Call the Rank & Serve endpoint on funnel completion to return the end‑of‑funnel partner.  
  * Inputs: **STEP\_WINNER\_ID** plus contextual properties (audience\_key, pli\_id/variant, device, geo, timestamp).  
  * Output: {partner\_id, reason, weights, audience\_key}.  
  * Behavior: Render returned partner; handle graceful fallback; log impression/click with audience\_key.  
* **Task 2: Offline audience auto‑configuration**  
  Schedule an API call that converts existing result sets into audiences automatically (result \+ PLI variant → audience), removing manual setup.

References: [WA-13641: Call real-time API for automation result](https://naturalintelligence.atlassian.net/browse/WA-13641), [WA-13592: Connecting xFunnel to Result Automation](https://naturalintelligence.atlassian.net/browse/WA-13592)

* ces automatically—no manual setup.

# MKPL CMAB

1. למה?  
   1. מה קורה היום?  
   2. מה הכי כואב?  
   3. מה הצורך הכי חשוב?  
2. מי?  
   1. מי צריך?  
   2. מי הכי מרוויח?  
   3. מי הכי יודע?  
3. איך?  
   1. איך נראית הצלחה?  
   2. איך מתקדמים?

Car insurance

* Huge vertical 1.5m monthly visits  
* Diverse channels  
* Funnel collect info  
  * Sells leads offline (Cake)  
  * Displays result chart that can include direct / aggregator partners  
    * Aggregators (type of Vendor) send bids  
      * Quin Street  
      * MediaAlpha  
    * Vendor is someone we have an integration with  
    * Direct are displayed as products on chart  
* I want to present partners in rank order of who pays most  
* (Kibana) Car Insurance \- User Flow Dashboard  
  * Sitehost \= partner  
  * Cpc \= how much they will pay for a click  
* How much revenue will I get for a click?  
  * Aggregators \= API Bid (CPC in Quinstreet, Bid in MediaAlpha)  
  * Direct \= Manual Bid, this is the Estimated CPC, broken down by traffic type  
* PLI Sorting \- developed in Car Insurance \[what is in use today\]  
  * Takes API Bid, if no API Bid takes Manual Bid  
  * Today a different PLI is required for each audience, with its own Manual Bid

Pains

1. Manually creating PLIs and Manual Bids  
   1. Proposed solution \= automated calculation of “Automated Bids” created by analytics  
2. Main Pain: End chart is optimized for Bids (CPC)  
   1. Currently only optimizing for EPC *not* EPV  
      1. EPV at partner level  
      2. EPV at *chart* level  
   2. Must take into account CTR (click magnet partners)  
   3. Doesn’t take into account large CPC bids \= I want to display only the highest paying partner

Hypothesis

1. We should present top paying partners and hide all those below “cliff”  
2. Today we calculate EPC per sources but not other features \- it’s not how much we will actually get for the click

3. The manual automation provided 40% uplift \- incredibly value 

Next steps

1. Talk to [Yair Leshem](mailto:yair.leshem@naturalint.com) on EPC model

[image1]: <data:image/png;base64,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>