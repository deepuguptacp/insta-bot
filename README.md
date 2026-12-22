# Instagram joke bot

News headlines -> jokes (Gemini) -> image card -> your approval on Telegram -> Instagram.

## Setup
1. Push this folder to a **public** GitHub repo (Instagram must be able to open the images).
2. Add these under Settings > Secrets and variables > Actions:
   `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `INSTAGRAM_TOKEN`.
3. Actions > Instagram bot > Run workflow > `check`. All four lines should say OK.
4. Run it again with `draft`. A draft arrives on Telegram with Post it / Rewrite / Skip.

## Settings (config.json)
| Setting | Meaning |
|---|---|
| `post_times` | When to send you a draft, 24-hour time, e.g. `["09:30", "13:00", "20:00"]` |
| `days` | Days to run |
| `late_limit_minutes` | Skip a slot if GitHub starts it later than this |
| `approval_wait_minutes` | How long to wait for your tap. No tap means no post |
| `handle`, `hashtags`, `language` | Text on the card and in the caption |
| `min_sources` | How many news outlets must carry a story |
| `blocked_words` | Stories containing these are ignored |
| `instagram_token_created` | Date you made the token (YYYY-MM-DD). You are reminded after 50 days |
| `instagram_user_id` | Your Instagram account ID, shown under the account in the Meta app's Instagram API setup |

The bot wakes every 30 minutes, so a draft arrives up to about 30 minutes after the set time,
or later when GitHub is busy. Put your own favourite jokes in `examples.txt`, one per line.

To pause it: Actions > Instagram bot > "..." > Disable workflow.
Never put a token in any file here. The repo and its logs are public.
