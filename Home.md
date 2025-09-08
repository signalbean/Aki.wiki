# 🌸 Aki Wiki

This page summarizes the **essential info** you need to know about the Aki Discord bot.

## ✨ Core Features

### 🔍 Image Fetching
Aki provides several commands for fetching images from Danbooru:
* `/fetch` - Fetches a random image, with an optional filter for content rating.
* `/search` - Searches Danbooru for images based on a specific tag.
* `/post` - Fetches a specific image by its Danbooru post ID.
* `/waifu` - Fetches a random waifu image from a pre-defined list of tags.

### 🛠️ Custom Commands
You can create custom commands to quickly fetch images for your favorite tags:
* `/add` - Binds a tag to a custom command name (e.g., `/neko`).
* `/list` - Displays all custom commands created for your server.
* `/remove` - Deletes an existing custom command from your server.

### 📜 Context Menu Actions
Right-click on any bot-sent image message to access these quick actions:
* **Info** - Displays detailed post information, including artist, score, and favorites.
* **Tags** - Shows a categorized list of all tags for the image.
* **Save** - DMs the image file directly to you for easy saving.
* **Remove** - Deletes the bot message.

### 🛡️ Content Rating Control
Aki supports four content ratings:
* `General` (g)
* `Sensitive` (s)
* `Questionable` (q)
* `Explicit` (e)

SFW (Safe for Work) channels are restricted to `General` content only, while NSFW (Not Safe for Work) channels can access all ratings.

### ⚡ Autocomplete for Tags
The `/add` and `/search` commands feature autocomplete for tags, suggesting popular tags as you type to help you find what you're looking for. Remember to use underscores for spaces (e.g., `long_hair`).

---

## 🎮 Usage

### Slash Commands
* `/fetch [rating:q|s]`
* `/waifu [rating:q|s]`
* `/search [tag] [rating:q|s]`
* `/post [id]`
* `/add [name] [tag] [description]`
* `/remove [name]`
* `/list`
* `/help`

*Note:* If no `rating` is specified, the command will default to `General` in SFW channels and `Explicit` in NSFW channels.

### Examples
/fetch rating:Questionable
/search tag:cat_ears rating:Sensitive
/add name:catgirl tag:nekomimi description:Cute cat girls


---

## 🧯 Troubleshooting

* **Commands not showing up?**
    * Double-check that your `TOKEN` and `CLIENT_ID` are configured correctly in the `.env` file.
    * If you're deploying globally, commands can take a few minutes to an hour to appear.
    * For faster testing, use the `GUILD_ID` environment variable and the `npm run deploy:guild` command.

* **Runtime errors?**
    * Check your `dist/` folder and `tsconfig.json` to ensure the project is built correctly. The `paths` alias resolution may require a bundler like `tsup` or `esbuild`.

* **NSFW gating issues?**
    * If you're trying to view a `Sensitive`, `Questionable`, or `Explicit` image, make sure you are in a channel that is marked as NSFW on Discord.
    * Some tags are automatically filtered out, and a message will be displayed if you try to use them.

---