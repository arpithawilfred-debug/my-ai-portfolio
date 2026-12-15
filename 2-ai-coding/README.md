# 2-ai-coding
# AI-Powered Invoice and Email Data Extractor

## Project Overview

This project is an AI-assisted invoice and email data extraction application developed using Python, Streamlit and the Groq API. It extracts important information from unstructured invoice or email text and converts it into structured JSON output.

## Problem Statement

Invoices and payment-related emails often contain information in unstructured formats. Manually identifying details such as the billed person's name, date, amount and service category can take time.

The objective of this project is to use Generative AI to automatically identify and extract these details.

## Technologies Used

- Python
- Streamlit
- Groq API
- Large Language Models
- JSON

## Features

- Accepts unstructured invoice or email text through a text input area.
- Uses a Groq language model to extract relevant information.
- Extracts four fields:
  - Name – Person being billed
  - Date – Invoice-related date
  - Amount – Payment amount
  - Category – Type of service
- Displays the extracted information in JSON format.
- Attempts up to three times to obtain valid JSON output.

## How It Works

1. The user enters messy invoice or email text into the Streamlit application.
2. The application sends the input text and extraction instructions to the Groq API.
3. The AI model identifies the requested information.
4. The response is checked using Python's JSON parser.
5. If valid JSON is received, the extracted information is displayed.
6. If the response cannot be parsed, the application retries the request up to three times.

## Sample Input

An invoice-related email containing:
- A person's name
- An invoice or due date
- An amount
- A description of the service provided

## Sample Output

```json
{
  "name": "Rahul",
  "date": null,
  "amount": "₹28,500",
  "category": "Graphic Design Services"
}
```

The application also processed multiple invoice-related records and returned a JSON list containing the extracted details for five people.

## Testing and Results

The application was tested using different invoice and email inputs.

| Test Case | Result |
|---|---|
| Extracting details from one invoice | Valid JSON generated |
| Extracting details from multiple invoices | Valid JSON list generated |
| Identifying names | Successful |
| Extracting payment amounts | Successful |
| Identifying service categories | Successful |
| Handling missing invoice dates | Returned null in one test |

The tests demonstrated that the model could extract structured information from unstructured text. However, the date field requires careful verification.

## Bug Identified

During testing and code review, the following issues were identified:

1. **Duplicate input:** The input text was appended to the prompt twice, which could send unnecessary repeated information to the model.
2. **Date identification:** In one test, the model returned `null` because the invoice date was not explicitly available. In another test, it used the due date as the invoice date, which could result in incorrect information.
3. **API key security:** The API key was directly written in the Python source code instead of being stored securely as an environment variable.

## Suggested Fixes

- Remove the duplicate `+ t` from the API request.
- Clearly distinguish between invoice dates and due dates in the extraction instructions. Return `null` when the invoice date is unavailable.
- Store the Groq API key in an environment variable or Streamlit secrets instead of hardcoding it.

## Responsible AI Considerations

- AI-generated information should be checked against the original invoice.
- The model should not guess missing dates or payment details.
- Personal and financial information should be handled securely.
- API keys should never be exposed in public repositories.
- Invalid or incomplete JSON responses should be handled safely.

## Conclusion

This project demonstrates how Generative AI can be used to automate information extraction from unstructured text. It helped me understand how to integrate an AI API with Python, process JSON responses, identify errors and recognise the importance of validating AI-generated information.

