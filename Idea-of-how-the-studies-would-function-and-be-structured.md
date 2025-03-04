This is just my idea of how the studies can function and be structured.

## Structure

- Each question type is a component with the basic structure of the question type
- When a new study is created, it will store the questions in the database with the structure (examaple):
```JSON
{
  "studies": [
    {
      "id": 1,
      "title": "Transportation and Job Satisfaction",
      "description": "This study aims to understand commuting preferences and job satisfaction levels.",
      "questions": [
        {
          "id": 1,
          "questionType": "multiple-choice",
          "questionTitle": "What is your preferred mode of transportation?",
          "choices": ["Car", "Bicycle", "Public Transport", "Walking"]
        },
        {
          "id": 2,
          "questionType": "scale-rating",
          "questionTitle": "How satisfied are you with your current job?",
          "scale": {
            "min": 1,
            "max": 5,
            "labels": ["Very Dissatisfied", "Dissatisfied", "Neutral", "Satisfied", "Very Satisfied"]
          }
        }
      ]
    },
    {
      "id": 2,
      "title": "Health and Lifestyle",
      "description": "This study explores participants' health habits and service satisfaction.",
      "questions": [
        {
          "id": 1,
          "questionType": "open-ended",
          "questionTitle": "What do you think can be improved in our services?",
          "placeholder": "Write your answer here..."
        },
        {
          "id": 2,
          "questionType": "yes/no",
          "questionTitle": "Do you exercise regularly?",
          "choices": ["Yes", "No"]
        }
      ]
    }
  ]
}
```
- When a study is requested by the participant, we get the questions and edit the structure of the components
