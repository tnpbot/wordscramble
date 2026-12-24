# Word Scramble

A hands-off Twitch chat word guessing game for OBS. Viewers type guesses in chat whenever they like, and the first correct guess wins the round.

- Each word starts with one random letter showing.
- More letters can appear on a timer, but the last letter is never revealed.
- The winner goes on the on-screen leaderboard, and the next word starts a few seconds later.
- An optional scrambled-letters hint shows the whole word mixed up, and can reshuffle itself on a timer.
- No commands, mods, or streamer involvement are needed once it's running.
- No Twitch authorization needed. The game only reads chat.
- Connect Firebot, Streamer.bot, or Mix It Up to add chat messages, sounds, or points.
- **Collab mode** lets two streams play the same word at the same time during a Stream Together with Shared Chat, each in its own colors.

## Contents

- [Requirements](#requirements)
- [Step 1: Download the game](#step-1-download-the-game)
  - [Download the zip file](#download-the-zip-file)
  - [Unzip it on Windows](#unzip-it-on-windows)
  - [Unzip it on a Mac](#unzip-it-on-a-mac)
  - [Move it to a permanent folder](#move-it-to-a-permanent-folder)
- [Step 2: Add it to OBS and set your channel](#step-2-add-it-to-obs-and-set-your-channel)
- [Step 3: Set up your word list (optional)](#step-3-set-up-your-word-list-optional)
- [Step 4: Choose the look and game options](#step-4-choose-the-look-and-game-options)
  - [Color themes](#color-themes)
  - [Your own colors with OBS Custom CSS](#your-own-colors-with-obs-custom-css)
- [Step 5: Connect a chat bot (optional)](#step-5-connect-a-chat-bot-optional)
  - [Firebot](#firebot)
  - [Streamer.bot](#streamerbot)
  - [Mix It Up](#mix-it-up)
- [Collab mode: one game across two streams](#collab-mode-one-game-across-two-streams)
- [Settings in the file](#settings-in-the-file)
- [Troubleshooting](#troubleshooting)

## Requirements

- **OBS Studio**, or another streaming app that supports browser sources
- **The Word Scramble game file**, the `.html` file in this repository
- **A text editor** (optional), such as Notepad (Windows), TextEdit in plain text mode (Mac), or VS Code. You only need one to connect a Google Sheet or a chat bot.
- **A Google account** (optional), for your own live word list
- **Firebot, Streamer.bot, or Mix It Up** (optional), for chat announcements, sounds, or points

## Step 1: Download the game

You don't need a GitHub account, and you don't need to know anything about code. You'll download everything as one **zip file** (a compressed folder), unzip it, and put the folder somewhere it can stay.

### Download the zip file

1. At the top of this page, click the green **Code** button.
2. At the bottom of the menu that opens, click **Download ZIP**.
3. Your browser saves a file ending in `.zip`, usually in your **Downloads** folder.

The zip holds the game file, this README, and the theme preview pictures. You only need the game file, the one ending in `.html`.

> [!TIP]
> Don't right-click the game file in the GitHub file list and choose "Save link as." That saves GitHub's web page, not the game. If you'd rather download only the game file, click its name in the list, then click the **Download raw file** button (a down arrow) near the top right of the file view.

### Unzip it on Windows

A zip file has to be unzipped ("extracted") before you use it. If you double-click a zip, Windows lets you look inside, but the files aren't really saved anywhere yet, and OBS can't load them properly from there.

1. Open **File Explorer** and go to your **Downloads** folder.
2. Find the zip file. It has a zipper on its icon, or "Compressed (zipped) Folder" in the Type column.
3. Right-click it and choose **Extract All…**
4. In the window that opens, click **Extract**.
5. A new, normal folder with the same name opens. That's the one you'll use.

You can delete the zip file afterward.

### Unzip it on a Mac

1. Open **Finder** and go to your **Downloads** folder.
2. Double-click the zip file. Your Mac unzips it right away and puts a normal folder with the same name next to it.

If you downloaded with Safari, it may have unzipped the file for you already. In that case you'll see a folder in Downloads and no zip file, and you can skip this step.

You can delete the zip file afterward.

### Move it to a permanent folder

OBS loads the game from wherever it is each time you stream, so put it somewhere you won't move or tidy away.

1. Open your **Documents** folder and make a new folder named `Stream Overlays`.
   - Windows: right-click an empty spot, then choose **New > Folder**.
   - Mac: right-click an empty spot, then choose **New Folder**.
2. Drag the unzipped folder from Downloads into `Stream Overlays`.
3. Open it and find the game file, ending in `.html`. If your computer hides file endings, it's the one with a web browser icon.

You don't need to edit the file to start playing. Your channel name goes in the gear menu in the next step.

> [!NOTE]
> If you move or rename the folder later, OBS loses track of the game. Open the source's Properties, click **Browse**, and choose the game file again.

**Getting a newer version later:** download and unzip the new zip the same way, then replace the old game file with the new one, keeping the same name and folder. Your channel, colors, and leaderboard are saved in OBS, not in the file, so they carry over. If you edited settings in the old file (like your Google Sheet link or bot settings), copy them into the new file before you replace it.

## Step 2: Add it to OBS and set your channel

**Add the browser source**

1. In OBS, click **+** under Sources and choose **Browser**. Name it "Word Scramble."
2. Check **Local file**, click **Browse**, go to the folder from [Step 1](#move-it-to-a-permanent-folder), and select the game file (the one ending in `.html`).
3. Set **Width** to `1000` and **Height** to `900`. This leaves room for the Large size, the Wide bar layout, and the gear menu. Empty space is transparent. (The gear menu scrolls if the source is shorter.)
4. **Uncheck** "Shutdown source when not visible." If it stays checked, hiding the source stops the game, and guesses made while it's hidden are missed.
5. Click **OK**, then drag and resize the game where you want it in your scene.

**Set your channel**

1. Make sure the source is **visible** (eye icon on).
2. Right-click the source and choose **Interact**.
3. Move your mouse over the overlay and click the gear in its top-right corner.
4. Near the bottom of the menu, type your Twitch channel name in **Twitch channel**.
5. Click **Save and restart** (or press Enter).

Within a few seconds the overlay shows a word with one letter. If it says "Connecting to chat" for longer than that, see [Troubleshooting](#troubleshooting).

OBS remembers your channel, so you only do this once.

> [!TIP]
> After editing the file later, open the source's Properties and click **Refresh cache of current page** so OBS loads your changes.

## Step 3: Set up your word list (optional)

Out of the box, the game uses its built-in list of about 100 everyday words. Making your own list in a Google Sheet lets you pick themed words, and you or a mod can change them from any device mid-stream without reloading anything.

### Create the sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a blank spreadsheet. Give it a name like "Word Scramble Words."
2. Type **Words** in cell A1 as a header. The game skips it.
3. Starting in A2, type one word per cell going down **column A**. Leave the other columns empty.

### Publish it and connect it

1. Go to **File > Share > Publish to web**.
2. Pick your sheet tab, choose **Comma-separated values (.csv)**, and click **Publish**.
3. Copy the link it shows.
4. Open the game file in your text editor (right-click it, then **Open with**). Don't double-click it, since that opens it in a web browser instead.
5. Find the **SETTINGS** section near the top of the script, and paste the link between the quotes in `WORDS_SHEET_URL`.
6. Save the file and refresh the browser source.

### Choosing words

- Only single words made of the letters A to Z are used. Phrases, hyphens, apostrophes, and numbers are skipped, because chat guesses are matched one word at a time.
- Words of 5 to 10 letters tend to play best. Very short words get guessed instantly.
- Avoid words people type in normal chat (like "hello" or "stream"), or someone may win by accident.
- A themed list works well, for example a holiday, a season, or a game you play on stream. Aim for at least 50 words so repeats are rare.

### How updates work

The game checks the sheet every 60 seconds and uses new words starting with the next round. Google can take a few minutes to publish your edits, so changes aren't always instant. If the sheet can't be reached, the game uses the last copy it loaded, or the built-in list if it has never loaded the sheet.

> [!IMPORTANT]
> Keep the published link private. Anyone with it can see every upcoming answer. To let a mod add words, share the sheet with them as an editor instead.

## Step 4: Choose the look and game options

All display and game options are set from the gear menu on the overlay, and every choice is saved between streams.

1. Make sure the Word Scramble source is **visible** (eye icon on). A hidden source shows nothing in Interact.
2. Right-click the source and choose **Interact**.
3. Move your mouse over the overlay. A gear appears in its top-right corner. Click it.
4. Tap the options you want; they change right away. Click **Done** when finished.

The gear only appears while your mouse is over the overlay in the Interact window, so viewers normally never see it.

| Option | Choices |
| --- | --- |
| Color | Any of the [color themes](#color-themes) |
| Size | Small, Medium, Large |
| Layout | Tall panel; Wide bar, with the leaderboard beside the word; or Fit spot, which fills the whole browser source |
| Leaderboard | Show or Hide |
| Reveal letters over time | On, or Off (only the starting letter shows) |
| Seconds between reveals | 5 to 600; use − and + or type a number (shown only when reveals are on, and hidden in collab mode) |
| Scrambled letters hint | Show or Hide a row of the word's letters in mixed-up order |
| Hint letter size | Slider from 16 to 40 pixels (shown only when the hint is on) |
| Reshuffle hint letters over time | On or Off; the hint letters gently fade and rearrange (shown only when the hint is on) |
| Seconds between reshuffles | 5 to 300, default 20; use − and + or type a number (shown only when reshuffling is on) |
| Twitch channel | Your channel name. Click **Save and restart** after changing it. |
| Collab code | Leave empty to play solo. See [Collab mode](#collab-mode-one-game-across-two-streams). |
| Send a test win to Firebot | Runs your Firebot preset list with a pretend winner, to check the connection |
| Reset leaderboard | Click twice to confirm |

The menu also shows which word list is in use, how many words it has, and when the sheet was last checked.

The hint letters never appear in the correct spelling order, and reshuffling stops as soon as someone wins.

**Fit spot layout:** made for a fixed space in a scene layout. Size the browser source to the space you want to fill (for example `655` × `285`), then choose **Fit spot**. The Size options don't apply in this layout, and the leaderboard shows up to 10 names.

### Color themes

All previews show the Medium size and Tall panel layout. Light themes like Rose stand out most on dark game footage; dark themes blend in more quietly.

| | |
| :---: | :---: |
| <img src="images/themes/lavender.png" width="360" alt="Lavender theme preview"> | <img src="images/themes/denim.png" width="360" alt="Denim theme preview"> |
| **Lavender** | **Denim** |
| <img src="images/themes/bubblegum.png" width="360" alt="Bubblegum theme preview"> | <img src="images/themes/forest.png" width="360" alt="Forest theme preview"> |
| **Bubblegum** | **Forest** |
| <img src="images/themes/midnight.png" width="360" alt="Midnight theme preview"> | <img src="images/themes/halloween.png" width="360" alt="Halloween theme preview"> |
| **Midnight** | **Halloween** |
| <img src="images/themes/rose.png" width="360" alt="Rose theme preview"> | <img src="images/themes/rosedark.png" width="360" alt="Dark Rose theme preview"> |
| **Rose** | **Dark Rose** |

More themes in the Color row:

| Theme | Colors |
| --- | --- |
| Stationery | Slate blue with warm gold |
| Check-in Navy & Gold | Deep navy with bright gold |
| Refreshing Summer Fun | Ocean blue with sunny yellow and orange |
| Earth | Olive green with sand and rust |
| Red & Blue | Deep blue with steel blue, cream, and maroon |
| Match overlay | Follows the palette chosen in the Bare Minimum Brigade overlay files. Without those files it uses Stationery. |

### Your own colors with OBS Custom CSS

To use colors that aren't in the list, without editing the game file, paste CSS into the **Custom CSS** box in the browser source's Properties. It overrides whichever theme is picked in the gear menu:

```css
body[data-theme] {
  --panel: #fdf0d5 !important;      /* main background of the box */
  --deep: #003049 !important;       /* letter tiles, timer track, menu background */
  --accent: #780000 !important;     /* title, stitching, timer bar */
  --text: #003049 !important;       /* status line, leaderboard names */
  --reveal: #fdf0d5 !important;     /* revealed letters */
  --win: #669bbc !important;        /* winner text and winning tiles */
  --tile-edge: #0b4a6e !important;  /* edge under each tile */
  --win-edge: #780000 !important;   /* edge under the winning tiles */
  --hint-bg: #669bbc !important;    /* scrambled hint letter background */
  --hint-text: #003049 !important;  /* scrambled hint letter color */
}
```

Change only the lines you want, and delete the rest. Check that the revealed letters are easy to read on the tiles, and the hint letters on their background.

## Step 5: Connect a chat bot (optional)

The game can only read chat, so a bot handles anything that posts in chat, plays a sound, or awards points. When someone wins, the game sends your bot three pieces of information: the winner's name, the word, and the winner's total wins.

Set up whichever bot you use; you can leave the others blank. The bot must be running for this to work, but the game itself works fine without one.

### Firebot

**Create the preset effect list**

1. In Firebot, go to **Preset Effect Lists** and create a new one named "Word Scramble."
2. Under **Arguments**, click **+** three times and name them exactly `username`, `word`, and `wins`.
3. Add an effect such as **Chat** with a message like:
   ```
   $presetListArg[username] got it! The word was $presetListArg[word].
   ```
4. Leave Run Mode on **Sequential (All)** and click **Save**.
5. Reopen the list and expand **How to trigger from Stream Deck**. Copy only the ID at the end of the URL shown, after `/preset/`.
6. Paste that ID between the quotes in `FIREBOT_PRESET_LIST_ID`, save, and refresh the browser source.
7. In the gear menu, click **Send a test win to Firebot**. The line above the button says whether Firebot got it.

**Keep a leaderboard in Firebot (optional)**

1. Go to **Currency** and create one, such as "Word Scramble Wins."
2. Set the payout amounts to **0**, and set **Limit** to a large number like `100000`. A limit of 0 blocks every point.
3. In the Word Scramble preset list, add an **Update Currency** effect: choose the currency, Operation **Add**, Target **Single User**, Username `$presetListArg[username]`, Amount **1**.

**To reset both leaderboards:** use **Reset leaderboard** in the gear menu, then run a one-time Update Currency effect in Firebot set to **Set**, **All Viewers**, Amount **0**.

> [!NOTE]
> If OBS loads the game as a **Local file**, OBS's built-in browser can block the normal request to Firebot. The game then sends the win a second way that works without that permission. In that case the gear menu can only say the win was sent, not confirm Firebot received it.

### Streamer.bot

**Turn on the WebSocket Server**

1. In Streamer.bot, open the **Servers/Clients** tab and choose **WebSocket Server**.
2. Check **Auto Start**, then click **Start Server**. Leave the address `127.0.0.1`, port `8080`, and endpoint `/` unless you have changed them.
3. If you turned on authentication there, put the same password in `STREAMERBOT_PASSWORD`. Otherwise leave it blank.

If you use a different address or port, update `STREAMERBOT_WS` to match, for example `ws://127.0.0.1:8081/`.

**Create the action**

1. Open the **Actions** tab, right-click the actions list, and choose **Add**. Name it "Word Scramble Win."
2. In the sub-actions area, right-click and add what you want to happen. For a chat message, choose **Twitch > Chat > Send Message to Channel** with a message like:
   ```
   %username% got it! The word was %word%. That's %wins% wins!
   ```
3. Leave the action without a trigger; the game runs it directly.
4. In the game file, put the action's exact name between the quotes in `STREAMERBOT_ACTION_NAME`, save, and refresh the browser source.

The name must match exactly, including capital letters and spaces. Inside the action, the arguments `%username%`, `%word%`, and `%wins%` are available to any sub-action.

### Mix It Up

**Turn on the Developer API**

1. In Mix It Up, open the **Services** page.
2. Scroll to **Developer API** and click **Connect**.

**Create the command**

1. Go to **Commands > Action Groups** and create a new one named "Word Scramble Win."
2. Add a **Chat** action with a message like:
   ```
   $arg1text got it! The word was $arg2text. That's $arg3text wins!
   ```
3. Save the action group.

**Find the command ID**

1. With Mix It Up running, open this address in your web browser:
   ```
   http://localhost:8911/api/v2/commands?pageSize=500
   ```
2. Press **Ctrl+F** (or **Cmd+F** on Mac) and search for "Word Scramble Win."
3. Copy the `ID` value that belongs to it. It's a long code with dashes.
4. In the game file, paste that ID between the quotes in `MIXITUP_COMMAND_ID`, save, and refresh the browser source.

Inside the command, `$arg1text` is the winner, `$arg2text` is the word, and `$arg3text` is the winner's total wins.

**Award points (optional):** add a **Consumables** action to the action group that adds 1 of your chosen currency to a specific user, using `$arg1text` as the username.

## Collab mode: one game across two streams

When two streamers use Twitch **Stream Together** with **Shared Chat**, collab mode puts the same word on both streams at the same moment. Guesses from either chat count, and both overlays agree on who won. Each streamer keeps their own colors, size, and layout.

### Set it up

Both streamers do this:

1. Use the **same version** of the game file.
2. Use the **same word list**: the same `WORDS_SHEET_URL`, or both leave it empty for the built-in list.
3. Open the gear menu (see [Step 4](#step-4-choose-the-look-and-game-options)).
4. Make sure **Twitch channel** is your own channel.
5. Type the **same Collab code** as your partner, for example `bmb`. Any word works, as long as it matches.
6. Click **Save and restart**.
7. Compare the **List check** code shown in the gear menu, for example `C41C`. If yours and your partner's match, you have the same word list.

To go back to solo play, clear the Collab code box and click **Save and restart**.

### How it plays

- Every word gets a fixed amount of time: 5 minutes by default, including the 8-second pause at the end.
- A new letter appears every 40 seconds. The last letter is still never revealed.
- If someone solves it early, both overlays show the winner and a countdown, for example "Amy got it! Next word in 2:41."
- If nobody solves it, both overlays show the answer and count down to the next word.
- When two people guess right within a moment of each other, the win goes to whoever Twitch received first, so both overlays name the same winner.
- The scrambled hint shows the same letter order on both streams. Each streamer can still show or hide it.

The two overlays don't connect to each other. Each one works out the word, the reveals, and the timing from the clock and the collab code, so no server or extra setup is needed.

### Things to know

- **One bot announcement:** each overlay runs its own bot effects. If both streamers have a bot effect that posts in chat, Shared Chat shows the message twice. Have only one streamer keep the chat message, or leave the bot settings empty in one copy.
- **Don't edit the sheet during a collab.** If one overlay loads a changed list before the other, the words won't match until both have the same list. The List check code shows when they differ.
- **Refreshing mid-round:** an overlay that refreshes or starts partway through a word doesn't know if someone already won it. It catches up at the next word.
- **Separate leaderboards:** each streamer's leaderboard counts the wins its overlay saw. They match as long as both overlays were running the whole time.
- **Timing settings:** to change the round length or reveal speed, edit `COLLAB_ROUND_SEC` and `COLLAB_REVEAL_SEC` in the file. Both streamers need the same numbers. In collab mode, the gear menu's Seconds between reveals setting is hidden.

## Settings in the file

Everything you need for basic play is in the gear menu. These settings in the **SETTINGS** section of the file are for word lists, bots, and fine-tuning. After editing, save the file and refresh the browser source.

| Setting | What it does | Default |
| --- | --- | --- |
| `DEFAULT_CHANNEL` | Starting channel, used only if none is set in the gear menu | `your_channel_name` |
| `REVEAL_EVERY_SEC` | Starting seconds between letter reveals (the gear menu can change it later) | `40` |
| `PAUSE_BETWEEN_WORDS_SEC` | How long the answer stays up after a win | `8` |
| `LEADERBOARD_SIZE` | How many names the leaderboard shows | `3` |
| `LEADERBOARD_SIZE_FIT` | How many names show in the Fit spot layout | `10` |
| `IGNORE_USERS` | Bot accounts that can never win, in lowercase, in quotes, separated by commas | common bots |
| `WORDS_SHEET_URL` | Your Google Sheet link ([Step 3](#step-3-set-up-your-word-list-optional)) | empty |
| `SHEET_CHECK_EVERY_SEC` | How often the sheet is checked for changes | `60` |
| `COLLAB_CODE` | A collab code to use if none is set in the gear menu | empty |
| `COLLAB_ROUND_SEC` | Seconds each word lasts in collab mode | `300` |
| `COLLAB_REVEAL_SEC` | Seconds between letter reveals in collab mode | `40` |
| `FIREBOT_PRESET_LIST_ID` | Your Firebot preset list ID ([Firebot](#firebot)) | empty |
| `STREAMERBOT_ACTION_NAME` | Your Streamer.bot action's name ([Streamer.bot](#streamerbot)) | empty |
| `STREAMERBOT_WS` | Streamer.bot WebSocket Server address | `ws://127.0.0.1:8080/` |
| `STREAMERBOT_PASSWORD` | Only if WebSocket authentication is on in Streamer.bot | empty |
| `MIXITUP_COMMAND_ID` | Your Mix It Up command ID ([Mix It Up](#mix-it-up)) | empty |

The game reads chat without logging in, so you never need to enter a password or token.

**Address options (advanced):** if you load the game from a web address instead of a Local file, you can add settings to the end of the address, such as `?channel=yourchannel&collab=bmb&layout=fit`. These override the gear menu. Local file sources can't use them, so use the gear menu there.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Says "Set your Twitch channel in the gear menu" | Open the gear menu, type your channel in **Twitch channel**, and click **Save and restart**. |
| Says "Can't join #name. Check the name in the gear menu." | Twitch didn't recognize the channel. Check the spelling in **Twitch channel** and click **Save and restart**. You can type `name`, `@name`, or paste your twitch.tv link. |
| Says "Twitch says: …" | Twitch refused to join that channel, for example because it doesn't exist. Check the name in the gear menu. |
| Stuck on "Connecting to #name…" | Check your internet connection, then refresh the source. After 15 seconds the overlay says if the channel name is the problem. |
| Correct guesses don't count | Make sure the guesser isn't in `IGNORE_USERS`. The word must appear as its own word in the message. |
| Changes to the file don't show | Properties > **Refresh cache of current page**. |
| Can't find the gear | Turn the source's visibility on, open **Interact**, and hover over the overlay's top-right corner. |
| Can't see the bottom of the gear menu | Scroll inside the menu while in Interact, or make the browser source taller. |
| Your sheet words aren't used | Check that the link is the **Publish to web** CSV link, not the normal sheet link. Wait a few minutes for Google to publish edits. |
| The gear menu says "last copy, sheet not reachable" | Google couldn't be reached; the game keeps using the last list it loaded and retries every 60 seconds. |
| Firebot effects never run | Firebot must be running. Check the preset ID has no extra spaces, then use **Send a test win to Firebot** in the gear menu. |
| Streamer.bot action never runs | Check the WebSocket Server is started and the action name matches exactly. If authentication is on, check `STREAMERBOT_PASSWORD`. |
| Mix It Up command never runs | Check the Developer API is connected on the Services page and the ID was copied in full. |
| Chat message works but currency doesn't | In the Currency settings, set **Limit** above 0. In the effect, check Amount is 1 and the right currency is picked. |
| A new word starts every time the source is shown again | Uncheck "Shutdown source when not visible" so the game keeps running while hidden. The leaderboard is saved either way. |
| Collab: the two streams show different words | Check that the Collab codes match exactly and the List check codes match. Both streamers need the same file version and the same `COLLAB_ROUND_SEC`. If only one computer's clock is far off, set it to update automatically in the system's date and time settings. |
| Collab: the winner is announced twice in chat | Both streamers' bots are posting. Keep the chat message in only one streamer's bot. |
| Collab: one overlay missed a win | It was refreshed or started partway through that word. It catches up at the next word. |
