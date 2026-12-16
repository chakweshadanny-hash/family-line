# Family Line

Private texting and voice calls between you and your family. You keep the app open on your computer, and your family joins with a link.

## 1. Put it online (one time, free, about 5 minutes)

The link only works if the files are on a website. The easiest free option:

1. Go to https://app.netlify.com/drop and create a free account (email is enough).
2. Unzip this folder, then drag the whole `familyline` folder onto the page.
3. Netlify gives you an address like `https://something-random.netlify.app`. That is your app.
4. Optional: in Site settings, rename it to something like `chakwesha-family.netlify.app`.

GitHub Pages or Cloudflare Pages work the same way if you prefer them.

## 2. Install it on your desktop

1. Open your Netlify address in Chrome or Edge.
2. Click the install icon at the right end of the address bar (or menu > "Install Family Line").
3. It now opens in its own window with its own icon, like a normal desktop app.
4. Type your name (for example "Dad") and click **Start my line**.
5. Click **Turn on notifications** so you hear and see new messages and calls.

## 3. Invite your son and wife

1. Click **Copy link** and send it by WhatsApp or SMS.
2. They open it in their phone browser, type their name once, and they are connected.
3. On a phone they can use "Add to Home screen" so it opens like an app next time.

## Good to know

- **Your app must be open** for them to reach you. Calls and messages go directly between devices; there is no server storing anything.
- Messages typed while the other person is offline show "waiting" and are delivered as soon as both of you are online.
- Chat history is kept on each device only.
- **New link** makes a fresh invite and the old link stops working. Use it if a link was shared by mistake, then resend to your family.
- Only one window of the app can be open on your computer at a time.
- If calls connect but there is no sound on some mobile networks, the network is blocking direct audio. Add a TURN server in `index.html` (the `TURN` setting near the top of the script; free accounts are available at metered.ca) and upload again.
