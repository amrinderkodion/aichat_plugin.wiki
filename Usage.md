This documentation provides a guide on how to use and integrate the AI Chat Web Component based on the provided project files.

### 1. Overview

The project is a React-powered Web Component (`<ai-chat-widget>`) that integrates with the Google Gemini API. It is designed with a "Bridge" architecture, allowing it to be used as a standard UI widget or as a "headless" logic engine where the host provides a custom interface.

### 2. Standard Integration

To use the default UI, include the component in your HTML and provide your API key.

```html
<script src="./ai-chat-widget.iife.js"></script>

<ai-chat-widget 
  api-key="YOUR_GEMINI_API_KEY" 
  use-markdown="true">
</ai-chat-widget>

```

#### Configurable Attributes

* `api-key`: Your Google Gemini API key.
* `use-markdown`: Set to `"true"` to enable Markdown parsing for AI responses.

### 3. Headless Usage

In headless mode, the default UI is hidden, and you interact with the component via JavaScript.

#### Setup

Hide the widget using CSS and create your own UI elements.

```html
<style>
  ai-chat-widget { display: none !important; }
</style>

<div id="chat-window"></div>
<input type="text" id="user-input">
<button onclick="sendMessage()">Send</button>

<ai-chat-widget id="bridge" api-key="YOUR_KEY"></ai-chat-widget>

```

#### JavaScript Implementation

Use the public API of the component to send messages and listen for updates.

```javascript
const bridge = document.getElementById('bridge');

// Listen for updates to refresh your custom UI
bridge.addEventListener('history-updated', (e) => {
    const history = e.detail;
    // Map history to your custom HTML
    document.getElementById('chat-window').innerHTML = history.map(msg => `
        <div class="${msg.role}">${msg.parts[0].text}</div>
    `).join('');
});

async function sendMessage() {
    const input = document.getElementById('user-input');
    // 1. Get current history from bridge
    const currentHistory = bridge.history || []; 
    // 2. Add new user message
    const newHistory = [...currentHistory, { role: 'user', parts: [{ text: input.value }] }];
    // 3. Push to bridge to trigger Gemini API
    bridge.pushHistory(newHistory);
    input.value = '';
}

```

### 4. Advanced Customization

#### Overriding Query Logic

You can intercept the chat logic to use your own backend instead of calling Gemini directly from the frontend.

```javascript
const widget = document.querySelector('ai-chat-widget');
widget.onQuery = async (text, history) => {
    // Call your own server
    const response = await fetch('/my-api', { method: 'POST', body: JSON.stringify({ text, history }) });
    return await response.text(); 
};

```

#### Styling

The default UI uses CSS variables that can be overridden by the host.

* `--chat-primary`: Sets the theme color for the header and user message bubbles.

### 5. Technical Details

* **State Management**: The component maintains an internal `history` array in the format expected by the Gemini API: `{ role: 'user' | 'model', parts: [{ text: string }] }`.
* **Reactivity**: When `pushHistory` is called, the component re-renders the internal React app and dispatches a `history-updated` event.
* **Markdown Parsing**: Uses the `marked` library to convert AI-generated strings into HTML when `useMarkdown` is enabled.