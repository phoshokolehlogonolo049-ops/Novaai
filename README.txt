# NovaAI starter website

This is a mobile-friendly, single-page website prototype.

## Open it
1. Extract `novaai-starter.zip`.
2. Open `index.html` in a browser.
3. It works as a static demo without installing anything.

## Important: demo vs live AI
The buttons currently demonstrate the user interface. They do NOT call an AI model yet.
To make the tools genuinely AI-powered, connect a model through a secure server-side backend.
Never put a private AI API key in `index.html` or other browser-visible code.

## Free-first launch plan
1. Choose and check a final brand name and domain availability.
2. Publish the static site on a free static hosting tier (for example, a provider's free plan; check current limits and terms).
3. Add a small backend/serverless function for AI requests.
4. Store API keys as server-side environment variables.
5. Start with one AI tool and a usage limit; monitor any free-tier quotas.
6. Add accounts and paid plans only after testing demand. Since the founder is under 18, involve a parent/guardian for services or payment accounts that require an adult.

## Next build step
Connect AI Chat to a free-tier model provider using a backend. Then reuse that secure connection for the other tools.
