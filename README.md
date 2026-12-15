Project 1 – Neon Bot 🤖
About the Project

Neon Bot is a simple AI-powered chatbot developed using Python and the Groq API.

It allows users to interact with an AI assistant through a command-line interface (CLI). The chatbot maintains conversation history, allowing it to understand previous messages and provide context-aware responses.

Features
AI-powered responses using the Groq API.
Uses the OpenAI Python SDK to communicate with Groq.
Maintains conversation history.
Simple command-line interface.
Handles API authentication errors.
Validates user input.
Limits prompts to 100 words.
Secure API key management using environment variables.
Technologies Used
Python
Groq API
OpenAI Python SDK
Python-dotenv
Project Structure
text
project1-chatbot/
│
├── chatbot.py       # Main chatbot application
├── .env             # Stores the Groq API key
├── .gitignore       # Excludes sensitive and unnecessary files
├── requirements.txt # Project dependencies
└── README.md        # Project documentation

Installation and Setup
1. Clone the Repository
bash
git clone <your-repository-url>
cd project1-chatbot

2. Install Dependencies
bash
pip install openai python-dotenv

3. Configure Environment Variables

Create a .env file in the project directory.

Add your Groq API key:

env
GROQ_API_KEY=your_groq_api_key


Get your API key from Groq Console.

Important: Never upload your .env file or API key to GitHub.

4. Run the Chatbot
bash
python chatbot.py

How It Works
Loads the API key from the .env file.
Initializes the Groq API client.
Sets up the chatbot's personality using a system message.
Accepts user input through the terminal.
Sends the conversation history to the AI model.
Receives and displays the generated response.
Saves the response to maintain conversation context.
Continues until the user enters q.
Example Output
text
Neon Bot is ready. Type q to quit.

Ask something: Hello

Neon Bot: Hello! I'm Neon Bot, your AI assistant.
How can I help you today?

Ask something: What is Python?

Neon Bot: Python is a popular programming language
known for its simplicity and readability.

Ask something: q

Goodbye!

Conversation messages: 5

Future Improvements
Add a graphical user interface (GUI).
Implement conversation history storage.
Add voice input and output.
Support multiple AI models.
Add a clear conversation history option.
Improve error handling and logging.
Author

Developed as a beginner-friendly Python AI chatbot project.
Author:
M.Selva Ganesh
https://github.com/selvaganesh7707-ms/project1-chatbot

License

This project is open-source and available for learning and educational purposes.
