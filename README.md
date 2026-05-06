# Simple ChatBot With Memory

A simple interactive chatbot powered by Google's Gemini AI with conversation memory support using LangChain.

## Overview

This project implements a command-line chatbot that:
- Uses Google's Gemini 3.1 Flash Lite model for AI responses
- Maintains conversation history within a session
- Streams responses in real-time for better user experience
- Built with LangChain for easy integration and customization

## Features

- **AI-Powered Conversations**: Leverages Google Gemini API for intelligent responses
- **Message History**: Maintains chat history within sessions for context-aware responses
- **Real-Time Streaming**: Shows responses as they are generated, not all at once
- **Simple CLI Interface**: Easy-to-use command-line interaction

## Requirements

- Python 3.8+
- Google API credentials for Gemini
- See `requirements.txt` for dependencies

## Installation

1. **Clone or download this project** to your local machine

2. **Create a virtual environment** (optional but recommended):
   ```bash
   conda create -n langchain python=3.9
   conda activate langchain
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up Google API credentials**:
   - Get your Google API key from [Google AI Studio](https://aistudio.google.com/app/apikey)
   - Create a `.env` file in the project root:
     ```
     GOOGLE_API_KEY=your_api_key_here
     ```

## Usage

Run the chatbot:
```bash
python main.py
```

Once started, you can type your questions or messages at the prompt (`>`) and press Enter to get responses from the AI:

```
> What is the capital of France?
The capital of France is Paris...
> Tell me more about it.
Paris is not only the capital but also...
```

The chatbot remembers previous messages in the conversation, allowing for context-aware follow-up questions.

## Project Structure

```
SimpleChatBotWithMemory/
├── main.py           # Main chatbot application
├── requirements.txt  # Python dependencies
├── .env             # Environment variables (create this file)
└── README.md        # This file
```

## How It Works

1. **Session Management**: Each conversation session is identified by a session ID and maintains its own message history
2. **Chat History**: Uses `InMemoryChatMessageHistory` to store messages within the current session
3. **Prompt Template**: Includes a system prompt to guide the AI's behavior
4. **Streaming**: Responses are streamed token-by-token using `with_message_history.stream()`

## Dependencies

- **LangChain**: Framework for building AI applications
- **langchain-google-genai**: Integration with Google's Gemini API
- **python-dotenv**: Environment variable management

See `requirements.txt` for complete list with versions.

## Notes

- The chatbot uses session ID `"acbde123"` by default - you can modify this for different users or sessions
- Conversation history is stored in memory and will be lost when the program exits
- For production use, consider adding persistent storage for chat history

## License

This project is provided as-is for educational purposes.
