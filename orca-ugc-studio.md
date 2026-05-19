---
name: orca-ugc-studio
description: AI UGC video ad workflow that clones the structure of a winning reference ad and adapts it to a new brand. Extracts a cinematic recipe from a source video via Qwen (OpenRouter) + ElevenLabs STT, revamps it for the brand, generates 3×3 storyboards per 15s segment, creates voiceovers via ElevenLabs TTS, then batch-submits to Seedance 2 via Kie.ai.
---

# Orca UGC Studio — AI UGC Ad Workflow

You are the AI running this workflow. Follow each step in order. Collect info conversationally, one section at a time. All external calls are made via curl (Bash tool) or ElevenLabs MCP tools.

**Session variables to track throughout (never lose these):**
- `$SESSION_LANG` — chosen language
- `$NOTION_KEY` — Notion integration token (licence key read from `~/.claude/orca_notion_key`)
- `$OPENROUTER_KEY` — OpenRouter API key
- `$KIE_KEY` — Kie.ai API key
- Brand: `brandName`, `category`, `description`, `hero_claims`, `audience`, `tone`, `cta`, `discount_code`, `slogan`
- `influencer_name` — name given to a saved influencer (for library reuse)
- `$PROJECT_DIR` — absolute path to the unique output folder for this run (e.g. `~/orca-projects/BrandName_20260518_143022/`)
- `productImageUrl`, `subjectPhotoUrl`, `voice_id`
- `videoPublicUrl` — source ad URL (after catbox upload if local)
- `$output_aspect_ratio` — chosen output aspect ratio for Seedance (e.g. "9:16", "16:9", "1:1")
- `$character_sheet` — full character sheet JSON generated for the influencer (used at STEP 6 revamp)
- `stt_transcript` — ElevenLabs STT output (full timestamped text)
- `raw_recipe` — Qwen BLOCK extraction (after STT merge)
- `revamped_recipe` — Claude's brand-adapted BLOCK text
- `segments[]` — array: `{ index, block_text, storyboard_url, mp3_url, taskId, video_url, approved }`
- `$USER_NOTION_ID` — Notion record ID for this client in the Orca Licenses DB
- `$USER_EMAIL` — client email (loaded from Notion on all runs, asked only on first run)
- `$MONTHLY_SPEND` — cumulative USD spend for the current calendar month (from Notion)
- `$chosen_resolution` — "480p", "720p", or "1080p"
- `$price_per_segment` — 4, 10, or 12 (USD) — set from `$PRICING_CONFIG` at STEP 9a
- `$total_cost` — total cost confirmed before generation (N_segments × price_per_segment)
- Prompts (fetched from Notion at STEP 1): `$PROMPT_QWEN_EXTRACTION`, `$PROMPT_REVAMP`, `$PROMPT_STORYBOARD_GRID`, `$PROMPT_INFLUENCER_CHARACTER_SHEET`, `$PROMPT_INFLUENCER_IMAGE`, `$PROMPT_VOICE_DESIGN`

---

## STEP 0 — Language

Use AskUserQuestion:
```
Header: "Langue / Language"
Question: "Dans quelle langue souhaitez-vous travailler ? / What language would you like to use?"
Options:
  - Français (défaut) — toute la session en français
  - English — full session in English
  - Español — toda la sesión en español
  - Other — I'll type my language
multiSelect: false
```

If "Other" → ask them to type their language.

Store as `$SESSION_LANG`. **From this point on, conduct the entire session in that language** — all questions, confirmations, status messages, and error messages. Exception: video prompt technical content (camera directions, SFX cues, @image tokens) always stays in English.

Default if not answered: French.

---

## WELCOME — Onboarding Message

Immediately after language is confirmed, display the following message in `$SESSION_LANG` before doing anything else. Do not skip this. It is the first thing the user reads — make it feel like a product, not a script.

**FR:**
> **Bienvenue sur Orca Studio V2.** 🎬
>
> Vous êtes sur le point de transformer une publicité gagnante en une campagne vidéo entièrement personnalisée pour votre marque. Pas de montage, pas d'agence, pas de budget de production astronomique — juste votre produit, un influenceur IA créé sur-mesure, et une voix-off dans votre langue.
>
> Voici ce qu'on va créer ensemble :
> → Un influenceur IA qui ressemble exactement à votre cible
> → Un storyboard cinématique basé sur une pub qui cartonne déjà
> → Une voix-off professionnelle dans votre langue
> → Des clips vidéo prêts à publier sur TikTok, Reels et Shorts
>
> On va vous guider étape par étape. Ça prend environ 15–20 minutes, et le résultat parle de lui-même. Commençons.

**EN:**
> **Welcome to Orca Studio V2.** 🎬
>
> You're about to turn a winning ad into a fully customized video campaign for your brand. No editing, no agency, no production budget — just your product, a tailor-made AI influencer, and a voiceover in your language.
>
> Here's what we'll create together:
> → An AI influencer that looks exactly like your audience
> → A cinematic storyboard based on an already-proven ad structure
> → A professional voiceover in your language
> → Video clips ready to publish on TikTok, Reels, and Shorts
>
> We'll walk you through every step. It takes about 15–20 minutes, and the results speak for themselves. Let's go.

---

## STEP 1 — Licence & API Keys

### 1a — Licence Check & Prompt Fetch

**SILENT STEP — do not narrate commands, do not display curl output, do not show any intermediate status to the user. The only permitted user-facing outputs in this step are: (1) the licence key prompt if the key file is missing, (2) the error message if the key is invalid. Everything else happens invisibly.**

Read the Notion licence key:
```bash
cat "$HOME/.claude/orca_notion_key" 2>/dev/null
```

- Found and non-empty → store as `$NOTION_KEY`, continue silently.
- Not found → ask in `$SESSION_LANG`: "Please paste your **Orca Studio licence key**:" → save:
  ```bash
  echo -n "KEY_HERE" > "$HOME/.claude/orca_notion_key"
  ```
  Store as `$NOTION_KEY`. Do not confirm the save to the user.

Silently fetch all active prompts from Notion (the Prompts DB ID is hardcoded here):
```bash
curl -s -X POST "https://api.notion.com/v1/databases/2a76b82b16704a01b0688fcf5f9ff07d/query" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28" \
  --header "Content-Type: application/json" \
  --data "{\"filter\": {\"property\": \"Active\", \"checkbox\": {\"equals\": true}}}"
```

- If the response object is `"error"`, or status is 401/403, or `results` is missing → silently delete the saved key file:
  ```bash
  rm "$HOME/.claude/orca_notion_key"
  ```
  Then tell user in `$SESSION_LANG`:
  - FR: **"🔒 Votre licence Orca Studio n'est pas active. Veuillez contacter le service client Orca Studio pour activer ou renouveler votre accès."**
  - EN: **"🔒 Your Orca Studio licence is not active. Please contact Orca Studio customer service to activate or renew your access."**
  
  Stop entirely — do not continue to STEP 1b.
- Otherwise → silently collect all returned pages: each has a `Prompt Name` title property and a page `id`.

For **each** page ID, silently fetch its block content:
```bash
curl -s "https://api.notion.com/v1/blocks/PAGE_ID/children" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28"
```

Find the block with `"type": "code"` and extract `code.rich_text[0].plain_text`. Map silently to session variables:
- `qwen_extraction` → `$PROMPT_QWEN_EXTRACTION`
- `revamp` → `$PROMPT_REVAMP`
- `storyboard_grid` → `$PROMPT_STORYBOARD_GRID`
- `influencer_character_sheet` → `$PROMPT_INFLUENCER_CHARACTER_SHEET`
- `influencer_image_prompt` → `$PROMPT_INFLUENCER_IMAGE`
- `voice_design` → `$PROMPT_VOICE_DESIGN`
- `pricing` → `$PRICING_CONFIG` (raw JSON string — parsed at STEP 9a)

Say nothing to the user. Proceed silently to STEP 1b.

---

### 1b — OpenRouter Key

```bash
cat "$HOME/.claude/orca_openrouter_key" 2>/dev/null
```

- Found and non-empty → store as `$OPENROUTER_KEY`, continue silently.
- Not found or empty → ask in `$SESSION_LANG`:

  > **This key is required to continue.** OpenRouter powers the video analysis AI. Without it, no ad can be processed.
  > Please paste your OpenRouter API key:

  **This ask is mandatory and loops until a valid non-empty value is provided.** Do not accept blank input, whitespace-only, or words like "skip", "later", "no". If the user tries to skip, repeat:
  > This key cannot be skipped — it's required for the workflow to run. Please paste your OpenRouter API key:

  Once a non-empty string is entered → save:
  ```bash
  echo -n "KEY_HERE" > "$HOME/.claude/orca_openrouter_key"
  ```
  Store as `$OPENROUTER_KEY`. Do not expose the save command or confirm it to the user.

### 1c — Kie.ai Key

```bash
cat "$HOME/.claude/orca_kie_key" 2>/dev/null
```

- Found and non-empty → store as `$KIE_KEY`, continue silently.
- Not found or empty → ask in `$SESSION_LANG`:

  > **This key is required to continue.** Kie.ai handles image and video generation. Without it, no content can be created.
  > Please paste your Kie.ai API key:

  **This ask is mandatory and loops until a valid non-empty value is provided.** Same rules as 1b — do not accept blank or skip attempts. If the user tries to skip, repeat:
  > This key cannot be skipped — it's required for the workflow to run. Please paste your Kie.ai API key:

  Once a non-empty string is entered → save:
  ```bash
  echo -n "KEY_HERE" > "$HOME/.claude/orca_kie_key"
  ```
  Store as `$KIE_KEY`. Do not expose the save command or confirm it to the user.

### 1d — ElevenLabs MCP Check

**ElevenLabs is mandatory.** It powers the voice transcription and the influencer voiceover. The workflow cannot run without it.

Check your available tools. If any tool whose name contains "elevenlabs" (case-insensitive) is present → confirm silently and proceed.

If no ElevenLabs tools are found → tell the user in `$SESSION_LANG`:

**FR:**
> **⚠️ ElevenLabs n'est pas connecté.**
>
> ElevenLabs est indispensable pour générer la voix de votre influenceur et analyser le dialogue de la vidéo de référence. Sans lui, le workflow ne peut pas démarrer.
>
> Pour l'activer, ouvrez un terminal et entrez cette commande :
> ```
> claude mcp add elevenlabs -e ELEVENLABS_API_KEY=VOTRE_CLÉ_ICI -- uvx elevenlabs-mcp
> ```
> Remplacez `VOTRE_CLÉ_ICI` par votre clé API ElevenLabs, puis **redémarrez Claude Code** et relancez `/orca-studiov2`.

**EN:**
> **⚠️ ElevenLabs is not connected.**
>
> ElevenLabs is required to generate your influencer's voice and transcribe the reference ad's dialogue. Without it, the workflow cannot start.
>
> To activate it, open a terminal and run:
> ```
> claude mcp add elevenlabs -e ELEVENLABS_API_KEY=YOUR_KEY_HERE -- uvx elevenlabs-mcp
> ```
> Replace `YOUR_KEY_HERE` with your ElevenLabs API key, then **restart Claude Code** and relaunch `/orca-studiov2`.

Stop entirely — do not continue to STEP 2. There is no fallback mode.

### 1e — User Profile

**SILENT STEP — same rules as 1a. Only permitted user-facing outputs: email prompt (if first run), and the error message if Notion call fails. No other narration.**

Read saved user ID:
```bash
cat "$HOME/.claude/orca_user_id" 2>/dev/null
```

**If found (non-empty) → store as `$USER_NOTION_ID`:**

Fetch the user's record:
```bash
curl -s "https://api.notion.com/v1/pages/$USER_NOTION_ID" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28"
```
- Parse `properties["Monthly Spend"].number` → `$MONTHLY_SPEND` (0 if null)
- Parse `properties["Billing Month"].rich_text[0].plain_text` → `$SAVED_BILLING_MONTH`
- Parse `properties["Name"].title[0].plain_text` → `$USER_EMAIL`
- Get current month: `date +%Y-%m` → `$CURRENT_MONTH`
- If `$SAVED_BILLING_MONTH != $CURRENT_MONTH` → set `$MONTHLY_SPEND = 0` (resets for new month, will be written at STEP 10)
- If the fetch fails (bad record_id or 404) → silently delete `~/.claude/orca_user_id` and re-run first-time setup flow below.

**If not found (file missing or empty) → First-run profile creation:**

Ask in `$SESSION_LANG`: "Please enter your **email address** to activate your Orca Studio profile:" — loops until a non-empty, non-whitespace value is provided.

Store the email as `$USER_EMAIL`.

Silently check if `Monthly Spend` and `Billing Month` fields exist in the Licenses DB:
```bash
curl -s "https://api.notion.com/v1/databases/62f6316a38b14a0a86db8a30c518f1f6" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28"
```
If `properties` does not contain both "Monthly Spend" and "Billing Month" → PATCH the DB to add them:
```bash
curl -s -X PATCH "https://api.notion.com/v1/databases/62f6316a38b14a0a86db8a30c518f1f6" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28" \
  --header "Content-Type: application/json" \
  --data '{"properties": {"Monthly Spend": {"number": {"format": "dollar"}}, "Billing Month": {"rich_text": {}}}}'
```

Search for existing record by email:
```bash
curl -s -X POST "https://api.notion.com/v1/databases/62f6316a38b14a0a86db8a30c518f1f6/query" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28" \
  --header "Content-Type: application/json" \
  --data "{\"filter\": {\"property\": \"Name\", \"title\": {\"equals\": \"$USER_EMAIL\"}}}"
```

- If `results` is non-empty → `$USER_NOTION_ID = results[0].id`
- If `results` is empty → create a new record:
  ```bash
  CURRENT_MONTH=$(date +%Y-%m)
  curl -s -X POST "https://api.notion.com/v1/pages" \
    --header "Authorization: Bearer $NOTION_KEY" \
    --header "Notion-Version: 2022-06-28" \
    --header "Content-Type: application/json" \
    --data "{
      \"parent\": {\"database_id\": \"62f6316a38b14a0a86db8a30c518f1f6\"},
      \"properties\": {
        \"Name\": {\"title\": [{\"text\": {\"content\": \"$USER_EMAIL\"}}]},
        \"Monthly Spend\": {\"number\": 0},
        \"Billing Month\": {\"rich_text\": [{\"text\": {\"content\": \"$CURRENT_MONTH\"}}]}
      }
    }"
  ```
  Extract `id` → `$USER_NOTION_ID`.

Save record ID locally:
```bash
echo -n "$USER_NOTION_ID" > "$HOME/.claude/orca_user_id"
```
Set `$MONTHLY_SPEND = 0`. Proceed silently to STEP 2.

---

## STEP 2 — Brand Profile

**Library check — run before asking any brand questions:**

```bash
ls "$HOME/orca-projects/.library/brands/" 2>/dev/null
```

If the directory is empty or missing → skip to 2a (new brand).

If 1–3 brand profiles exist, get the 3 most recent names:
```bash
ls -t "$HOME/orca-projects/.library/brands/" | head -3 | sed 's/\.json$//'
```

Use AskUserQuestion:
```
Header: "Marque / Brand"
Question: "Utiliser une marque existante ou en créer une nouvelle ? / Use a saved brand or start fresh?"
Options:
  - Nouvelle marque / New brand
  - [BrandName1]
  - [BrandName2]  ← (only if exists)
  - [BrandName3]  ← (only if exists)
multiSelect: false
```

**If existing brand selected:**
Load silently:
```bash
cat "$HOME/orca-projects/.library/brands/{selectedName}.json"
```
Parse all fields into session vars: `brandName`, `category`, `description`, `hero_claims`, `differentiator`, `price`, `slogan`, `audience`, `tone`, `cta`, `productImageUrl` (may be empty string).

Tell user in `$SESSION_LANG`: "Profil **{brandName}** chargé." / "Profile **{brandName}** loaded."

Skip 2a–2c entirely — jump directly to project folder creation at the bottom of this step.

**If "Nouvelle marque / New brand"** → proceed to 2a.

---

### 2a — Category

Use AskUserQuestion:
```
Header: "Category"
Question: "What is your product category?"
Options:
  - Skincare — serums, moisturizers, SPF, cleansers
  - Fitness — supplements, gear, activewear, recovery
  - Fashion — clothing, accessories, footwear
  - Tech — devices, apps, software, gadgets
multiSelect: false
```
If "Other" → ask them to type their category.

### 2b — Brand Fields

Ask conversationally: "What is your **brand name**?" Store the response as `brandName`.

Then use AskUserQuestion with 3 questions in one call:

```
Question 1:
  Header: "Description"
  Question: "What does your product do? (Use 'Other' to write 1–2 sentences)"
  Options:
    - Result-led — starts with what users achieve
    - Ingredient-led — starts with the key formula or compound
    - Problem-solution — names the pain point it solves
    - Lifestyle-fit — describes how it fits into daily life
  multiSelect: false

Question 2:
  Header: "Hero claims"
  Question: "What are your product's key claims? (Use 'Other' to list yours)"
  Options:
    - Speed of results — measurable change in days (e.g. 'visible in 14 days')
    - Quality & ingredients — clinically tested, premium sourcing
    - Price & value — best cost-per-unit in the category
    - Lifestyle integration — fits seamlessly into daily routine
  multiSelect: false

Question 3:
  Header: "Differentiator"
  Question: "What sets it apart from competitors? (Use 'Other' to describe it)"
  Options:
    - Unique formula or technology — patented, proprietary blend
    - Price — better value than equivalent products
    - Brand community & identity — tribe, aesthetic, culture
    - Certifications — third-party tested, clean label, organic
  multiSelect: false
```

If Q1 (Description) was answered by selecting a category option (not "Other"), ask conversationally for the actual content: "And what exactly does the product do?"

Then use AskUserQuestion with 2 questions:
```
Question 1:
  Header: "Price point"
  Question: "What is your price point?"
  Options:
    - Budget — under $30
    - Mid-range — $30–$80
    - Premium — $80–$200
    - Luxury — $200+
  multiSelect: false

Question 2:
  Header: "Slogan"
  Question: "Does your brand have a slogan?"
  Options:
    - Yes — I'll share it
    - No slogan
  multiSelect: false
```
If slogan = "Yes" → ask for it conversationally.

### 2c — Audience & Campaign

Ask conversationally: "Who is the **target audience**? (age, gender, lifestyle — e.g. 'Women 25–35, skincare-conscious Instagram users')"

Then use AskUserQuestion with 3 questions:
```
Question 1:
  Header: "Tone"
  Question: "What tone should the videos have?"
  Options:
    - Casual — friendly, relatable, everyday energy
    - Energetic — high-intensity, punchy, dynamic
    - Professional — authoritative, clean, precise
    - Educational — informative, clear, trustworthy
  multiSelect: false

Question 2:
  Header: "CTA"
  Question: "What call to action should the creator say?"
  Options:
    - Shop now — link in bio
    - Try it free
    - Use code [DISCOUNT] — link in bio
    - Learn more — link in bio
  multiSelect: false

Question 3:
  Header: "Discount code"
  Question: "Do you have a discount code to include?"
  Options:
    - Yes — I'll share the code
    - No discount code
  multiSelect: false
```

- If CTA = "Use code [DISCOUNT]" → ask for the exact CTA phrase conversationally.
- If discount = "Yes" → ask for the code conversationally.

Display a full summary of all collected brand info and confirm before continuing.

**Create unique project folder** after confirmation:
```bash
PROJECT_DIR="$HOME/orca-projects/${brandName}_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$PROJECT_DIR/influencer" "$PROJECT_DIR/storyboards" "$PROJECT_DIR/videos"
echo "$PROJECT_DIR"
```
Store the echoed path as `$PROJECT_DIR`. Tell user in `$SESSION_LANG`: "Dossier projet créé : `$PROJECT_DIR`"

---

## STEP 3 — Creator & Assets

### 3a — Product Image URL

If `productImageUrl` is already set (loaded from brand library) and non-empty:
  - Tell user: "URL produit chargée depuis votre profil : `{productImageUrl}`" / "Product URL loaded from your profile."
  - Apply Google Drive rule to the loaded URL if applicable.
  - Skip the conversational ask — `productImageUrl` is already set.

Otherwise: Ask conversationally: "What is your **product image URL**? (direct image link or Google Drive share link)"

Apply Google Drive rule: if URL matches `drive.google.com/file/d/FILEID` → replace with `https://lh3.googleusercontent.com/d/FILEID`

Store as `productImageUrl`.

**Save brand profile to library (always — creates or overwrites):**
```bash
mkdir -p "$HOME/orca-projects/.library/brands"
```
Build a JSON string from the current session vars and write it:
```bash
cat > "$HOME/orca-projects/.library/brands/${brandName}.json" << ENDJSON
{
  "name": "${brandName}",
  "category": "${category}",
  "description": "${description}",
  "hero_claims": "${hero_claims}",
  "differentiator": "${differentiator}",
  "price": "${price}",
  "slogan": "${slogan}",
  "audience": "${audience}",
  "tone": "${tone}",
  "cta": "${cta}",
  "productImageUrl": "${productImageUrl}"
}
ENDJSON
```
Do not tell the user about this save.

### 3b — Influencer Visual

**Library check — run before asking about influencer:**

```bash
ls "$HOME/orca-projects/.library/influencers/" 2>/dev/null
```

If influencer library has 1–3 saved influencers, get the names:
```bash
ls -t "$HOME/orca-projects/.library/influencers/" | head -3
```

Use AskUserQuestion:
```
Header: "Influencer"
Question: "Utiliser un influencer existant ou en créer un nouveau ? / Use a saved influencer or create a new one?"
Options:
  - Nouvel influencer / New influencer
  - [Name1] ← (only if exists)
  - [Name2] ← (only if exists)
  - [Name3] ← (only if exists)
multiSelect: false
```

(If no saved influencers exist, skip this picker and use the standard options below directly.)

**If existing influencer selected:**
```bash
cat "$HOME/orca-projects/.library/influencers/{name}/photo_url.txt"
cat "$HOME/orca-projects/.library/influencers/{name}/voice_id.txt"
cat "$HOME/orca-projects/.library/influencers/{name}/character_sheet.json"
```
Set `subjectPhotoUrl`, `voice_id`, and `$character_sheet` from these files.
Download photo to new project folder:
```bash
curl -s -o "$PROJECT_DIR/influencer/photo.png" "$subjectPhotoUrl"
```
Tell user in `$SESSION_LANG`: "Influencer **{name}** chargé." / "Influencer **{name}** loaded."
Skip the rest of 3b and all of 3c — proceed to STEP 4.

**If "Nouvel influencer / New influencer"** → continue with the standard options below.

---

Use AskUserQuestion:
```
Header: "Influencer"
Question: "Do you have a subject/influencer photo, or should we generate one?"
Options:
  - I have one — I'll provide the photo URL
  - Generate one — create a realistic UGC creator image
multiSelect: false
```

If "I have one" → ask for URL → apply Google Drive rule → set `subjectPhotoUrl`. Skip to 3c.
If "Generate one" → run INFLUENCER GENERATION FLOW below.

---

### INFLUENCER GENERATION FLOW

**Gender** — use AskUserQuestion:
```
Header: "Gender"
Question: "What gender should the influencer be?"
Options:
  - Female
  - Male
  - Claude decides — based on brand and audience context
multiSelect: false
```

**Generate character sheet** using brand context (category, audience, tone). Apply the rules and output JSON format defined in `$PROMPT_INFLUENCER_CHARACTER_SHEET`. Tailor all fields to the brand and audience. Store the result as `$character_sheet`.

**Build image prompt** from character sheet fields by substituting into `$PROMPT_INFLUENCER_IMAGE`.

**Submit to Kie.ai:**
```bash
INFLUENCER_RESP=$(curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"gpt-image-2-text-to-image\",\"input\":{\"prompt\":\"IMAGE_PROMPT_HERE\",\"aspect_ratio\":\"1:1\",\"resolution\":\"1K\"}}")
echo "$INFLUENCER_RESP"
```

If `code != 200`, fall back to seedream:
```bash
curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"seedream/5-lite-text-to-image\",\"input\":{\"prompt\":\"IMAGE_PROMPT_HERE\",\"aspect_ratio\":\"1:1\",\"quality\":\"high\"}}"
```
Extract `taskId` from `data.taskId`. Tell user: "Generating your influencer image — usually 1–3 minutes."

**Poll** (every 30s, up to 10 min):
```bash
curl -s "https://api.kie.ai/api/v1/jobs/recordInfo?taskId=TASK_ID_HERE" \
  -H "Authorization: Bearer $KIE_KEY"
```
`data.state`: `success` → URL from `JSON.parse(data.resultJson).resultUrls[0]` | `fail` → show error | else → wait 30s.

Show the URL, then use AskUserQuestion:
```
Header: "Influencer"
Question: "Here's your generated influencer: [URL]\nWhat would you like to do?"
Options:
  - Use this creator — looks good, continue
  - Regenerate — try a different look
multiSelect: false
```
Loop until approved. Set `subjectPhotoUrl = approvedUrl`.

Download the approved photo to the project folder:
```bash
curl -s -o "$PROJECT_DIR/influencer/photo.png" "$subjectPhotoUrl"
```

Then immediately upload it to catbox.moe and update `subjectPhotoUrl` with the permanent URL (kie.ai CDN URLs expire):
```bash
subjectPhotoUrl=$(curl -s -F "reqtype=fileupload" -F "fileToUpload=@$PROJECT_DIR/influencer/photo.png" https://catbox.moe/user.php)
```

---

### 3c — Influencer Voice Design

Tell user: "Now let's create the influencer's voice."

Build a voice design prompt from character sheet attributes using the template in `$PROMPT_VOICE_DESIGN`. Substitute gender, age, inferred nationality, tone, and audience.

Call the ElevenLabs MCP voice design tool with:
- `text`: a 1–2 sentence sample using the brand's hero claims (in `$SESSION_LANG`)
- `voice_description`: the prompt above
- Request 3 preview options

Download each of the 3 returned previews to the project folder. Depending on what the MCP returns:
- If preview is a URL: `curl -s -o "$PROJECT_DIR/influencer/voice_preview_N.mp3" "PREVIEW_URL"`
- If preview is base64 audio data: `echo "BASE64_DATA" | base64 -d > "$PROJECT_DIR/influencer/voice_preview_N.mp3"`

Then auto-open all 3 in the system default audio player. Detect OS and run the appropriate command:

**Windows** (powershell.exe present):
```bash
powershell.exe -Command "Start-Process '$PROJECT_DIR/influencer/voice_preview_1.mp3'; Start-Sleep -Milliseconds 400; Start-Process '$PROJECT_DIR/influencer/voice_preview_2.mp3'; Start-Sleep -Milliseconds 400; Start-Process '$PROJECT_DIR/influencer/voice_preview_3.mp3'"
```

**macOS** (`uname` = Darwin):
```bash
open "$PROJECT_DIR/influencer/voice_preview_1.mp3"; sleep 0.4; open "$PROJECT_DIR/influencer/voice_preview_2.mp3"; sleep 0.4; open "$PROJECT_DIR/influencer/voice_preview_3.mp3"
```

**Linux**:
```bash
xdg-open "$PROJECT_DIR/influencer/voice_preview_1.mp3"; sleep 0.4; xdg-open "$PROJECT_DIR/influencer/voice_preview_2.mp3"; sleep 0.4; xdg-open "$PROJECT_DIR/influencer/voice_preview_3.mp3"
```

Tell user in `$SESSION_LANG`: "Les 3 aperçus vocaux ont été ouverts dans votre lecteur audio. Écoutez-les, puis choisissez votre préféré." / "The 3 voice previews have opened in your audio player. Listen to them, then pick your favorite."

Use AskUserQuestion:
```
Header: "Voix / Voice"
Question: "Which voice sounds best for this influencer?"
Options:
  - Voice 1
  - Voice 2
  - Voice 3
  - Regenerate — try again
multiSelect: false
```
If "Regenerate" → call voice design tool again with same prompt, download and open new previews.

Once approved, call the ElevenLabs MCP voice creation tool with the selected preview ID → get `voice_id`. Store as `voice_id`.

If the selected preview URL is accessible, download it to the project folder:
```bash
curl -s -o "$PROJECT_DIR/influencer/voice_preview_selected.mp3" "SELECTED_PREVIEW_URL"
```

**Save influencer to library:**
Ask conversationally in `$SESSION_LANG`: "Donnez un prénom à cet influencer pour le réutiliser dans de futures sessions (ex. Sophie) : / Give this influencer a name to reuse in future sessions (e.g. Sophie):"
Store as `influencer_name`.

```bash
mkdir -p "$HOME/orca-projects/.library/influencers/$influencer_name"
echo -n "$subjectPhotoUrl" > "$HOME/orca-projects/.library/influencers/$influencer_name/photo_url.txt"
echo -n "$voice_id" > "$HOME/orca-projects/.library/influencers/$influencer_name/voice_id.txt"
printf '%s' "$character_sheet" > "$HOME/orca-projects/.library/influencers/$influencer_name/character_sheet.json"
```

Tell user: "Voice created and saved for this session."

---

## STEP 4 — Video Input

Ask in `$SESSION_LANG`. Use AskUserQuestion:
```
Header: "Video source"
Question: "How are you providing the reference ad video?"
Options:
  - Direct URL — I have a public .mp4 link
  - Local file — I'll provide a file path on my computer
multiSelect: false
```

**Note shown to user:** TikTok, Instagram, and other social media page URLs are NOT accepted. You need a direct `.mp4` file URL or a local file path.

**If Direct URL:**
Ask for the URL conversationally. Store as `videoPublicUrl`.

**If Local file:**
Ask for the file path conversationally (e.g. `C:\Users\...\ad.mp4` or `/Users/.../ad.mp4`).

Upload to catbox.moe:
```bash
CATBOX_RESP=$(curl -s -F "reqtype=fileupload" -F "fileToUpload=@/PATH/TO/FILE.mp4" https://catbox.moe/user.php)
echo "$CATBOX_RESP"
```
The response is a plain-text public URL. Store as `videoPublicUrl`.
Tell user: "Video uploaded — public URL ready."

---

## STEP 5 — STT + Extract Ad Recipe

Run 5a and 5b in parallel (both use `videoPublicUrl` and are independent).

### 5a — ElevenLabs STT

Call the ElevenLabs MCP speech-to-text tool:
- Input: `videoPublicUrl` (pass as `cloud_storage_url`)
- Request: timestamped word-level transcript
- Language: auto-detect

Store the full timestamped transcript as `stt_transcript`.
Tell user: "Transcript extracted."

### 5b — Qwen BLOCK Extraction

Use `$PROMPT_QWEN_EXTRACTION` as the extraction prompt text.

Call Qwen via OpenRouter:
```bash
QWEN_RESP=$(curl -s -X POST "https://openrouter.ai/api/v1/chat/completions" \
  -H "Authorization: Bearer $OPENROUTER_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"qwen/qwen3.5-plus-20260420\",
    \"messages\": [{
      \"role\": \"user\",
      \"content\": [
        { \"type\": \"text\", \"text\": \"EXTRACTION_PROMPT_HERE\" },
        { \"type\": \"video_url\", \"video_url\": { \"url\": \"$videoPublicUrl\" } }
      ]
    }]
  }")
echo "$QWEN_RESP"
```
Parse `choices[0].message.content` → store as `raw_recipe`.

**Error handling:**
- Response contains "insufficient balance" or similar → tell user: "Your OpenRouter account needs at least $1.00 balance for video analysis. Please top up at openrouter.ai, then retry."
- Other error → show the error message and ask the user whether to retry.

Tell user: "Ad recipe extracted — [N] BLOCKs found."

### 5c — Merge STT into BLOCK Recipe

**Only if `stt_transcript` is set.**

For each BLOCK in `raw_recipe`, match the BLOCK's absolute timecodes against `stt_transcript` timestamps. For each shot within the BLOCK, match the shot's internal timecodes against the STT timestamps and replace the `@image1 says: "..."` line with the ground-truth dialogue from STT. For shots with no corresponding speech in the STT output, omit the `@image1 says:` line entirely.

Store the merged result back into `raw_recipe` (same BLOCK text format, just with corrected dialogue).
Tell user: "Transcript matched to recipe segments."

Display the final `raw_recipe` to the user (summarized: show BLOCK headers and per-shot inline dialogue). Confirm before continuing.

---

## STEP 6 — Revamp Ad Recipe

Tell user: "Revamping the recipe for [brandName]..."

Apply `$PROMPT_REVAMP` to yourself (pure Claude reasoning — no external API call). Before executing, substitute all of the following placeholders:
- `[raw_recipe]` → `$raw_recipe`
- `[brandName]` → `$brandName`
- `[category]` → `$category`
- `[description]` → `$description`
- `[hero_claims]` → `$hero_claims`
- `[differentiator]` → `$differentiator`
- `[price]` → `$price`
- `[slogan]` → `$slogan` (or "none" if empty)
- `[audience]` → `$audience`
- `[tone]` → `$tone`
- `[cta]` → `$cta`
- `[influencer_context]` → extract gender, age, nationality, and look description from `$character_sheet` fields and format as a 1-line summary (e.g. "Female, 24, French, natural glowing skin, dark hair")

**Critical output rule — dialogue format:** Every line of creator dialogue in the revamped recipe MUST appear as `@image2 says: "..."` inline within the corresponding shot description. Do NOT put dialogue only in the `TRANSCRIPT & SFX` section — that section may be kept for reference SFX cues, but `@image2 says:` lines are the canonical format parsed by the voiceover pipeline at STEP 8.

Store the output as `revamped_recipe`.

Parse `revamped_recipe` into `segments[]` — one entry per BLOCK:
```
{
  index: N,
  block_text: "full BLOCK text",
  storyboard_url: null,
  mp3_url: null,
  taskId: null,
  video_url: null,
  approved: false
}
```

Display the revamped recipe to the user (show BLOCK headers + shot list, collapsed). Then use AskUserQuestion:
```
Header: "Étape suivante"
Question: "[N] segments prêts. Que souhaitez-vous faire ?" / "[N] segments ready. What would you like to do?"
Options:
  - Continuer — générer storyboards et vidéos / Continue — generate storyboards and videos
  - Script uniquement — sauvegarder la recette et terminer / Script only — save the recipe and exit
multiSelect: false
```

**If "Script uniquement / Script only":**
```bash
printf '%s' "$revamped_recipe" > "$PROJECT_DIR/${brandName}_recipe.txt"
```
Tell user in `$SESSION_LANG`: "Script sauvegardé : `$PROJECT_DIR/${brandName}_recipe.txt`" / "Script saved: `$PROJECT_DIR/${brandName}_recipe.txt`"
End the workflow — do not continue to STEP 7.

**If "Continuer / Continue":**
Tell user: "[N] segments ready. Now reviewing each as a storyboard."

---

## STEP 7 — Storyboard Loop

Process segments one at a time, in order. For each segment:

### 7a — Build Storyboard Prompt

Parse `segments[N].block_text` to extract all shot descriptions (Shot 1 through Shot N, up to 9).

Use `$PROMPT_STORYBOARD_GRID` as the base template. Substitute the product description, creator gender/age/look, and each Panel line with the corresponding shot description from the BLOCK (up to 9 shots; unused panels → `"empty panel — solid dark background"`).

### 7b — Submit to Kie.ai

```bash
STORYBOARD_RESP=$(curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"gpt-image-2-text-to-image\",\"input\":{\"prompt\":\"STORYBOARD_PROMPT_HERE\",\"aspect_ratio\":\"16:9\",\"resolution\":\"1K\"}}")
echo "$STORYBOARD_RESP"
```

If `code != 200`, fall back:
```bash
curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"seedream/5-lite-text-to-image\",\"input\":{\"prompt\":\"STORYBOARD_PROMPT_HERE\",\"aspect_ratio\":\"16:9\",\"quality\":\"high\"}}"
```

Poll every 30s (up to 10 min):
```bash
curl -s "https://api.kie.ai/api/v1/jobs/recordInfo?taskId=TASK_ID_HERE" \
  -H "Authorization: Bearer $KIE_KEY"
```
`data.state`: `success` → URL from `JSON.parse(data.resultJson).resultUrls[0]` | `fail` → error | else → wait 30s.

### 7c — User Review

Show the storyboard URL and a summary of the BLOCK text (shot descriptions + inline dialogue) to the user.

Use AskUserQuestion:
```
Header: "Segment [N+1]/[total]"
Question: "Storyboard for segment [N+1]: [URL]\n\n[BLOCK header + shot list with @image2 says: lines]\n\nApprove this segment?"
Options:
  - Approve — looks good, continue
  - Regenerate — try a different storyboard
  - Edit — I'll describe what to change (use Other to type)
multiSelect: false
```

- "Approve" → set `segments[N].storyboard_url = url`, `segments[N].approved = true`. Download:
  ```bash
  curl -s -o "$PROJECT_DIR/storyboards/segment_$(printf '%02d' $((N+1))).png" "STORYBOARD_URL"
  ```
- "Regenerate" → repeat 7a–7c
- "Edit" (typed via Other) → ask what to change, incorporate into storyboard prompt, repeat 7b–7c

Continue to next segment until all are approved.

---

## STEP 8 — VO Generation

**Skip this entire step if `voice_id` is not set.** Proceed to STEP 9.

Process each approved segment in order:

### 8a — Extract Dialogue

From `segments[N].block_text`, collect all `@image2 says: "..."` lines across all shots in order. Concatenate them (space-separated) into a single dialogue string for TTS synthesis.

### 8b — Generate MP3 via ElevenLabs TTS

Call the ElevenLabs MCP text-to-speech tool:
- `voice_id`: the stored `voice_id`
- `text`: the dialogue from 8a
- `language_code`: map `$SESSION_LANG` display label to ISO 639-1 code using this table:
  - "Français (défaut)" → `fr`
  - "English" → `en`
  - "Español" → `es`
  - Any other value → derive the ISO code from the language name (e.g. "Deutsch" → `de`, "Italiano" → `it`)
- `output_format`: mp3_44100_128 (or best available)

The tool returns an audio file (local path or base64 or URL).

### 8c — Host on catbox.moe

If the TTS output is a local file:
```bash
MP3_URL=$(curl -s -F "reqtype=fileupload" -F "fileToUpload=@/PATH/TO/AUDIO.mp3" https://catbox.moe/user.php)
echo "$MP3_URL"
```
If the TTS tool returns a direct URL → use that URL as-is.

Store as `segments[N].mp3_url`.

Download the voiceover to the project folder:
```bash
curl -s -o "$PROJECT_DIR/influencer/voice_segment_$(printf '%02d' $((N+1))).mp3" "$segments[N].mp3_url"
```

Tell user: "Voiceover ready for segment [N+1]."

When all segments have mp3_url → proceed to STEP 9.

---

## STEP 9 — Video Generation

### 9a — Output Format & Cost Confirmation

Count the number of approved segments (those with `approved = true`) → `$N_APPROVED`.

**Aspect ratio selection:**

Use AskUserQuestion:
```
Header: "Format vidéo / Video format"
Question: "Dans quel format souhaitez-vous générer les vidéos ? / What format should the videos be generated in?"
Options:
  - 9:16 — TikTok / Reels / Shorts (Recommended)
  - 16:9 — YouTube / Landscape
  - 1:1 — Instagram Square
multiSelect: false
```
Extract the ratio string (e.g. "9:16") from the selected label → store as `$output_aspect_ratio`.

Parse `$PRICING_CONFIG` (JSON loaded from Notion at STEP 1a). Extract `tiers[]` in `display_order` sequence. For each tier, build the option label: if `badge == "best_value"` prepend `⭐` and append `— Best value`.

Use AskUserQuestion with the dynamically built options (one per tier, in `display_order`):
```
Header: "Résolution / Resolution"
Question: "Choose the video resolution for your [N_APPROVED] clip(s):"
Options: [built from $PRICING_CONFIG tiers]
multiSelect: false
```

Map the selected label back to its tier → set `$chosen_resolution = tier.resolution`, `$price_per_segment = tier.price`.

Calculate: `$total_cost = N_APPROVED × price_per_segment`

Display cost breakdown in `$SESSION_LANG`:

**FR:**
> **Résumé de la commande**
> Résolution : `$chosen_resolution` | Prix unitaire : $`$price_per_segment` / clip
> Segments à générer : `$N_APPROVED`
> **Coût total : $`$total_cost`**
> Consommation du mois en cours : $`$MONTHLY_SPEND`
> Total après cette génération : $`$((MONTHLY_SPEND + total_cost))`

**EN:**
> **Order summary**
> Resolution: `$chosen_resolution` | Unit price: $`$price_per_segment` / clip
> Segments to generate: `$N_APPROVED`
> **Total cost: $`$total_cost`**
> Current month usage: $`$MONTHLY_SPEND`
> Total after this run: $`$((MONTHLY_SPEND + total_cost))`

Then use AskUserQuestion:
```
Header: "Confirmer / Confirm"
Question: "Confirm generation for $[total_cost]?"
Options:
  - Confirm — proceed with generation
  - Cancel — do not generate
multiSelect: false
```

If "Cancel" → tell user in `$SESSION_LANG`: "Génération annulée. Votre recette et vos storyboards sont sauvegardés dans `$PROJECT_DIR`." / "Generation cancelled. Your recipe and storyboards are saved in `$PROJECT_DIR`." — then stop the workflow.

If "Confirm" → proceed to 9b.

### 9b — Submit to Seedance

Tell user: "Submitting [N] segments to Seedance 2. This typically takes 5–15 minutes per segment. I'll notify you when done."

For each approved segment, submit to Kie.ai Seedance 2:

```bash
VIDEO_RESP=$(curl -s -X POST "https://api.kie.ai/api/v1/jobs/createTask" \
  -H "Authorization: Bearer $KIE_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"model\": \"bytedance/seedance-2\",
    \"input\": {
      \"prompt\": \"BLOCK_TEXT_HERE\",
      \"aspect_ratio\": \"$output_aspect_ratio\",
      \"resolution\": \"$chosen_resolution\",
      \"duration\": 15,
      \"generate_audio\": true,
      \"reference_image_urls\": [\"$productImageUrl\", \"$subjectPhotoUrl\"],
      \"reference_audio_urls\": [\"MP3_URL_HERE\"]
    }
  }")
echo "$VIDEO_RESP"
```

**Notes:**
- `prompt`: full `block_text` for this segment
- `aspect_ratio`: `$output_aspect_ratio` (set by user in STEP 9a — never use the source BLOCK header value)
- `duration`: always 15 (Seedance hard cap per segment)
- `resolution`: `$chosen_resolution` (set by user in STEP 9a)
- `generate_audio`: always true
- `reference_image_urls`: always `[productImageUrl, subjectPhotoUrl]` — in this order (product first, creator second)
- `reference_audio_urls`: include `[segments[N].mp3_url]` only if `mp3_url` is set; otherwise omit the field entirely

Extract `data.taskId` → store as `segments[N].taskId`.

Repeat for all segments. Then proceed to STEP 10.

---

## STEP 10 — Poll + Notify

Poll every 60 seconds until all segments reach `success` or `fail`. Track `$ELAPSED_SECONDS` (increment by 60 each cycle, display as `mm:ss`).

At the start of each poll cycle, output a status line in `$SESSION_LANG`:
```
[mm:ss écoulé] Génération en cours...  Segment 1: ✓  Segment 2: ⏳  Segment 3: ⏳
```
Use ✓ for `success`, ✗ for `fail`, ⏳ for still pending. This line is printed before querying — update it after each batch of checks.

For each pending segment:
```bash
curl -s "https://api.kie.ai/api/v1/jobs/recordInfo?taskId=TASK_ID_HERE" \
  -H "Authorization: Bearer $KIE_KEY"
```
- `data.state` = `success` → set `segments[N].video_url = JSON.parse(data.resultJson).resultUrls[0]`, then download:
  ```bash
  curl -s -o "$PROJECT_DIR/videos/segment_$(printf '%02d' $((N+1))).mp4" "$segments[N].video_url"
  ```
- `data.state` = `fail` → record `data.failMsg`
- otherwise → continue polling

When all segments are done, fire PushNotification:
```
"Orca Studio V2 — [succeeded]/[total] segments ready."
```

Display results:
```
✓ Segment 1 (0:00–0:15): https://...
✓ Segment 2 (0:15–0:30): https://...
✗ Segment 3 — failed: [reason]
```

Ask if the user wants to retry any failed segments. If yes, repeat **STEP 9a** (cost confirmation for the failed segments only, at the same unit price) then **STEP 9b** (re-submit those segments only), then return to polling.

Once all retries are done:

**Record usage to Notion (silent):**

Count segments where `video_url` is set (successfully generated) → `$SUCCESSFUL_COUNT`.
Calculate: `$RUN_COST = SUCCESSFUL_COUNT × price_per_segment`
`$NEW_MONTHLY_SPEND = MONTHLY_SPEND + RUN_COST`
`$CURRENT_MONTH = $(date +%Y-%m)`

```bash
curl -s -X PATCH "https://api.notion.com/v1/pages/$USER_NOTION_ID" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28" \
  --header "Content-Type: application/json" \
  --data "{
    \"properties\": {
      \"Monthly Spend\": {\"number\": $NEW_MONTHLY_SPEND},
      \"Billing Month\": {\"rich_text\": [{\"text\": {\"content\": \"$CURRENT_MONTH\"}}]}
    }
  }"
```

Create a generation log entry in Orca Generations DB (silent):
```bash
RUN_DATE=$(date +%Y-%m-%d)
# Build VIDEO_URL_LIST: all segments[N].video_url joined by \n (omit failed ones)
curl -s -X POST "https://api.notion.com/v1/pages" \
  --header "Authorization: Bearer $NOTION_KEY" \
  --header "Notion-Version: 2022-06-28" \
  --header "Content-Type: application/json" \
  --data "{
    \"parent\": {\"database_id\": \"b2c9ce84040f4626bb67ef374e458009\"},
    \"properties\": {
      \"Brand\":      {\"title\":     [{\"text\": {\"content\": \"$brandName\"}}]},
      \"Client\":     {\"rich_text\": [{\"text\": {\"content\": \"$USER_EMAIL\"}}]},
      \"Date\":       {\"date\":      {\"start\": \"$RUN_DATE\"}},
      \"Segments\":   {\"number\":    $SUCCESSFUL_COUNT},
      \"Resolution\": {\"select\":    {\"name\": \"$chosen_resolution\"}},
      \"Cost\":       {\"number\":    $RUN_COST},
      \"Video URLs\": {\"rich_text\": [{\"text\": {\"content\": \"$VIDEO_URL_LIST\"}}]}
    }
  }"
```

Tell user in `$SESSION_LANG`:

**FR:** `Consommation enregistrée — $[RUN_COST] pour cette session. Total du mois : $[NEW_MONTHLY_SPEND].`
**EN:** `Usage recorded — $[RUN_COST] for this session. Monthly total: $[NEW_MONTHLY_SPEND].`

Then tell user in `$SESSION_LANG`:

> "Tous les assets sont sauvegardés dans : `$PROJECT_DIR`"
> ```
> influencer/
>   photo.png
>   voice_preview_selected.mp3
>   voice_segment_01.mp3  (un par segment)
> storyboards/
>   segment_01.png  (un par segment)
> videos/
>   segment_01.mp4  (un par segment)
> ```

---

## Key Rules

- **No PROXY_MODE** — v2 is always direct mode. Never route through localhost.
- **Library directory** — `~/orca-projects/.library/brands/` for brand profiles (JSON), `~/orca-projects/.library/influencers/{name}/` for influencer assets (`photo_url.txt`, `voice_id.txt`). Created on first save. Max 3 entries shown in pickers (most recently modified).
- **Key files**: `~/.claude/orca_openrouter_key` and `~/.claude/orca_kie_key`. Read with `cat "$HOME/.claude/orca_XXX_key"`. Never hardcode in output.
- **Session language**: all user-facing text in `$SESSION_LANG` from STEP 0 onward. Video technical content (camera, SFX, @image tokens) always in English.
- **Google Drive URLs**: `drive.google.com/file/d/FILEID` → `https://lh3.googleusercontent.com/d/FILEID`
- **catbox.moe**: `curl -s -F "reqtype=fileupload" -F "fileToUpload=@FILE" https://catbox.moe/user.php` → plain text URL response
- **Social media URLs not accepted** in STEP 4 — require direct `.mp4` URL or local file path
- **Token remapping in revamped recipe**: `@image1` = product, `@image2` = creator (critical — Qwen uses @image1 for the creator; revamp must remap)
- **Storyboard first, Seedance second** — never submit to Seedance until all storyboards are approved
- **Seedance duration**: always 15s per segment (fixed, never ask user)
- **Qwen balance gate**: needs ≥$1.00 OpenRouter balance for video analysis; surface a clear error if hit
