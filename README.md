# Fetch Demonstration

A demonstration project that shows how the JavaScript `fetch()` API works with streaming responses and why you might need two awaits when working with fetch.

## Project Overview

This project demonstrates:

- How to create a simple Node.js HTTP server
- How to stream JSON data slowly to simulate network delays
- How to use the `fetch()` API to make HTTP requests
- The difference between fetching data normally vs. streaming responses
- CORS handling for cross-origin requests

## Project Structure

```
├── server.js      # Node.js HTTP server that serves HTML and streams JSON
├── index.html     # Frontend with fetch demonstration buttons
├── data.json      # Sample JSON data (Elliot's Neovim Odyssey story)
├── example.js     # Additional example code
└── README.md      # This file
```

## How It Works

### Server (`server.js`)

- Serves the HTML page at `http://localhost:3000/`
- Provides JSON data at `http://localhost:3000/json`
- Streams JSON data character by character with a 2ms delay to simulate slow network
- Includes CORS headers to allow cross-origin requests

### Frontend (`index.html`)

- Contains buttons to trigger different types of fetch requests
- Demonstrates fetching JSON data
- Shows how to handle streaming responses
- Displays the fetched data on the page

## Getting Started

1. **Start the server:**

   ```bash
   node server.js
   ```

2. **Open your browser:**
   Navigate to `http://localhost:3000`

3. **Test the fetch functionality:**
   - Click "Fetch JSON" to fetch the complete JSON data
   - Click "Fetch Stream" to see the streaming response in action

## Why Two Awaits?

When using `fetch()`, you often need two awaits:

1. **First await**: Waits for the response headers to arrive

   ```javascript
   const response = await fetch("http://localhost:3000/json");
   ```

2. **Second await**: Waits for the response body to be parsed
   ```javascript
   const data = await response.json();
   ```

This separation allows you to:

- Check response status before parsing
- Handle different response types (JSON, text, blob, etc.)
- Implement streaming for large responses
- Handle errors at different stages

## Features

- **Slow Streaming**: The server deliberately streams JSON data slowly to demonstrate network behavior
- **CORS Support**: Proper CORS headers to allow cross-origin requests
- **Error Handling**: Demonstrates proper error handling with fetch
- **Multiple Endpoints**: Different endpoints for HTML and JSON content

## Requirements

- Node.js (any recent version)
- A modern web browser
- No additional dependencies required
