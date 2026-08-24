# Chat with PDF and DOC using OpenAI

<img src="./art/demo.gif?raw=true">

## Overview
A simple, user-friendly chatbot that answers questions and extracts information from PDF and DOC files using the OpenAI language model. It understands natural language queries and responds with relevant content pulled from your documents.

## Features
- Interactive chatbot interface
- PDF and DOC parsing
- Easy-to-use Streamlit web application

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd chat-with-pdf
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Add your OpenAI API key to a `.env` file in the project root:
   ```
   OPENAI_API_KEY=your_api_key_here
   ```

4. Start the Streamlit app:
   ```bash
   streamlit run app.py
   ```

## License
This project is licensed under the MIT License.

## Acknowledgments
- Built with the [OpenAI API](https://openai.com) for natural language processing.
