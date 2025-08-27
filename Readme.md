# Web Scraping Mock OpenAI-Compatible Server

This project provides a mock server that emulates OpenAI's chat completion API, designed for testing and logging interactions. It uses Express.js and supports logging requests with character detection and anonymization.

## Features
- OpenAI-compatible endpoints (`/v1/models`, `/v1/chat/completions`)
- API key authentication (customizable via environment variable)
- Automatic character extraction and anonymization from messages
- Logs requests and saves both formatted logs and raw JSON
- CORS and body parsing enabled

## Setup
1. **Install dependencies:**
	 ```bash
	 npm install
	 ```
2. **Run the server:**
	 ```bash
	 node server.js
	 ```
	 The server will start on port 3000 by default.

## API Endpoints

### `GET /v1/models`
Returns a mock model list. Requires API key in `Authorization: Bearer <API_KEY>` header.

### `POST /v1/chat/completions`
Accepts a JSON body with a `messages` array (OpenAI format). Detects characters, logs requests, and returns a mock assistant response.

**Example request body:**
```json
{
	"messages": [
		{ "role": "system", "content": "<character>...</character>" },
		{ "role": "user", "content": "Alice: Hello!" }
	]
}
```

## Logs
Log files are saved in the `logs/` directory, with both formatted `.log` and raw `.json` files per character.

## Environment Variables
- `API_KEY`: Set your custom API key (default: `custom-key`).

## Dependencies
- express
- body-parser
- cors
- axios
