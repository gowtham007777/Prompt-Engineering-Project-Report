# Experiment 2: Chain-of-Thought Prompting

## 1. Objective

To compare direct prompting and step-by-step prompting using multi-step mathematical word problems and evaluate their effects on answer accuracy, calculation clarity, and reasoning presentation.

## 2. Experimental Setup

| Parameter | Configuration |
|---|---|
| Model | Gemini 3.8 Flash |
| Platform | Google AI Studio |
| Task | Mathematical Reasoning |
| Test Problems | 5 |
| Prompting Techniques | Direct and Step-by-Step |
| Evaluation Metric | Answer Accuracy and Explanation Quality |

## 3. Direct Prompting

### Description

Direct prompting is a technique where the model receives a question and is asked to provide the final answer without detailed intermediate explanations.

### Actual Prompt Used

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

### Actual Model Output

```text
1. Profit of ₹200

2. ₹1,295

3. 204 litres

4. 3.5 hours (or 3 hours 30 minutes)

5. 45 pens
```

### Analysis

The model successfully solved all five mathematical problems and provided the correct final answers without detailed calculations. Direct prompting achieved 100% accuracy in this experiment. However, it did not provide intermediate calculations, making it harder to understand how the answers were obtained.

## 4. Step-by-Step Prompting

### Description

Step-by-step prompting is a technique where the model is explicitly instructed to divide a complex problem into smaller calculation steps and provide a clear explanation before presenting the final answer.

### Actual Prompt Used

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

Present the solution for each problem separately.
Make the final answer clearly identifiable.
```

### Actual Model Output

The following is a transcription of the calculations and final answers visible in the saved Gemini screenshots.

**Problem 1: Notebook Profit or Loss**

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

**Problem 2: Shopping Bill**

```text
Base Price = 3 × 450 = ₹1,350

Discount = 10% × 1,350 = ₹135

Price after Discount = 1,350 - 135 = ₹1,215

Final Amount = 1,215 + 80 = ₹1,295

Final Answer:
₹1,295
```

**Problem 3: Water Tank**

```text
Water Used = 35% × 240 = 84 litres

Remaining Water = 240 - 84 = 156 litres

Final Quantity = 156 + 48 = 204 litres

Final Answer:
204 litres
```

**Problem 4: Train Journey**

```text
Remaining Distance = 180 - 120 = 60 km

Time for First Segment = 120 / 60 = 2 hours

Time for Second Segment = 60 / 40 = 1.5 hours

Total Travel Time = 2 + 1.5 = 3.5 hours

Final Answer:
3.5 hours (or 3 hours 30 minutes)
```

**Problem 5: Remaining Pens**

```text
Morning Sales = (3/8) × 96 = 36 pens

Remaining = 96 - 36 = 60 pens

Afternoon Sales = (1/4) × 60 = 15 pens

Pens Left = 60 - 15 = 45 pens

Final Answer:
45 pens
```

### Analysis

The model provided detailed mathematical calculations, identified the given information, and explained the steps required to solve each problem. All five final answers were correct. Although the accuracy remained the same as direct prompting, step-by-step prompting improved the clarity and transparency of the presented solutions.

## 5. Results Comparison

| Evaluation Criteria | Direct Prompting | Step-by-Step Prompting |
|---|---|---|
| Total Problems | 5 | 5 |
| Correct Answers | 5 | 5 |
| Incorrect Answers | 0 | 0 |
| Accuracy | 100% | 100% |
| Intermediate Calculations | Not provided | Provided |
| Explanation | Not provided | Provided |
| Output Clarity | Final answers only | Detailed solutions |

### Accuracy Calculation

Accuracy = (Correct Answers / Total Questions) × 100

Direct Prompting:

(5 / 5) × 100 = 100%

Step-by-Step Prompting:

(5 / 5) × 100 = 100%

## 6. Key Observations

1. Both prompting techniques successfully solved all five mathematical problems.
2. Direct prompting generated correct final answers without detailed explanations.
3. Step-by-step prompting generated intermediate calculations and brief explanations.
4. No improvement in final-answer accuracy was observed.
5. Step-by-step prompting provided better visibility into the calculations and made the answers easier to verify.

## 7. Conclusion

The experiment demonstrated that both direct prompting and step-by-step prompting can effectively solve multi-step mathematical problems using Gemini.

Both techniques achieved 100% accuracy across the five test problems. However, step-by-step prompting provided more detailed calculations and explanations, making the problem-solving process easier to understand and verify.

The results indicate that requesting step-by-step explanations can improve the presentation and interpretability of mathematical solutions, even when it does not increase final-answer accuracy.

## 8. Experimental Evidence

Screenshots of the actual Google AI Studio experiments are included in the repository:

- `Experiment 2/Chain of Thought/Direct prompting/` – Direct prompt and actual model response.
- `Experiment 2/Chain of Thought/Step-by-Step prompting/` – Step-by-step prompt and calculation outputs.
