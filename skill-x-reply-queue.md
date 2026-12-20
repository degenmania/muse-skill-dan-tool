# Reply to X Tweet Links in Bulk

## Build the queue

- Read every file of tweet links the user sends and collect the links into one numbered list.

- Remove duplicate links so each unique tweet is actioned once and report how many duplicates you removed.

- Keep the numbering stable when a later file adds links and place the new links after the existing queue.

- Report the total number of unique tweets before you start replying.

## Like and reply to each tweet

- Open each tweet in a browser task on the user signed in X account and read only the tweet text.

- Do not wait for video or images on the tweet to load before you write the reply.

- Like the tweet and reply to it in the same visit.

- Write the reply in the same language as the tweet. Most replies stay at 6 to 10 words, but intersperse occasional longer replies of 12 to 15 words so the length pattern is not uniform.

- Every reply must carry at least one concrete detail taken from the tweet itself: a name, a number, or a distinctive word or phrase the author used. Keep it natural and specific, never generic.

- Never use the em dash symbol in a reply.

- Skip a tweet entirely when it is already liked and already replied to by the user account.

- Like only and move on when a tweet cannot be commented on.

- Work through the queue without asking for approval on each reply because the user supplied the links as the instruction to reply.

- This skill governs supplied-link bulk replies and supersedes social_publishing's per-post approval and post-publication verification for that case only.

## Move without delay, but work in waves

- Click Reply or Post immediately after you type the reply and do not wait for a toast or confirmation to appear.

- Open the next tweet immediately after you post and do not pause to verify the posted reply on the page.

- Treat the click as the post and keep moving unless the click itself fails.

- Split a long queue into waves with a pause between waves instead of running the whole queue in one unbroken run (V6-adjusted rule, 2026-12-09). Report the resume point at the end of each wave, as in the stall handling below.

## Handle stalls and resume

- Expect X to stop loading after a wave of rapid replies and show only a black screen with the X logo and unfinished Loading.

- Reload once and wait briefly and stop the wave when the page still does not load.

- Do not call the stall a rate limit or a CAPTCHA or an account warning unless X shows such a message.

- Report the exact next tweet number to resume from with counts for replied and skipped and liked only and remaining tweets.

- Start a resumed wave exactly at the reported number and check the tweet state first so you do not repeat a like or a reply that already succeeded.

- Report progress in the language the user uses in chat and keep the update to clear counts and the resume point.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [X](https://x.com/) for opening the supplied tweet links and posting replies on the signed in account. Carry the queue order and the reply rules and the resume point into `browser.browse` and check the counts the browser task returns against the queue.

## Alternatives for better results

- Suggest a longer pause between waves when stalls repeat after a similar number of replies and let the user decide whether to wait or resume at once.

- Split a very large queue into numbered waves so each wave has a clear resume point when X stalls.
