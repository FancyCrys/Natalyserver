# Natalyserver

A little site for Nataly's final semester of sonography school, from Mohamed.

- **Scan game:** eight simulated ultrasound scans (thyroid, carotid, color Doppler, breast, scrotum, shoulder, Achilles, and a bonus), ending in a card and a "sonography report".
- **Countdown:** counts down to the last day of the semester, with a new note every day. Turns into a graduation celebration when it hits zero (preview with `#celebrate` at the end of the URL).
- **Study mode:** a practice set on vascular, small parts and MSK, plus **From my notes**, where Nataly uploads PowerPoint, Word, PDF, text or photos and the AI writes a quiz from them (`api/quiz.js`).
- **Scan reader:** Nataly uploads a photo or screenshot of an ultrasound and the AI gives an educational second look: structures, findings, differentials and next steps (`api/scan.js`). Study aid only.
- **AI checker:** paste text or upload a PDF or Word file and Claude reads it three ways, giving an AI score (0-100%), a verdict and the passages behind it (`api/essay.js`). Needs the Claude key. Settings were tested blind on 90 human-written essays and 45 AI essays; none of the human essays was flagged.
- **Humanizer:** paste AI-sounding text or upload a PDF or Word file, and Claude rewrites it to read naturally without changing what it says (`api/humanize.js`). Each paragraph gets four rewrites; exact checks on numbers, names, quotes, negations and words like "may" or "most", then a second Claude call that lists any fact or claim that changed. A rewrite is only used if it passes everything; otherwise the paragraph comes back as written. Shows what changed, and can send the result straight to the AI checker. Needs the Claude key.
- **Checklist:** exams and competencies to tick off.

The site opens with a lock screen (Nataly's inside-joke answer), and it has a link preview image and home-screen icons.

It's a static `index.html` plus one serverless function in `api/`. No build step. Progress is saved in the browser's local storage.

## Deploy on Vercel

1. Import this repository in Vercel.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy.

If the Vercel domain isn't `natalyserver.vercel.app`, update the `og:image` and `og:url` tags in `index.html` so link previews show the image.

## Turn on the AI quiz maker

The quiz maker and scan reader work with an OpenAI key (preferred if set) or a Claude key.

1. In Vercel, open the project → **Settings → Environment Variables**.
2. Add `OPENAI_API_KEY` with your OpenAI key (or `ANTHROPIC_API_KEY` for Claude), for all environments.
3. Redeploy (Deployments → ⋯ → Redeploy) so the functions pick it up.

Optional: `OPENAI_MODEL` picks a specific OpenAI model. By default it tries `gpt-5.4-mini`, then `gpt-5-mini`, then `gpt-4.1-mini`, using the first one your account can access. `CLAUDE_MODEL` does the same for Claude (default `claude-sonnet-5-5`).

The humanizer uses Claude (`ANTHROPIC_API_KEY`) by default, or OpenAI (`OPENAI_API_KEY`) when picked from the "AI to use" box; the choice is remembered in the browser. On OpenAI it uses `gpt-6.2-astra` and falls back to `gpt-5.2`; set `HUMANIZE_OPENAI_MODEL` to change it. It uses `claude-fable-5-2` by default and falls back to `claude-opus-5-5`, then `claude-sonnet-5-5`; set `HUMANIZE_MODEL` to change it. `HUMANIZE_EFFORT` (default `low`) and `JUDGE_EFFORT` (default `medium`) set how long Claude thinks. With a voice sample, the sample is read once per document into a set of style rules, which costs one extra call for the whole run. With no sample, the rewrite follows built-in rules for plain prose. A sample pasted into the page is kept in that browser only. Each paragraph makes 6 to 8 calls, about $0.05 to $0.17 with the default model: four rewrites, a check of the best two for changed meaning and unnatural wording, and one fix-up round when the check finds something.

The AI checker always uses Claude (`ANTHROPIC_API_KEY`), even when an OpenAI key is set, because its score thresholds were tested on Claude. It uses `claude-opus-5-5` by default; set `ESSAY_MODEL` to change it. Each check makes 3 calls.
