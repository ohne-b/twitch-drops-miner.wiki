1. Open [@BotFather](https://t.me/BotFather), send `/newbot` and follow the prompts.
   Choose a username ending in `bot` and copy the token.
2. Open your new bot using BotFather's link and send `/start`. It does not need to reply yet.
3. In a private browser window, open `https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates`.
   Replace `YOUR_BOT_TOKEN` with your token and keep the `bot` prefix.
4. Find your message and copy the number under `message` > `chat` > `id`.
   If `result` is empty, send the bot `hi` and refresh.
5. In **Settings > Notifications**, enable claim alerts and/or **Allow remote control**.
   Enter the token and chat ID, save, then select **Send test**.

Keep the token and its URL private. Revoke a shared token through BotFather.

## Commands

Use `/accounts` to choose an account, then `/status`, `/pause`, `/resume` or `/mine Game`.
This choice is separate from the account viewed in the dashboard. `/help` lists the commands.

`/mine` adds a game from current campaigns or saved games. It keeps existing priorities,
pause state and manual channel selection. Pause stops watching; automatic claims continue.

One bot serves all accounts. Choose which accounts send claim alerts in Notifications.
Remote control accepts only your private chat, using a positive chat ID. Use a dedicated bot
for one installation. Commands from before startup or reconfiguration, or over two minutes
old, are ignored.

If commands conflict, stop the other bot receiver or use another bot. The miner does not
remove existing webhooks.
