# AI-Powered Personalized Learning Roadmap Generator

An AI-powered application that helps learners create personalized learning roadmaps based on their current skills, experience level, learning goals, available study time, and target duration.

Built with **Python, Groq API, and Gradio**, the project uses a large language model to generate structured learning plans and provides tools to support learners throughout their learning journey.

## Features

- **Personalized Learning Roadmaps:** Generate learning roadmaps based on your current skill level, learning objectives, and available time.
- **Structured Learning Phases:** Break learning goals into manageable phases with topics and milestones.
- **Daily Learning Planner:** Organize learning activities into a daily schedule.
- **Learning Resource Recommendations:** Suggest useful learning resources from trusted domains.
- **AI Learning Assistant:** Ask questions and receive AI-generated explanations and guidance.
- **Quizzes and Evaluation:** Generate quizzes and evaluate submitted answers.
- **Progress Tracking:** Track learning progress and completed activities.
- **Roadmap Modification:** Adjust an existing roadmap when your learning goals or requirements change.
- **JSON-Based Data Storage:** Store roadmap and progress information in JSON format.

## Technology Stack

| Technology   | Purpose                                      |
| ------------ | -------------------------------------------- |
| Python       | Core application logic                       |
| Google Colab | Development and execution environment        |
| Groq API     | AI-powered roadmap generation and assistance |
| Gradio       | Interactive web interface                    |
| JSON         | Data storage and structured output           |

## Project Workflow

1. The learner enters their learning preferences and requirements.
2. The application sends the information to the Groq API.
3. The AI generates a personalized learning roadmap.
4. The roadmap is organized into learning phases and activities.
5. The learner can explore resources, ask the AI assistant questions, and take quizzes.
6. Progress information is recorded so the learner can monitor completed activities.
7. The learner can request changes to the roadmap as needed.

## Getting Started

### Prerequisites

You will need:

- A Google account to access Google Colab.
- A Groq API key.
- Basic familiarity with using Google Colab.

### 1. Clone the Repository

```bash
git clone https://github.com/aneeqaawan12/AI-Powered-Personalized-Learning-Roadmap-Generator.git
```

### 2. Open the Notebook

Open the `.ipynb` notebook in Google Colab.

Alternatively, upload the notebook manually to [Google Colab](https://colab.research.google.com/).

### 3. Install Dependencies

Run the following command in a Colab code cell:

```python
!pip install -q -U groq gradio 
```

### 4. Configure Your Groq API Key

1. Create an API key from the [Groq Console](https://console.groq.com/).
2. Open the **Secrets** panel in Google Colab.
3. Add a new secret named:

```text
GROQ_API_KEY
```

4. Paste your API key as its value.
5. Enable notebook access to the secret.

**Security note:** Never publish your API key in your notebook, source code, or GitHub repository.

### 5. Run the Application

Execute the notebook cells in order.

Once the application launches, Gradio will provide a local interface link. If the notebook is configured to create a public Gradio share link, you can use that link to access the application in your browser.

## Example User Inputs

A learner can provide information such as:

| Input               | Example                                  |
| ------------------- | ---------------------------------------- |
| Learning Topic      | Python Programming                       |
| Current Skill Level | Beginner                                 |
| Target Duration     | 30 Days                                  |
| Daily Study Time    | 2 Hours                                  |
| Learning Objective  | Become proficient in Python fundamentals |

Based on these inputs, the application generates a structured learning plan.

## Project Structure

```text
AI-Powered-Personalized-Learning-Roadmap-Generator/
│
├── AI_Personalized_Learning_Roadmap_Generator.ipynb
├── README.md
└── .gitignore
```

The main application is implemented in the Google Colab notebook.

## Current Limitations

This project is an educational prototype. Some functionality can be improved further:

- The daily planner uses a basic scheduling approach rather than a fully adaptive scheduling algorithm.
- Progress tracking is currently basic and can be extended with analytics and visual progress indicators.
- Recommended resource links are filtered using trusted-domain rules; they are not guaranteed to be live or independently verified.
- JSON storage in Google Colab is not a permanent database and may not persist reliably across sessions.
- User authentication and multi-user cloud storage are not currently implemented.

## Future Improvements

Potential improvements include:

- Adaptive learning schedules based on learner performance.
- Visual dashboards and detailed progress analytics.
- Persistent database integration.
- User accounts and authentication.
- More advanced quiz types and performance evaluation.
- Automatic verification of recommended learning resources.
- Deployment as a permanent web application.

## Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request describing your improvements.

## License

This project is available for educational and learning purposes. Add a suitable open-source license, such as the MIT License, if you want others to reuse and modify the code under those terms.

---

**Developed using Python, Groq API, Google Colab, and Gradio.**
