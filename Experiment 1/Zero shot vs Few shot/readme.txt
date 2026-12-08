# Experiment 1: Zero-shot vs Few-shot Prompting

## 1. Objective

To compare zero-shot and few-shot prompting techniques using a sentiment classification task and evaluate how providing examples affects the accuracy and consistency of Large Language Model (LLM) responses.

## 2. Experimental Setup

| Parameter | Configuration |
|---|---|
| Model | Gemini 3.8 Flash |
| Platform | Google AI Studio |
| Task | Sentiment Classification |
| Categories | Positive, Negative, Neutral |
| Test Inputs | 5 |
| Few-shot Examples | 5 |
| Evaluation Metric | Classification Accuracy |

## 3. Zero-shot Prompting

### Description

Zero-shot prompting is a technique where an LLM is asked to perform a task without receiving any examples. The model relies on the instructions provided in the prompt and its existing knowledge.

### Prompt Used

```text
You are a professional sentiment analysis assistant.

Your task is to classify customer feedback into exactly one of these three categories:

- Positive
- Negative
- Neutral

Rules:

1. Positive: The feedback expresses satisfaction,
   happiness, or appreciation.

2. Negative: The feedback expresses dissatisfaction,
   complaints, or disappointment.

3. Neutral: The feedback is factual or does not
   express a clear positive or negative opinion.

4. Return only the category name.

5. Do not provide explanations.

Classify the following customer feedback:

"The product quality is excellent, and the delivery
was very fast."
```

A second prompt was used to evaluate five customer feedback statements using the same classification rules.

### Actual Model Output

Single-input test:

```text
Positive
```

Five-input test:

```text
1. Positive
2. Negative
3. Neutral
4. Positive
5. Negative
```

### Analysis

The model successfully classified all five customer feedback statements without requiring any examples. The instructions were sufficient for identifying positive, negative, and neutral sentiments. This demonstrates that zero-shot prompting can perform effectively for straightforward classification tasks.

## 4. Few-shot Prompting

### Description

Few-shot prompting is a technique where a model receives a small number of examples within the prompt before performing the actual task. These examples help the model understand the expected classification patterns and output format.

### Prompt Used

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

### Actual Model Output

```text
1. Positive
2. Negative
3. Neutral
4. Positive
5. Negative
```

### Analysis

The model successfully classified all five statements using the examples provided in the prompt. It followed the expected output format and produced the same classifications as the zero-shot experiment. Although few-shot prompting did not increase the accuracy in this particular test, it demonstrated how examples can guide the model's expected response pattern.

## 5. Results Comparison

| Evaluation | Zero-shot | Few-shot |
|---|---:|---:|
| Total test cases | 5 | 5 |
| Correct predictions | 5 | 5 |
| Incorrect predictions | 0 | 0 |
| Accuracy | 100% | 100% |

### Accuracy Calculation

Accuracy = (Correct Predictions / Total Predictions) × 100

Zero-shot:

(5 / 5) × 100 = 100%

Few-shot:

(5 / 5) × 100 = 100%

## 6. Key Observations

1. Both prompting techniques successfully classified all five customer feedback statements.
2. Zero-shot prompting performed effectively without requiring additional examples.
3. Few-shot prompting provided classification examples that demonstrated the expected output pattern.
4. Both techniques generated identical classification results.
5. No accuracy improvement was observed with few-shot prompting for this particular dataset.

## 7. Conclusion

The experiment demonstrated that both zero-shot and few-shot prompting can effectively perform sentiment classification using Gemini. Zero-shot prompting achieved 100% accuracy without examples, while few-shot prompting also achieved 100% accuracy after providing five examples.

The results indicate that few-shot prompting does not always improve classification accuracy, particularly when the task is simple and the instructions are already clear. However, examples can still be useful for guiding the model's response format and expected behaviour.

## 8. Experimental Evidence

Screenshots of the actual Google AI Studio experiments are included in the repository:

- `Task 2/Zero shot/` – Zero-shot prompts and responses.
- `Task 2/Few shot/` – Few-shot examples, test inputs, and responses.