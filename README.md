# Day 1 — ML Testing Landscape

**Goal:** Understand why testing ML systems is different from testing traditional software, and start your personal test strategy.

**Time:** 1 hour (20 min read → 30 min exercise → 10 min write-up)

---

## 0:00–0:20 — Read & Understand

### Core idea
In traditional software, the same input always produces the same output, and "correct" is defined by your code's logic. In ML systems, "correct" depends on **data**, **the model**, **the training process**, and **the environment** — and the output is often *probabilistic*, not exact.

### The 4 layers where ML systems break

1. **Data bugs**
   - Missing values, wrong data types, schema changes upstream
   - Label errors, duplicated records, leakage (test data accidentally in training)
   - Distribution shift — production data looks different from training data

2. **Model bugs**
   - Model trained on the wrong target / wrong features
   - Overfitting (great on train, bad on real data)
   - Silent failures — model still returns *a* prediction, just a wrong one
   - Non-determinism (different results on different runs/hardware)

3. **Infrastructure / pipeline bugs**
   - Feature engineering code differs between training and serving ("training-serving skew")
   - Wrong model version deployed
   - Serialization issues (pickle/joblib version mismatches)
   - API contract breaks (input schema changes)

4. **Monitoring / drift bugs**
   - No alerting when accuracy degrades over time
   - Data drift goes unnoticed until business metrics drop
   - Feedback loops (model's own predictions change future data)

### Why this matters for YOU as a tester
A traditional tester asks: *"Does the code do what it's supposed to do?"*
An ML tester ALSO asks:
- "Is the **data** trustworthy?"
- "Does the model behave **sensibly** (not just 'correctly')?"
- "Will this **still work** in 3 months when the world changes?"

### Recommended reading (pick at least one, ~15 min)
- Martin Fowler — *"CD4ML: Continuous Delivery for Machine Learning"* (search this title — covers the testing pyramid for ML)
- Google's *"Rules of Machine Learning"* (Rule #4: "Keep the first model simple and get the infrastructure right")
- Eugene Yan's blog — *"Building Machine Learning Pipelines"* (testing section)

---

## 0:20–0:50 — Hands-on Exercise

### Exercise: Map the failure points

Open `failure_map.md` in this folder. For a simple ML system — **"a model that predicts house prices from features like size, location, and number of rooms"** — fill in:

1. **5 things that could go wrong with the DATA** before it reaches the model
2. **5 things that could go wrong with the MODEL** itself
3. **5 things that could go wrong in PRODUCTION** after deployment

For each item, write **one sentence** on how you'd *test* for it (even just an idea — code comes later in the month).

---

## 0:50–1:00 — Write-up

Open `TEST_STRATEGY.md` and fill in the template. This is **version 1** — you'll revisit and expand it as you learn new techniques over the next 30 days.

---

## Deliverables for Day 1
- [ ] `failure_map.md` — completed with 15 failure points + test ideas
- [ ] `TEST_STRATEGY.md` — v1 filled in
- [ ] Push this folder to a new GitHub repo: `ml-data-validator` (you'll add code here starting Day 4)

---

## Tomorrow (Day 2)
Python ML stack refresher — numpy & pandas — and you'll build the dataset loader function you'll test all month.
# ml-data-validator
