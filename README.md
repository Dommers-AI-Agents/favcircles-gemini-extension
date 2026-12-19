# FavCircles for Gemini CLI

Use [FavCircles](https://favcircles.com) from [Gemini CLI](https://geminicli.com): save
favorite places into circles, see what the people you know recommend, check your privacy,
import your Google Maps / Mapstr / Swarm history, and run your store if you own one.

## Install

```bash
gemini extensions install https://github.com/Dommers-AI-Agents/favcircles-gemini-extension
```

Then start `gemini` and ask something like *"What circles do I have on FavCircles?"*.
The first call opens your browser to sign in to FavCircles (or create a free account).
To sign in again later, run `/mcp auth favcircles` inside Gemini CLI.

Sign-in needs a machine that can open a browser (it won't complete over plain SSH or in a
headless container).

## Try

- "What is FavCircles?" (works before you sign in)
- "Save Amélie's French Bakery in Charlotte to a circle called Coffee."
- "What do my friends recommend for tacos near Plaza Midwood?"
- "Which of my places are private?"
- "Import this Google Maps Takeout file into FavCircles." (attach the file)

FavCircles asks you before it deletes anything, notifies your connections, or posts to your
store's followers.

## What's inside

- `gemini-extension.json`: points Gemini CLI at the hosted FavCircles MCP server,
  `https://mcp.favcircles.com/mcp` (Streamable HTTP, OAuth with dynamic client registration).
- `GEMINI.md`: short context so Gemini uses the tools safely.

Nothing runs locally and no API key is needed.

## Update / remove

```bash
gemini extensions update favcircles
gemini extensions uninstall favcircles
```

## Links

- Connect guide: https://favcircles.com/connect-claude.html
- Privacy: https://favcircles.com/privacy.html
- Terms: https://favcircles.com/terms.html
- Support: wesley@favcircles.com
