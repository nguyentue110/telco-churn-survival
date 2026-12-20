# Speaker script (10 minutes, 13 slides)

Read slowly. Each slide has a **key word** to remember and a bridge to the next slide.
Total: about 1,150 words. Time: about 10 minutes at 115 words per minute.

---

## Slide 1 — Title (10 s)
**Key word: time.**

"Hello. My name is Nguyen Van Tue. Today I will talk about customer churn in telecom.
My whole talk is about one word: **time**. Not only who leaves, but when."

---

## Slide 2 — Why This Problem Matters (50 s)
**Key word: catch.**

"A telecom company has 7,043 customers. About 1 in 4 left. Each loss means recurring revenue gone.
Why does this matter? A retention team cannot call everyone. They need to know who is at risk, and when.
Here is the catch: the usual question, 'will they churn?', gives the same label to someone who left in
month 2 and someone who left in month 60. That throws away the timing the team needs.
So to answer 'when', we need a special tool.

*Bridge: So I ask three questions. Each one is a different slice of the same problem.*"

---

## Slide 3 — Research Questions (40 s)
**Key word: three slices.**

"RQ1: which groups leave early? RQ2: which factors change that risk? RQ3: can we trust the result?
Think of them as three slices of one problem: explore, model, trust.
Notice I did not start with a model. I start by looking at the data.

*Bridge: To answer them, here is what the data looks like.*"

---

## Slide 4 — The Data (45 s)
**Key word: two things.**

"Here are three real rows. Row 1: a new customer, one month, still here. Row 2: 34 months, one-year
contract, still here. Row 3: left at month 2. Tenure is months with the company; Churn is whether
they left. To build the curve, these two are enough. The other columns explain the differences:
household, the monthly bill, TechSupport, and the three choices customers make.
These numbers are before cleaning.

*Bridge: Let us look at the whole dataset in pictures, before we touch it.*"

---

## Slide 5 — Explore the Data Before Modelling (35 s)
**Key word: 651.**

"On the left, the class balance: 5,174 stay, 1,869 leave. On the right, tenure by churn.
Departures cluster early. Look at the tall last bar, 69.6 to 72 months: it holds 651 customers,
many still active. Remember that bar. It is the reason we need survival analysis.

*Bridge: Before modelling, we clean the data, and every choice has a reason.*"

---

## Slide 6 — Cleaning the Data (45 s)
**Key word: reasons.**

"Why: time zero has no follow-up; TotalCharges leaks because it grows with time; two levels mean
the same thing; seven service flags overlap. What: remove 11 rows, drop or merge columns. Result:
7,032 customers and 14 variables, ready to model. We do not keep a column just because it exists.

*Bridge: Now the interesting part. Those 651 customers at 72 months have not left. What do we do with them?*"

---

## Slide 7 — From 5 Customers to a Curve (70 s)
**Key word: arrow.**

"Both figures are illustrations, not real data. On the left, five customers. X means they left.
An arrow means they are still here at the end: we only know they stayed at least that long.
That is right-censoring. We cannot call them permanent stayers, and we cannot drop them.
On the right, the same five customers build the curve. At month 12, one of five left, so the curve
drops to 0.8. At month 24, one is still here, so the curve does not drop; it just continues.
The curve falls 1, then 0.8, then 0.533, then 0. Reading it means asking: when does it cross 0.5?

*Bridge: Once we can draw the curve, we can ask what makes a curve lower. That is the Cox model.*"

---

## Slide 8 — The Model, in Plain Words (70 s)
**Key word: ratio.**

"Hazard is the risk of leaving in the next month, among customers still here. Cox ranks who leaves
earlier, and how much each factor changes that. The number is a hazard ratio, HR. One means no
difference. Below one means lower risk and a longer stay. Above one means faster departure.
Two-year contracts have HR 0.035 versus month-to-month: about 96.5 percent lower hazard.
Look at the picture: two-year is on the blue side, fiber is on the red side.
The C-index is 0.854, tested with five-fold cross-validation, on data the model had not seen.
Among comparable pairs, we rank correctly about 85 times out of 100.
One assumption: the effect is the same at month 2 and month 60. We will check it later.

*Bridge: First, let us just look at the curves.*"

---

## Slide 9 — RQ1: Which Groups Leave Early? (55 s)
**Key word: 35.**

"Here are contract and internet. The dashed line marks 50 percent still with us. Where a curve
crosses it, half that group has left. Month-to-month crosses at 35 months, fiber optic at 65.
The difference is very unlikely to be chance: p below 0.001.
Colors differ per chart, so read the legend, not the color.

*Bridge: Payment method shows the same kind of pattern.*"

---

## Slide 10 — RQ1: Payment Method (25 s)
**Key word: 47.**

"Electronic check crosses 50 percent at 47 months; the other methods stay higher. Again, p below
0.001. So three factors carry information about timing.

*Bridge: Curves show differences. The model separates each factor's role.*"

---

## Slide 11 — RQ2: What Drives the Hazard? (55 s)
**Key word: unstable.**

"This is the forest plot. Left of 1 means stays longer; right of 1 means leaves sooner.
The red dashed line is 1. Two-year is far left, one-year next. TechSupport and bank transfer are
also on the safe side. Fiber looks large, but look at the small chart below: the same variable
gives three answers when we change the model. 3.84, 1.80, 1.29. We do not act on it.

*Bridge: But the model assumes each effect stays the same over time. Is that true?*"

---

## Slide 12 — RQ3: Does the Effect Stay the Same? (50 s)
**Key word: tilted.**

"These are four example variables. A flat line means a constant effect; a tilted line means the
effect changes. Here the lines are not flat. The check finds 8 of 14 factors change, and the formal
test makes that precise. Stratifying by contract reduces it to 6 of 12; the first 36 months give
7 of 14. So the effect we report is a time-averaged effect, not a constant one.
Also, we only see a snapshot, not when each customer joined.

*Bridge: So, back to our three questions.*"

---

## Slide 13 — Back to Our Three Questions (40 s)
**Key word: back.**

"When? Month-to-month customers cross 50 percent survival at 35 months.
Which factors? Contract type and payment method are the clearest signals; fiber is unstable.
Can we trust it? Partly, because the effect changes over time.
Limits: snapshot data, and association is not causation. Test any intervention with an A/B test.
To re-run: README, notebooks 01 to 05, then the tables in the zip.
Data come from IBM Telco on Kaggle. Thank you."

---

## If the examiner asks (short answers)

- **What is a C-index?** Among pairs of customers whose order we can compare, the share where the
  model predicts who leaves first correctly. We used cross-validation, so the number is not from
  the training data only.
- **What does a violated PH assumption mean?** The ratio is not constant each month. We report an
  average over the follow-up, and we show what changes after stratification.
- **Why not act on fiber?** Because the number changes with the model: 3.84, 1.80, 1.29. It is
  tangled with monthly charges.
- **Why 14 variables?** We kept demographics, the bill, one support flag, and the three choices.
  Seven other service flags mostly repeat internet type, so we left them out; the full 21-variable
  check is in the paper.
- **Is this causal?** No. These are associations. We need a controlled test before changing policy.
