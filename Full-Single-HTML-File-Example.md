This code can be pasted to a file and be used with the builds
You can use 'npm run build' and then pasting this file in the dist folder as index.html, To Host using node type 'npm run preview'
I will also try to add some releases that can be used without building.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Headless AI Chat</title>
    <script src="./ai-chat-widget.iife.js"></script>
    
    <style>
        /* Hide the default widget UI completely */
        ai-chat-widget { display: none !important; }

        /* Custom Host Styles (Headless UI) */
        #custom-ui { max-width: 500px; margin: 20px auto; font-family: sans-serif; }
        #chat-window { height: 300px; border: 1px solid #ddd; overflow-y: auto; padding: 10px; margin-bottom: 10px; }
        .user-msg { text-align: right; color: blue; margin-bottom: 5px; }
        .bot-msg { text-align: left; color: green; margin-bottom: 5px; }

        /* index.html <style> block */
        .bot-msg ul { list-style-type: disc; margin-left: 20px; }
        .bot-msg strong { font-weight: bold; }
        .bot-msg code { background: #eee; padding: 2px 4px; border-radius: 4px; }
        .bot-msg p { margin-bottom: 8px; }
    </style>
</head>
<body>

    <div id="custom-ui">
        <h2>My Custom Headless Interface</h2>
        <div id="chat-window"></div>
        <input type="text" id="user-input" placeholder="Type here...">
        <button onclick="sendMessage()">Send</button>
    </div>

    <ai-chat-widget id="bridge" api-key="AIzaSyDjRJ8kwsH2xpG1ek0OwPYciO0HYKMYmVA" use-markdown="true"></ai-chat-widget>

    <script>
        const bridge = document.getElementById('bridge');
        const chatWindow = document.getElementById('chat-window');
        const inputField = document.getElementById('user-input');

        // 3. Sync UI whenever the bridge state changes
        // index.html
        bridge.addEventListener('history-updated', (e) => {
            const history = e.detail;
            chatWindow.innerHTML = history.map(msg => {
                const isBot = msg.role === 'model';
                
                // Use the bridge's internal parser for bot messages
                const content = isBot ? bridge.parse(msg.parts[0].text) : msg.parts[0].text;

                return `
                    <div class="${isBot ? 'bot-msg' : 'user-msg'}">
                        <strong>${msg.role}:</strong> 
                        <div>${content}</div>
                    </div>
                `;
            }).join('');
            chatWindow.scrollTop = chatWindow.scrollHeight;
        });

        async function sendMessage() {
            const text = inputField.value;
            if (!text) return;

            const currentHistory = bridge.history || []; 
            
            const newHistory = [
                ...currentHistory, 
                { role: 'user', parts: [{ text }] }
            ];

            bridge.pushHistory(newHistory);
            
            inputField.value = '';
        }
    </script>
</body>
</html>
```