# Prompt Engineering Project Report

### Few-Shot Prompting · Chain-of-Thought Reasoning · Structured JSON Output

A hands-on study of three core prompt-engineering techniques, run on **Gemini 3.8 Flash** in **Google AI Studio**. Every experiment includes the exact prompts used, the raw model outputs, a scored comparison, and analysis.

---

## Table of Contents

1. [Project Summary](#1-project-summary)
2. [Experiment 1: Zero-shot vs Few-shot Prompting](#2-experiment-1-zero-shot-vs-few-shot-prompting)
3. [Experiment 2: Chain-of-Thought Prompting](#3-experiment-2-chain-of-thought-prompting)
4. [Experiment 3: Structured JSON Output](#4-experiment-3-structured-json-output)
5. [Overall Results](#5-overall-results)
6. [Key Takeaways](#6-key-takeaways)
7. [Repository Structure](#7-repository-structure)

---

## 1. Project Summary

| Item | Detail |
|---|---|
| Model | Gemini 3.8 Flash |
| Platform | Google AI Studio |
| Approach | No-code prompt iteration; every run saved as a screenshot |
| Techniques studied | Few-shot prompting, chain-of-thought, structured output |
| Total test items | 15 (5 per experiment) |

| # | Technique | Task | Conditions compared | Score |
|---|---|---|---|---|
| 1 | Few-shot prompting | Sentiment classification | Zero-shot vs 5-shot | 5/5 and 5/5 |
| 2 | Chain-of-thought | Multi-step math word problems | Direct vs step-by-step | 5/5 and 5/5 |
| 3 | Structured output | Transaction extraction to JSON | Prompt-based vs schema-enforced | 5/5 and 5/5 |

**Headline result:** all six prompt configurations produced fully correct results. Each technique contributed a distinct benefit: few-shot fixed the output pattern, chain-of-thought made every answer verifiable, and schema-enforced output guaranteed a consistent JSON structure with a shorter prompt.

---

## 2. Experiment 1: Zero-shot vs Few-shot Prompting

### 2.1 Objective

Measure how providing examples inside the prompt affects the accuracy and consistency of sentiment classification.

### 2.2 Setup

| Parameter | Configuration |
|---|---|
| Task | Sentiment classification |
| Categories | Positive, Negative, Neutral |
| Test inputs | 5 (identical in both conditions) |
| Few-shot examples | 5 |
| Metric | Classification accuracy |

**Test inputs and expected labels**

| # | Customer feedback | Expected |
|---|---|---|
| 1 | "The product quality is excellent, and the delivery was very fast." | Positive |
| 2 | "I am extremely disappointed with this product. It stopped working after two days." | Negative |
| 3 | "The package was delivered yesterday afternoon." | Neutral |
| 4 | "Amazing customer support! They solved my problem immediately." | Positive |
| 5 | "The price is reasonable, but the product quality is terrible." | Negative |

Input 5 is a deliberately mixed-sentiment case (positive clause, negative clause).

### 2.3 Zero-shot prompt

```text
You are a professional sentiment analysis assistant.

Classify each customer feedback statement into exactly one of these categories:

- Positive
- Negative
- Neutral

Rules:

1. Positive: Expresses satisfaction or appreciation.
2. Negative: Expresses dissatisfaction or disappointment.
3. Neutral: Provides factual information without a clear opinion.
4. Return only the classification results.
5. Do not provide explanations.

Classify the following five statements:

1. "The product quality is excellent, and the delivery was very fast."
2. "I am extremely disappointed with this product. It stopped working after two days."
3. "The package was delivered yesterday afternoon."
4. "Amazing customer support! They solved my problem immediately."
5. "The price is reasonable, but the product quality is terrible."

Return the results in this format:

1. Category
2. Category
3. Category
4. Category
5. Category
```

A single-input version of the prompt (classifying "The product quality is excellent, and the delivery was very fast.") returned:

```text
Positive
```

**Raw output (five inputs)**

```text
1. Positive
2. Negative
3. Neutral
4. Positive
5. Negative
```

### 2.4 Few-shot prompt (5 examples)

```text
You are a professional sentiment analysis assistant.

Your task is to classify customer feedback into
exactly one of these categories:

Positive, Negative, Neutral.

Follow the classification patterns demonstrated below.

EXAMPLES:

Input: "I absolutely love this product.
It works perfectly!"
Output: Positive

Input: "The product is defective and I want my money back."
Output: Negative

Input: "My order arrived on Monday."
Output: Neutral

Input: "Excellent quality and wonderful customer service."
Output: Positive

Input: "I regret purchasing this item. Very poor experience."
Output: Negative

Now classify the following five new customer feedback statements.

TEST INPUTS:

1. "The product quality is excellent, and the delivery was very fast."

2. "I am extremely disappointed with this product.
It stopped working after two days."

3. "The package was delivered yesterday afternoon."

4. "Amazing customer support! They solved my problem immediately."

5. "The price is reasonable, but the product quality is terrible."

RULES:

1. Use only Positive, Negative, or Neutral.
2. Follow the classification patterns in the examples.
3. Do not explain your answers.
4. Return all five results in numbered format.
```

**Raw output**

```text
1. Positive
2. Negative
3. Neutral
4. Positive
5. Negative
```

### 2.5 Results

| Evaluation | Zero-shot | Few-shot |
|---|---:|---:|
| Total test cases | 5 | 5 |
| Correct predictions | 5 | 5 |
| Accuracy | **100%** | **100%** |

Accuracy = (correct / total) × 100 = (5 / 5) × 100 = 100%

### 2.6 Analysis

- **Clear instructions are powerful.** A zero-shot prompt with explicit category definitions classified all five inputs correctly, including the mixed-sentiment case.
- **Few-shot matched it exactly.** The five worked examples reproduced the same labels in the same numbered format, confirming that the examples and the instructions agree.
- **What examples add.** Few-shot demonstrates the expected response pattern directly, which makes the output format predictable and is the technique to reach for when a task needs a specific label style or domain convention.

---

## 3. Experiment 2: Chain-of-Thought Prompting

### 3.1 Objective

Compare direct prompting with step-by-step prompting on multi-step word problems, evaluating answer accuracy, calculation clarity, and reasoning transparency.

### 3.2 Setup

| Parameter | Configuration |
|---|---|
| Task | Mathematical word problems |
| Test problems | 5, each needing 2–4 dependent calculation steps |
| Techniques | Direct, Step-by-step |
| Metric | Answer accuracy and explanation quality |

**Ground-truth answers (hand-verified)**

| # | Problem | Working | Answer |
|---|---|---|---|
| 1 | Notebook shop | Cost 20×30 = 600; revenue 15×45 + 5×25 = 800 | Profit ₹200 |
| 2 | Shirt purchase | 3×450 = 1350; −10% = 1215; +80 | ₹1,295 |
| 3 | Water tank | 240 − 84 = 156; +48 | 204 litres |
| 4 | Train journey | 120/60 = 2 h; 60/40 = 1.5 h | 3.5 hours |
| 5 | Pen shop | 96 − 36 = 60; 60 − 15 | 45 pens |

### 3.3 Direct prompt

```text
You are a mathematical problem-solving assistant.

Solve the following five mathematical word problems.

Provide the final answer for each question.
Do not provide detailed step-by-step explanations.

PROBLEMS:

1. A shopkeeper buys 20 notebooks for ₹30 each.
He sells 15 notebooks for ₹45 each and the remaining
notebooks for ₹25 each. Calculate his total profit or loss.

2. Sarah purchases 3 shirts at ₹450 each.
She receives a 10% discount on the total shirt price
and pays an additional delivery charge of ₹80.
Calculate the final amount she pays.

3. A water tank contains 240 litres of water.
35% of the water is used. Then, another 48 litres
of water is added to the tank. Calculate the final
quantity of water in the tank.

4. A train travels 180 kilometres. It covers the
first 120 kilometres at 60 km/h and the remaining
distance at 40 km/h. Calculate the total travel time.

5. A shop has 96 pens. In the morning, it sells
3/8 of the total pens. In the afternoon, it sells
1/4 of the remaining pens. Calculate how many pens are left.

Return the answers in a numbered list from 1 to 5.
```

**Raw output**

```text
1. Profit of ₹200

2. ₹1,295

3. 204 litres

4. 3.5 hours (or 3 hours 30 minutes)

5. 45 pens
```

### 3.4 Step-by-step prompt

```text
You are an expert mathematical problem-solving assistant.

Solve the following five mathematical word problems carefully.

For each problem:

1. Identify the given information.
2. Break the problem into smaller calculation steps.
3. Show the relevant mathematical calculations.
4. Explain the calculation briefly.
5. Provide the final answer with the correct unit.

Make sure your calculations are accurate.

PROBLEMS:

[same five problems as the direct prompt]

Present the solution for each problem separately.
Make the final answer clearly identifiable.
```

**Model output (calculations and final answers, from the saved AI Studio screenshots)**

*Problem 1: Notebook profit*

```text
Total CP = 20 × 30 = ₹600

Remaining = 20 - 15 = 5 notebooks

SP of first 15 notebooks = 15 × 45 = ₹675

SP of remaining 5 notebooks = 5 × 25 = ₹125

Total SP = 675 + 125 = ₹800

Profit = Total SP - Total CP
       = 800 - 600 = ₹200

Final Answer:
Profit of ₹200
```

*Problem 2: Shopping bill*

```text
Base Price = 3 × 450 = ₹1,350

Discount = 10% × 1,350 = ₹135

Price after Discount = 1,350 - 135 = ₹1,215

Final Amount = 1,215 + 80 = ₹1,295

Final Answer:
₹1,295
```

*Problem 3: Water tank*

```text
Water Used = 35% × 240 = 84 litres

Remaining Water = 240 - 84 = 156 litres

Final Quantity = 156 + 48 = 204 litres

Final Answer:
204 litres
```

*Problem 4: Train journey*

```text
Remaining Distance = 180 - 120 = 60 km

Time for First Segment = 120 / 60 = 2 hours

Time for Second Segment = 60 / 40 = 1.5 hours

Total Travel Time = 2 + 1.5 = 3.5 hours

Final Answer:
3.5 hours (or 3 hours 30 minutes)
```

*Problem 5: Remaining pens*

```text
Morning Sales = (3/8) × 96 = 36 pens

Remaining = 96 - 36 = 60 pens

Afternoon Sales = (1/4) × 60 = 15 pens

Pens Left = 60 - 15 = 45 pens

Final Answer:
45 pens
```

### 3.5 Results

| Criteria | Direct | Step-by-step |
|---|---|---|
| Total problems | 5 | 5 |
| Correct answers | 5 | 5 |
| Accuracy | **100%** | **100%** |
| Intermediate calculations | Not shown | Shown for every problem |
| Explanation | None | Brief, per step |
| Output format | Final answers only | Full worked solutions |

### 3.6 Analysis

- **Both modes reached every correct answer**, so the model handles 2–4 step arithmetic reliably in either style.
- **Step-by-step turns answers into auditable solutions.** Each intermediate value (e.g. Problem 5: 36 → 60 → 15 → 45) can be checked line by line against the problem statement.
- **Best use:** direct prompting for fast, compact answers; step-by-step when the work must be reviewed, taught, or trusted, and as the natural starting point for harder reasoning tasks.

---

## 4. Experiment 3: Structured JSON Output

### 4.1 Objective

Get the model to return valid JSON matching a defined schema when extracting transaction details from free text, and compare two approaches:

- **A. Prompt-based JSON:** the schema is described in the prompt.
- **B. Schema-enforced JSON:** the schema is configured in AI Studio's *Structured Output* setting.

### 4.2 Schema

Saved as [`schema.json`](Experiment%203/Structured%20Output%20using%20schema/schema.json). Missing information is represented as `null`.

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name":     { "type": ["string", "null"] },
      "date":     { "type": ["string", "null"] },
      "amount":   { "type": ["number", "null"] },
      "currency": { "type": ["string", "null"] }
    },
    "required": ["name", "date", "amount", "currency"],
    "additionalProperties": false
  }
}
```

### 4.3 Test inputs and expected output

| # | Input | What it exercises |
|---|---|---|
| 1 | John purchased a laptop on 15 March 2026 for Rs. 55,000. | `Rs.` prefix, thousands comma, day-month-year date |
| 2 | On April 2, 2026, Priya paid $249.99 for a pair of headphones. | Month-day-year date, decimal amount, `$` |
| 3 | Invoice for Maria Lopez: €1,200.50 paid on 7 November 2026 for a hotel booking. | `€`, comma plus decimal, full name |
| 4 | A transaction of ₹3,499 was recorded on 21 October 2026, but the customer's name was not captured. | Missing name, `₹` |
| 5 | Lina ordered a desk on 5 May 2026. The invoice total is not available. | Missing amount and currency |

| # | name | date | amount | currency |
|---|---|---|---|---|
| 1 | John | 2026-03-15 | 55000 | INR |
| 2 | Priya | 2026-04-02 | 249.99 | USD |
| 3 | Maria Lopez | 2026-11-07 | 1200.5 | EUR |
| 4 | null | 2026-10-21 | 3499 | INR |
| 5 | Lina | 2026-05-05 | null | null |

### 4.4 Approach A: Prompt-based JSON

**Prompt**

```text
You are a professional customer transaction information extraction assistant.

Your task is to extract customer transaction details from the given text and return them as a JSON array.

Each JSON object must contain exactly these four fields:

{
"name": "string or null",
"date": "YYYY-MM-DD or null",
"amount": "number or null",
"currency": "string or null"
}

EXTRACTION RULES:

1. Extract the customer's name exactly as provided.
2. Convert transaction dates into YYYY-MM-DD format.
3. Extract the transaction amount as a numeric value without commas or currency symbols.
4. Convert currency into standard currency codes:
   - Indian Rupees = INR
   - US Dollars = USD
   - Euros = EUR
5. If a field is missing, return null.
6. Do not invent or assume missing information.
7. Do not add additional fields.
8. Return valid JSON only.
9. Do not include Markdown code blocks or explanations.
10. Return exactly five JSON objects in the same order as the inputs.

TEST INPUTS:

1. John purchased a laptop on 15 March 2026 for Rs. 55,000.
2. On April 2, 2026, Priya paid $249.99 for a pair of headphones.
3. Invoice for Maria Lopez: €1,200.50 paid on 7 November 2026 for a hotel booking.
4. A transaction of ₹3,499 was recorded on 21 October 2026, but the customer's name was not captured.
5. Lina ordered a desk on 5 May 2026. The invoice total is not available.

Return only the JSON array containing all five extracted records.
```

**Raw output**

```json
[
{
"name": "John",
"date": "2026-03-15",
"amount": 55000,
"currency": "INR"
},
{
"name": "Priya",
"date": "2026-04-02",
"amount": 249.99,
"currency": "USD"
},
{
"name": "Maria Lopez",
"date": "2026-11-07",
"amount": 1200.5,
"currency": "EUR"
},
{
"name": null,
"date": "2026-10-21",
"amount": 3499,
"currency": "INR"
},
{
"name": "Lina",
"date": "2026-05-05",
"amount": null,
"currency": null
}
]
```

Response time: 9.6 s.

### 4.5 Approach B: Schema-enforced structured output

The schema from section 4.2 was entered in AI Studio's Structured Output settings, so the prompt refers to it instead of restating the format.

**Prompt**

```text
You are a professional customer transaction information extraction assistant.

Extract the transaction information from the five inputs below.

Follow the JSON Schema configured in the Structured Output settings.

Rules:

1. Extract only information supported by the input.
2. Convert dates to YYYY-MM-DD.
3. Convert currency symbols into standard currency codes.
4. Amounts must be numeric values.
5. Use null for missing information.
6. Do not invent missing values.
7. Preserve the order of the five input records.

INPUTS:

1. John purchased a laptop on 15 March 2026 for Rs. 55,000.
2. On April 2, 2026, Priya paid $249.99 for a pair of headphones.
3. Invoice for Maria Lopez: €1,200.50 paid on 7 November 2026 for a hotel booking.
4. A transaction of ₹3,499 was recorded on 21 October 2026, but the customer's name was not captured.
5. Lina ordered a desk on 5 May 2026. The invoice total is not available.

Return the five extracted records according to the configured JSON Schema.
```

**Raw output** (saved in full as [`Structured output.json`](Experiment%203/Structured%20Output%20using%20schema/Structured%20output.json))

```json
[{"name":"John","date":"2026-03-15","amount":55000,"currency":"INR"},{"name":"Priya","date":"2026-04-02","amount":249.99,"currency":"USD"},{"name":"Maria Lopez","date":"2026-11-07","amount":1200.5,"currency":"EUR"},{"name":null,"date":"2026-10-21","amount":3499,"currency":"INR"},{"name":"Lina","date":"2026-05-05","amount":null,"currency":null}]
```

All five records validate against `schema.json` (checked with Python's `jsonschema`).

### 4.6 Success rate

| Approach | Valid JSON | Schema-conformant records | Correct values | Success rate |
|---|:---:|:---:|:---:|:---:|
| A. Prompt-based | Yes | 5 / 5 | 5 / 5 | **100%** |
| B. Schema-enforced | Yes | 5 / 5 | 5 / 5 | **100%** |

### 4.7 Techniques that delivered reliability

| Technique | Used in | Result |
|---|---|---|
| Explicit field template in the prompt | A | Exact field names and types |
| Format rules (`YYYY-MM-DD`, numeric-only amounts) | A, B | Both date styles normalised; `1,200.50` became `1200.5` |
| Currency-code mapping | A, B | `Rs.`, `₹` → INR, `$` → USD, `€` → EUR |
| "Use null, do not invent" | A, B | Missing name and missing amount/currency returned as `null` |
| "Return JSON only, no Markdown" | A | Clean machine-readable output with no fences or commentary |
| Nullable types (`["string","null"]`) | B | Makes `null` a legal value for absent data |
| `required` + `additionalProperties: false` | B | Fixed shape: all four fields, nothing extra |

### 4.8 Analysis

- **Both approaches extracted every record correctly**, including the two null-handling cases and all four currency/date formats.
- **Schema enforcement shortens the prompt.** Field names, types, nullability, and "no extra fields" move from prose into the schema, leaving the prompt to carry only extraction rules.
- **Best practice that emerged:** enforce structure with the schema, and state edge-case rules (null handling, date format, currency codes) in the prompt. Combining the two covers both the shape and the meaning of the output.

---

## 5. Overall Results

| Experiment | Condition | Correct | Accuracy | Distinguishing benefit |
|---|---|:---:|:---:|---|
| 1 | Zero-shot | 5 / 5 | 100% | No examples needed with clear rules |
| 1 | Few-shot (5 examples) | 5 / 5 | 100% | Demonstrated output pattern |
| 2 | Direct | 5 / 5 | 100% | Compact final answers |
| 2 | Step-by-step | 5 / 5 | 100% | Full, verifiable working |
| 3 | Prompt-based JSON | 5 / 5 | 100% | Works with any model/interface |
| 3 | Schema-enforced JSON | 5 / 5 | 100% | Structure guaranteed, shorter prompt |

---

## 6. Key Takeaways

1. **Well-specified instructions go a long way.** Clear category definitions and output rules let a zero-shot prompt perform at full accuracy.
2. **Examples define the output contract.** Few-shot prompting shows the model the exact response pattern expected, which is valuable for consistent formatting.
3. **Step-by-step prompting makes reasoning transparent.** Every intermediate value is visible and checkable, turning a bare answer into a verifiable solution.
4. **Schema-enforced output is the most robust route to valid JSON.** The schema fixes the structure; prompt rules handle meaning such as nulls, date formats, and currency codes.
5. **Explicit null rules prevent invented data.** Telling the model to use `null` for missing information produced correct handling of absent names and amounts.

---

## 7. Repository Structure

```
.
├── README.md                          ← this report
├── Experiment 1/
│   └── Zero shot vs Few shot/
│       ├── readme.txt
│       ├── Zero shot/                 (AI Studio screenshots)
│       └── Few shot/                  (AI Studio screenshots)
├── Experiment 2/
│   └── Chain of Thought/
│       ├── readme.txt
│       ├── Direct prompting/          (AI Studio screenshots)
│       └── Step-by-Step prompting/    (AI Studio screenshots)
└── Experiment 3/
    ├── Prompt-Based JSON/             (AI Studio screenshots)
    └── Structured Output using schema/
        ├── Structured output.json     (extracted records)
        ├── schema.json                (JSON Schema)
        └── (AI Studio screenshots)
```

**Reproducing the experiments:** open Google AI Studio, select Gemini 3.8 Flash, paste any prompt from this report, and compare the output with the raw outputs shown above. For Experiment 3B, paste `schema.json` into the Structured Output settings first.
