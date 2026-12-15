# Movie Recommendation Assistant – Test Log

## Testing Environment
- Application: Movie Recommendation Assistant
- Framework: Streamlit
- AI Provider: Groq API
- Model: openai/gpt-oss-20b
- Dataset: movies.csv (150 movies)

## Test Results

| Test No. | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| 1 | Romantic and emotional mood | Recommend suitable romantic movies | Generated recommendations successfully | PASS |
| 2 | Thriller and suspense mood | Recommend suitable thriller movies | Generated suitable recommendations | PASS |
| 3 | Hindi language selection | Recommend only Hindi movies | Language filtering worked correctly | PASS |
| 4 | Exclude watched movie | Excluded Jurassic Park | Watched movie was not recommended | PASS |
| 5 | Unusual mood input | Interpret nostalgic mood | Generated recommendations successfully | PASS |
| 6 | Favourite movies outside catalogue | Still recommend from available CSV movies | Generated recommendations successfully | PASS |

## Prompt Improvement

The recommendation prompt was improved to:
- Restrict recommendations to movies in the candidate list.
- Prevent already-watched movies from being recommended.
- Provide reasons for each recommendation.
- Explain connections to the user's favourite movies.
- Avoid spoilers beyond the supplied plot summaries.

## Responsible AI Checks

- Recommendations are restricted to the uploaded movie catalogue.
- Movie information is taken from the CSV dataset.
- The application does not intentionally introduce outside movie titles.
- Recommendations are checked against the candidate list.
- The application avoids revealing spoilers beyond the supplied plot summaries.

## Conclusion

The application successfully completed all six tests performed. Mood-based recommendations, language filtering, watched-movie exclusion and handling of unusual inputs worked as expected.

## 1. Test Summary

A total of six test cases were performed to evaluate the Movie Recommendation Assistant.

| Metric | Result |
|---|---:|
| Total Test Cases | 6 |
| Successful Test Cases | 6 |
| Failed Test Cases | 0 |
| Success Rate | 100% |

All six test scenarios produced the expected results.

## 2. Failure Observations

No failed test cases were observed during the six documented tests. The application successfully handled mood-based recommendations, language filtering, watched-movie exclusion, unusual mood inputs and favourite movie preferences.

## 3. Prompt Improvement

The recommendation prompt was improved to make the generated recommendations more relevant and reliable.

The following changes were introduced:

- Restricted recommendations to movies available in the supplied candidate list.
- Prevented already-watched movies from being recommended.
- Added explanations for each recommendation.
- Improved connections between the user's favourite movies and suggested movies.
- Restricted spoilers to information available in the supplied plot summaries.

## 4. Retesting and Improvement Results

The improved recommendation instructions were evaluated against the documented test scenarios.

The results demonstrated that the application could:
- Generate mood-based movie recommendations.
- Apply language preferences correctly.
- Exclude watched movies.
- Handle unusual mood inputs.
- Use favourite movie preferences when generating suggestions.
- Restrict recommendations to the available movie catalogue.

The documented test results showed successful outcomes across all six test cases.

## 5. Conclusion

The Movie Recommendation Assistant successfully completed all six documented test scenarios, achieving a 100% success rate. Prompt improvements helped establish clearer recommendation constraints and responsible AI behaviour. The application demonstrated the ability to generate personalised movie recommendations while respecting user preferences and dataset limitations.
