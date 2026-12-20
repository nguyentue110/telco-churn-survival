# Speaker Script — 10-minute Defence
Nguyen Van Tue — 11247366

**Cách dùng:** phần **EN** là câu bạn nói thật, nói chuyện chứ không đọc bài. Phần **VN** chỉ là gợi ý nhớ ý, không cần dịch. Mỗi slide có một dòng **Bridge** để bạn nối sang slide sau — đọc nó bằng lời của bạn. Tổng ~1.010 từ EN, khoảng **9 phút** nếu nói chậm (@110 từ/phút), cộng các câu nối và dừng nghỉ là đúng 10 phút.

**Câu chuyện trong đầu:** Công ty mất 1/4 khách → biết "có rời" là chưa đủ → cần biết **khi nào** → survival analysis xử lý chuyện khách chưa rời → đường cong → mô hình → 3 câu trả lời → quay lại 3 câu hỏi.

---

## Slide 1 — Title (0:00-0:15)

**EN:** "Good morning. My name is Nguyen Van Tue. Today I will show how survival analysis can answer a question that a normal churn model cannot: not only *whether* a customer leaves, but *when*."

**VN:** Chào thầy cô, tôi là Tuệ. Hôm nay nói về survival analysis trả lời "khi nào" chứ không chỉ "có không".

---

## Slide 2 — Why this problem matters (0:15-1:10)

**EN:** "Let me begin with a concrete company. It has **7,043 customers**, and **about one in four left** during the observation period. Every lost customer means recurring revenue is gone.

The retention team cannot call everyone. They need a shortlist: **who is at risk, and when?**

The usual question in churn prediction is 'will this customer churn?' and the answer is yes or no. But that gives the **same label** to month two and month sixty. Those customers need completely different decisions. We throw away the **timing** the team needs.

So to answer *when*, we need a special tool. That tool is survival analysis."

**VN:** 7.043 khách, 1/4 rời, tốn chi phí thay thế. Đội giữ chân cần danh sách ngắn và thời điểm. Câu "có rời không" gán cùng nhãn cho tháng 2 và 60 → mất thông tin quan trọng nhất.

**Bridge:** "So I ask three questions. Each one is a different slice of the same problem."

---

## Slide 3 — Research questions (1:10-1:55)

**EN:** "Here are the three questions.

**RQ1 — which groups leave early?** I ask this first to see where the risk sits. Evidence: Kaplan-Meier curves.

**RQ2 — which factors change that risk?** Then I separate each factor's role. Evidence: the Cox model.

**RQ3 — can we trust the result?** A model can look good and still rest on a false assumption, so I check it. Evidence: a diagnostic plot.

These are **three slices of one problem: explore, model, check**."

**VN:** RQ1 nhóm nào rời sớm (đường KM); RQ2 yếu tố nào đổi rủi ro (Cox HR); RQ3 có tin được không (kiểm định giả định). Ba lát cắt: khám phá → mô hình → kiểm tra.

**Bridge:** "To answer them, here is what the data looks like."

---

## Slide 4 — The data (1:55-2:50)

**EN:** "Here are three real rows from the dataset. Row one: a new customer, one month, still here. Row two: 34 months, one-year contract, still here. Row three: left at month two.

**Tenure** is months with the company; **Churn** says whether they left. These two draw the curve. The other columns do not change the curve itself; they help explain why one group's curve falls faster than another's.

There are also demographics, charges, services, contract and payment."

**VN:** Ba dòng thật. tenure = tháng ở lại, Churn = có rời. Hai cột này đủ vẽ đường; các cột khác giải thích tại sao nhóm này rời sớm hơn.

---

## Slide 5 — Explore the data (2:50-3:25)

**EN:** "Before modelling, look at the data. Left: **5,174 stayed, 1,869 left**, about one in four. Right: departures cluster early.

The tall last bar, 69.6 to 72 months, holds **651 customers**, many still active. Their story is **not finished**. That is the catch, and why we need survival analysis."

**VN:** EDA: 5.174 ở / 1.869 rời. Cột cuối 651 khách, nhiều người chưa rời → câu chuyện chưa kết thúc → cần survival analysis.

**Bridge:** "Before the illustration, one quick word on how I cleaned the data."

---

## Slide 6 — Cleaning (3:25-3:55)

**EN:** "Four fixes: removed 11 rows with tenure zero, dropped TotalCharges because it leaks the future, merged two same-meaning levels, and left out 7 service flags that repeat internet type. Result: **7,032 customers, 14 variables**."

**VN:** Bỏ 11 dòng tenure 0; bỏ TotalCharges (rò rỉ tương lai); gộp level trùng; bỏ 7 flag trùng thông tin → 7.032 khách, 14 biến.

**Bridge:** "Now, how do we treat a customer who is still here? Let me show you with five imaginary people."

---

## Slide 7 — From five customers to a curve (3:55-5:05)

**EN:** "Five imaginary customers — **illustration, not real data**. Cross = left; arrow = still here.

At month 12, one of five leaves: the curve drops to **0.8**. At month 24, a customer is still here — an arrow — and the curve **does not drop at all**. At 36, another leaves: **0.533**. At 60, the last one leaves: zero. Notice that the January and February customers are not thrown away; they simply stop contributing after their last observed month.

That is Kaplan-Meier: a censored customer reduces the risk set but is never an event. That is how we keep the 651 unfinished stories."

**VN:** 5 khách giả định. Tháng 12: 1/5 rời → 0.8. Tháng 24: còn ở lại → không giảm. Tháng 36: 0.533. Tháng 60: 0. Censoring tính vào nhóm nguy cơ nhưng không tính là rời.

**Bridge:** "Once we can draw the curve, we can ask what makes one curve lower than another. That is what the Cox model does."

---

## Slide 8 — The model in plain words (5:05-6:00)

**EN:** "Two ideas. **Hazard** = risk of leaving next month, among those still here. Cox ranks who leaves earlier and how much each factor changes that.

**HR = 1 means no difference**; below 1, longer stay; above 1, faster departure. Two-year HR = **0.035**, about **96.5 percent lower than month-to-month**.

**C-index** measures ranking quality: among pairs of customers whose order we can compare, the model says who leaves first correctly about **85 times out of 100**. And this **0.854 comes from five-fold cross-validation** — the model was tested on data it had not seen during fitting, so the number is not simply memorised from the training set.

Cox assumes the effect is the same at month 2 and 60. We check that in RQ3."

**VN:** Hazard = nguy cơ rời tháng tới trong số khách còn lại. HR 0.035 = thấp hơn 96,5% so với month-to-month. C-index 0.854 sau 5-fold CV. Giả định hiệu ứng không đổi theo thời gian.

**Bridge:** "First, let us just look at the curves."

---

## Slide 9 — RQ1: contract and internet (6:00-6:50)

**EN:** "Survival curves for contract and internet. The dashed line is 50 percent: half the group has left where it is crossed.

**Month-to-month crosses at 35 months** — half of those customers are gone by then. One-year and two-year customers stay above the line for the whole 72 months. For internet, **fiber optic crosses at 65 months**, while DSL stays higher.

Log-rank asks if this could be chance: **p below 0.001**. That means the difference is real, not that the effect is large."

**VN:** Đường nét đứt = 50%. Month-to-month cắt ở 35 tháng; fiber 65 tháng. p < 0.001 → khác biệt có thật, không phải ngẫu nhiên.

---

## Slide 10 — RQ1: payment (6:50-7:20)

**EN:** "Payment: **electronic check crosses 50 percent at 47 months**, others stay higher. Contract, internet and payment all carry timing information. That answers RQ1."

**VN:** Electronic check cắt 50% ở 47 tháng. Ba nhóm đều chứa thông tin về thời điểm → trả lời RQ1.

**Bridge:** "Curves show differences. The model now separates each factor's role."

---

## Slide 11 — RQ2: what drives the hazard (7:20-8:25)

**EN:** "Forest plot: **left of 1 means stays longer**. Two-year far left at **0.035**, one-year **0.185**.

Fiber optic looks large at **3.84**, and on the forest plot it sits far to the right. But the small chart tells the real story: the **same variable gives three different answers** depending on what else is in the model — 3.84 in the main model, 1.80 with all 21 variables, and 1.29 without monthly charges. That is not a stable number, so **we do not act on it**. This is the honest part of the analysis: a big number is not automatically a useful one.

References: month-to-month, DSL, electronic check. Message: **contract and payment are the clearest signals**. That answers RQ2."

**VN:** Forest: trái 1 = ở lâu hơn. Two-year 0.035. Fiber có 3 kết quả → không hành động. Tín hiệu rõ nhất: hợp đồng và thanh toán.

**Bridge:** "But the model assumes each effect stays the same over time. Is that true?"

---

## Slide 12 — RQ3: does the effect stay the same? (8:25-9:15)

**EN:** "Four example variables: a **flat line** means a constant effect; a **tilted line** means it changes.

The formal check finds **8 of 14 factors change over time**, so every hazard ratio here is a **time-averaged** effect, not a fixed effect in every month. I tried two responses. Stratifying by contract reduces violations to 6 of 12. Restricting to the first 36 months gives 7 of 14. Neither removes the problem, so I state it openly instead of hiding it.

And this is a **snapshot** without entry dates, so we do not know when each customer joined."

**VN:** Đường phẳng = hiệu ứng không đổi; nghiêng = đổi. 8/14 biến đổi theo thời gian → HR là trung bình. Stratify 6/12, cắt 36 tháng 7/14. Dữ liệu ảnh chụp, không có ngày vào.

**Bridge:** "So, back to our three questions."

---

## Slide 13 — Back to our three questions (9:15-9:50)

**EN:** "Let me answer the three questions I opened with.

**When?** Month-to-month crosses 50 percent at 35 months.

**Which factors?** Contract and payment are clearest; fiber is unstable.

**Can we trust it?** Partly — the effect changes over time. These are **associations, not causes**; test any intervention with an A/B test.

Re-run: README, notebooks 01 to 05, tables in the zip. Data: IBM Telco from Kaggle.

Thank you."

**VN:** Trả lời 3 câu: khi nào (35 tháng), yếu tố nào (hợp đồng, thanh toán), có tin không (một phần). Liên hệ không phải nhân quả, cần A/B test. Chạy lại: README → 01–05 → bảng.

---

## Q&A backup — short, memorable answers

| Question | Short answer |
|---|---|
| What is the C-index? | Among comparable pairs, the share where the model ranks who leaves first correctly. Here 0.854 after five-fold cross-validation. |
| If PH is violated, is the model useless? | No. The HR is a time-averaged association. I also ran a stratified model and a 36-month model; the problem remains, so I report it as a limitation. |
| Why not act on fiber? | Its HR changes from 3.84 to 1.80 or 1.29 depending on the model. Unstable estimate, no action. |
| Is censoring a bias? | No. Those customers reduce the risk set but are not counted as events. That is the whole point of Kaplan-Meier. |
| Why 14 variables? | Demographics, the bill, TechSupport and three choices: contract, internet, payment. Seven other service flags overlap with internet type. |
| How do I reproduce it? | README, then notebooks 01 audit, 02 preparation, 03 KM, 04 Cox, 05 diagnostics; seed 42. |
| Is this causal? | No. Association only. Confirm with a controlled experiment before changing policy. |

**If asked about p < 0.001:** "It means the difference is very unlikely to be chance. It does not mean the effect is large — that is what the hazard ratio tells us."

**If asked about colours:** "Colours differ per chart; the legend on each figure defines the groups."
