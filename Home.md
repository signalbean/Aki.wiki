# 🌸 Aki Wiki - lol

This page summarizes only the **essential info** you need when setting up with Aki.

---

## ✨ Core Features

### 🔍 Image Fetching

* `/fetch` — random images (search + rating filters supported)
* `/waifu` — quick waifu without tags
* Fetch by **post ID** when you want something specific

### 🛠️ Custom Commands

* `/add` — bind a tag to a shortcut
* `/list` — view all server shortcuts
* `/remove` — delete a shortcut

### 📜 Context Menu Actions

* **Image Info** — show artist, score, tags
* **Show Tags** — full tag dump
* **Save Image** — DM the image to yourself
* **Remove Message** — delete bot messages fast

### 🛡️ Content Rating Control

* Ratings: `General`, `Sensitive`, `Questionable`, `Explicit`
* SFW channels → `General` only
* NSFW channels → all ratings allowed

### ⚡ Autocomplete for Tags

* Suggests tags as you type
* Remember: spaces → underscores (e.g. `long_hair`)

---

## 🎮 Usage

### Slash Commands

```
/fetch [search] [rating]
/waifu
/add [name] [tag]
/list
/remove [name]
/help
```

* `search` = single tag
* `rating` = `general`, `sensitive`, `questionable`, `explicit`
* Defaults: SFW → `general`, NSFW → `explicit`

### Examples

```
/fetch search:1girl rating:Sensitive
/fetch search:cat_ears
/add name:catgirls tag:nekomimi
```

---

## 🧯 Troubleshooting

* **Commands not showing up** → Check `TOKEN`, `CLIENT_ID`, and `GUILD_ID` (if used). Wait for global propagation.
* **Runtime errors** → Inspect `dist/` imports & alias setup.
* **NSFW gating issues** → Verify channel NSFW flag + rating args.

---
