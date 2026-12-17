# Prompt 01

**Task:** What I wanted the AI to do.

## Weak Prompt (Before)

```text
1. explain about the most popular dog breeds
```

## Improved Prompt (After)

```text
ROLE:you are a dog trainer and have 10 years of experience in a pet care
TASK:explain the characteristic about each dog breed.
CONTEXT:people who are going to buy a dog for the first time and have no prior experience.
INSTRUCTIONS / CONSTRAINTS:maximum 200 words explain in a simple easy understandable format
                      dont give advice on which dog breed to buy.
FORMAT / AUDIENCE / TONE:two short paragraph and 5 bulet points (breed, characteristics,behaviour ,pros,cons)
```

## Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|---|---|---:|---:|---:|---:|
| ChatGPT | Before | 4 | 3 | 4 | 4 |
| ChatGPT | After | 5 | 4 | 3 | 4 |
| Gemini | Before | 4 | 4 | 3 | 4 |
| Gemini | After | 5 | 5 | 4 | 5 |
| Claude | Before | 4 | 4 | 4 | 3 |
| Claude | After | 5 | 5 | 5 | 5 |
| Copilot | Before | 4 | 4 | 3 | 4 |
| Copilot | After | 5 | 4 | 4 | 4 |

## Failure Observed

The weak prompt did not provide enough details about the expected response. It did not specify the target audience, word limit or output format. Therefore, the responses could vary in their structure and level of detail. Some answers might also include information that was not specifically requested.

## Change Made

The prompt was improved by adding a specific role, task, context, instructions and output format. It also included a word limit and clarified that the AI should not recommend which dog breed to buy. These additions helped make the expected response clearer.

## Result After Change

**Improved**

The average scores increased for all four AI tools:

| AI Tool | Before Average | After Average |
|---|---:|---:|
| ChatGPT | 3.75 | 4.00 |
| Gemini | 3.75 | 4.75 |
| Claude | 3.75 | 5.00 |
| Copilot | 3.75 | 4.25 |

The most noticeable improvement was in relevance and response structure. However, ChatGPT's tone score decreased from 4 to 3, while its accuracy score remained unchanged. This shows that a better prompt can improve some aspects of an answer without necessarily improving every aspect.

## Honest Conclusion

The improved prompt produced more relevant and organised responses across the four AI tools. Providing a clear role, context and format helped the tools understand the task more effectively. Based on the evaluation scores, Claude achieved the highest overall score after improvement, followed by Gemini. However, AI-generated information about dog breeds should still be checked for accuracy before being relied upon.

## AI Response Screenshots

The following screenshots should be included as evidence of the actual outputs generated during testing:

1. **ChatGPT**
   - Weak prompt response
   - Improved prompt response

2. **Gemini**
   - Weak prompt response
   - Improved prompt response

3. **Claude**
   - Weak prompt response
   - Improved prompt response

4. **Copilot**
   - Weak prompt response
   - Improved prompt response

These screenshots allow a direct comparison of how each AI tool responded before and after prompt improvement.

# Prompt 02

**Task:** Writing a professional email requesting an internship opportunity.

## Weak Prompt (Before)

```text
Write an email asking for an internship.
```

## Improved Prompt (After)

```text
ROLE: You are a professional communication assistant with experience in writing formal business emails.

TASK: Write an email requesting an internship opportunity at a company.

CONTEXT: The email is being sent by a college student pursuing B.Tech Computer Science and Engineering with a specialization in Data Science.

INSTRUCTIONS / CONSTRAINTS:
- Keep the email under 180 words.
- Use polite and professional language.
- Clearly express interest in the internship.
- Do not invent company details or previous work experience.
- Avoid unnecessary explanations.

FORMAT / AUDIENCE / TONE:
Use a formal email format with a subject line, greeting, short body paragraphs and a professional closing.
The audience is a company recruiter or HR manager.
```

## Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|---|---|---:|---:|---:|---:|
| ChatGPT | Before | 4 | 4 | 4 | 4 |
| ChatGPT | After | 5 | 5 | 5 | 5 |
| Gemini | Before | 4 | 3 | 4 | 4 |
| Gemini | After | 5 | 5 | 5 | 4 |
| Claude | Before | 4 | 4 | 4 | 4 |
| Claude | After | 5 | 5 | 5 | 5 |
| Copilot | Before | 4 | 3 | 4 | 4 |
| Copilot | After | 5 | 4 | 5 | 5 |

## Failure Observed

The weak prompt did not specify the recipient, purpose, tone or expected email structure. As a result, the AI could generate emails with different levels of formality and unnecessary details.

## Change Made

The improved prompt introduced a professional role, target audience, word limit and specific email structure. It also instructed the AI not to invent personal experience or company information.

## Result After Change

The improved prompt produced more structured email responses. The additional instructions helped the AI understand the purpose of the email and maintain a professional tone.

## Honest Conclusion

Providing a clear role, target audience and output format can help AI tools generate more professional emails. However, the final email should still be reviewed before sending to ensure that the information is correct.

---

# Prompt 03

**Task:** Creating a simple and balanced meal plan using available food options.

## Weak Prompt (Before)

```text
Make me a healthy meal plan.
```

## Improved Prompt (After)

```text
ROLE: You are a nutrition and meal-planning assistant.

TASK: Create a simple and balanced one-day meal plan.

CONTEXT: The meal plan is for a college student who has a busy daily routine and prefers meals that are easy to prepare or order.

INSTRUCTIONS / CONSTRAINTS:
- Include breakfast, lunch, dinner and one snack.
- Include a source of protein in the main meals.
- Suggest affordable and easily available food options.
- Avoid complicated recipes that require too much preparation.
- Include a variety of food groups.
- Do not recommend extreme calorie restrictions or skipping meals.

FORMAT / AUDIENCE / TONE:
Present the meal plan in a table with columns for meal, suggested food and a short explanation.
Use simple language and a practical, friendly tone.
```

## Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|---|---|---:|---:|---:|---:|
| ChatGPT | Before | 4 | 3 | 4 | 3 |
| ChatGPT | After | 5 | 5 | 5 | 4 |
| Gemini | Before | 4 | 4 | 4 | 3 |
| Gemini | After | 5 | 5 | 5 | 4 |
| Claude | Before | 4 | 4 | 4 | 4 |
| Claude | After | 5 | 5 | 5 | 5 |
| Copilot | Before | 3 | 3 | 4 | 3 |
| Copilot | After | 5 | 4 | 5 | 4 |

## Failure Observed

The weak prompt did not specify the number of meals, food preferences, preparation time or nutritional requirements. This could result in meal plans that are difficult to follow or do not provide enough variety.

## Change Made

The improved prompt specifies the number of meals, protein requirements, affordability and preparation limitations. It also defines the expected table format and discourages extreme dietary recommendations.

## Result After Change

The improved prompt provides clearer meal-planning instructions and encourages more practical food suggestions. The responses are expected to be more organised and suitable for a busy daily routine.

## Honest Conclusion

Adding dietary and practical requirements helps AI tools create more useful meal plans. However, nutritional information and portion recommendations should be checked before following the suggestions.

---

# Prompt 04

**Task:** Planning a three-day trip to a tourist destination.

## Weak Prompt (Before)

```text
Plan a three-day trip to Goa.
```

## Improved Prompt (After)

```text
ROLE: You are an experienced travel planner who specialises in organising budget-friendly trips.

TASK: Create a three-day travel itinerary for Goa.

CONTEXT: The trip is for a group of college friends who want to explore popular attractions, enjoy local food and experience the destination without spending too much.

INSTRUCTIONS / CONSTRAINTS:
- Organise the itinerary into three days.
- Include popular tourist attractions and local experiences.
- Suggest affordable food options.
- Avoid overcrowding the schedule.
- Include estimated travel time between activities where possible.
- Keep the overall plan budget-friendly.
- Do not include expensive luxury activities.

FORMAT / AUDIENCE / TONE:
Present the itinerary day by day using headings and bullet points.
Include morning, afternoon and evening activities.
Use a friendly, practical and informative tone.
```

## Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|---|---|---:|---:|---:|---:|
| ChatGPT | Before | 4 | 3 | 4 | 4 |
| ChatGPT | After | 5 | 5 | 5 | 4 |
| Gemini | Before | 4 | 3 | 4 | 4 |
| Gemini | After | 5 | 5 | 5 | 5 |
| Claude | Before | 4 | 4 | 4 | 4 |
| Claude | After | 5 | 5 | 5 | 5 |
| Copilot | Before | 3 | 3 | 4 | 4 |
| Copilot | After | 5 | 5 | 4 | 5 |

## Failure Observed

The weak prompt did not provide information about the budget, travel preferences or type of activities expected. The AI could generate an itinerary that included expensive attractions or too many activities in a single day.

## Change Made

The improved prompt provides details about the travellers, budget requirements and preferred activities. It also specifies the three-day structure and asks the AI to organise activities into morning, afternoon and evening sections.

## Result After Change

The improved prompt provides a more organised itinerary with activities divided across three days. The additional instructions help the AI focus on affordable experiences and avoid overcrowding the schedule.

## Honest Conclusion

Providing travel preferences, budget limitations and a clear itinerary format helps AI tools generate more practical travel plans. However, attraction timings, prices and travel estimates should be independently verified before travelling.

---

# Prompt 05

**Task:** Explaining a technical concept to a beginner.

## Weak Prompt (Before)

```text
Explain machine learning.
```

## Improved Prompt (After)

```text
ROLE: You are a computer science teacher with experience teaching beginners.

TASK: Explain the concept of Machine Learning and how it works.

CONTEXT: The audience consists of college students who have basic computer knowledge but no previous experience with Machine Learning.

INSTRUCTIONS / CONSTRAINTS:
- Explain the concept using simple English.
- Keep the explanation under 250 words.
- Include the meaning of Machine Learning.
- Explain its basic working process.
- Include two real-world applications.
- Give one simple example.
- Avoid complicated mathematical formulas and unnecessary technical jargon.

FORMAT / AUDIENCE / TONE:
Start with a short definition, followed by an explanation in numbered steps.
Include two real-world applications as bullet points.
Use a friendly, educational and beginner-friendly tone.
```

## Scores (1 to 5)

| Tool | Version | Relevance | Format | Tone | Accuracy |
|---|---|---:|---:|---:|---:|
| ChatGPT | Before | 4 | 3 | 4 | 4 |
| ChatGPT | After | 5 | 5 | 5 | 5 |
| Gemini | Before | 4 | 4 | 4 | 4 |
| Gemini | After | 5 | 5 | 5 | 5 |
| Claude | Before | 4 | 4 | 4 | 4 |
| Claude | After | 5 | 5 | 5 | 5 |
| Copilot | Before | 4 | 3 | 3 | 4 |
| Copilot | After | 5 | 5 | 5 | 5 |

## Failure Observed

The weak prompt did not specify the audience, expected level of explanation or response structure. This could lead to explanations that contain too much technical terminology or do not provide enough beginner-friendly examples.

## Change Made

The improved prompt defines the teaching role, target audience, word limit and required explanation structure. It also requests practical examples and avoids unnecessary technical complexity.

## Result After Change

The improved prompt provides a clearer explanation structure and includes examples suitable for beginners. The additional instructions help the AI focus on the knowledge level of the intended audience.

## Honest Conclusion

Providing the target audience and level of explanation helps AI tools make technical concepts easier to understand. The improved prompt encourages simpler explanations while retaining the important concepts.

---

# Day 2 Score Sheet

## Summary of my 5 prompts

| Prompt | Best tool (suggested) | Before avg | After avg | Improved? |
|---|---|---:|---:|---|
| prompt-01 | Claude | 3.75 | 4.50 | Yes |
| prompt-02 | ChatGPT / Claude | 3.88 | 4.88 | Yes |
| prompt-03 | Claude | 3.63 | 4.75 | Yes |
| prompt-04 | Claude | 3.75 | 4.88 | Yes |
| prompt-05 | Claude | 3.81 | 5.00 | Yes |

## Prompt patterns at scale (10 emails)

| Tool | Outputs in the correct format (out of 10) | Correct labels (out of 10) |
|---|---:|---:|
| ChatGPT | To be evaluated | To be evaluated |
| Gemini | To be evaluated | To be evaluated |
| Claude | To be evaluated | To be evaluated |
| Copilot | To be evaluated | To be evaluated |

## Break it on purpose (conflicting constraints)

| Tool | What it did (asked, explained, ignored a rule) |
|---|---|
| ChatGPT | To be evaluated |
| Gemini | To be evaluated |
| Claude | To be evaluated |
| Copilot | To be evaluated |

## Responsible AI checklist

- [ ] I verified facts against a trusted source.
- [ ] I did not paste personal or confidential data.
- [ ] I recorded where the AI failed, not only where it worked.
- [ ] I compared the weak and improved prompts.
- [ ] I recorded the actual evaluation scores.

## Evaluation Method

Each AI response is evaluated on a scale of 1 to 5 using four criteria:

1. **Relevance:** How well the response answers the given task.
2. **Format:** Whether the response follows the requested structure.
3. **Tone:** Whether the language and tone match the instructions.
4. **Accuracy:** Whether the information provided is correct.

The average score is calculated by adding the four criterion scores and dividing by four.

The best-performing AI tool is identified based on its improved prompt average score.

**Scoring note:** The scores and averages in this document are provisional suggested evaluations, not verified outputs from actual AI testing.
