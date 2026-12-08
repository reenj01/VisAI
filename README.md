# Interpret — an AI interpretation map

Interpret turns a question into a visual map: **You asked → What's needed → Methods → Final output**. The full answer also appears in the side panel, with "Dig deeper" follow-ups and sources.

**Live site:** https://reenj01.github.io/interpret/

## How to use it

1. Open the live site.
2. In **Connect your AI**, pick a provider (Anthropic, OpenAI, or Gemini), paste your own API key, and click **Save key**.
3. Type a question in the box at the bottom and press **Map it**.
4. Drag the cards or the background to move around, and use **− / ⌂ / ＋** to zoom.
5. Use **Export map** to download the map as JSON, or **Save as PDF** / **Export .txt** for the answer.

No key? You can still try it. Without a key the page shows a preview map (not AI-generated).

## API keys

- Each visitor uses **their own** API key. No key is built into this site.
- Your key is saved only in **your browser** (session storage) and is cleared when you close the tab.
- It is sent only to the AI provider you choose, never to the site owner.

## Files

- `index.html`: the whole app (one file, no install, no build step).
- `.nojekyll`: tells GitHub Pages to serve the files as they are.
