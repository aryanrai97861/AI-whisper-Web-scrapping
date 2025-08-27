### 1. Setting up server.

- First of all download these two files and keep them in a folder together: server.js and package.json.

- Then:
If you are on windows, right click an empty space and open terminal in the folder.
If you are on linux/mac, open terminal to that folder.

- Run ``npm i`` in the terminal. "This is one time step only."

- Then, run node server.js. It will start the node js server.

### Setting up cloudflare.
- Setup cloudflare try on your system. https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/

- Run this command by opening other terminal window. ``cloudflared tunnel --url http://localhost:3000``

- Wait for few seconds and you will get a url.

- Copy the url that is ending with "trycloudflare.com".

### Setup

- Open AI

- It only works for the character cards that are proxy enabled.

- Go to your desired proxy enabled card and start chat.

- Click on the upper right corner where it is written "Using Janitor" or "Using ...".

- Select "proxy" among the options.

- Select custom in model and keep other settings like this.

- In the url box, paste the trycloudflare url that you copied before and add this in the end /v1/chat/completions

- Add mock-model-1 in model name and custom-key in API key field box.

- Scroll down and click on save settings.

- Refresh the chat page

- Now send any message like "hi".

### Final Steps:
- After sending, come to your terminal where the node js server is running.

- You will also find a file name "requests.log" in the folder where server.js file is.

- You will find two XML tags wrapped section, one with your persona name and another with character card name.

- The details between the tags is the information of the character card.

- Just copy the details either from the "requests.log" file or from the terminal output and paste it inside SillyTavern.

- Close both the terminal after you are done.

