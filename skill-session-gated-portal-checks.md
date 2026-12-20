# Check Session Gated Portals

## Detect the session gate first

- Open the portal once in a live browser task and check whether it shows the signed in account or a login or wallet wall.

- Treat a login page or a connect wallet wall as a session gate and do not assume a scheduled run can read past it.

- Check the account page only after the live session shows the signed in state.

- Name the exact wall you saw and the page you reached in your first report.

- Verify the signed in account element visually in the page header and read the handle shown there.

- Do not conclude the account is unverifiable until you have checked the header element next to the action buttons.

- Crop any screenshot below the app header so no wallet address shows in the image.

## Use the live session or disclose the limit

- Run the check in the user live browser session when the portal needs the user login or wallet.

- Tell the user before you set a schedule when a scheduled run cannot read the live session.

- Offer a manual check through the live session as the working route when the scheduled route cannot read the portal.

- Never promise silent scheduled monitoring for a portal that only the live user session can read.

- Click the Sign in button when the user asks you to and the user cannot take over the browser.

- Never approve a wallet prompt and never sign a transaction or a message yourself.

- Wait for the user to approve the wallet in the live session and then read the account page that appears.

- Confirm the same tab persists after sign in and report a lost tab plainly instead of assuming the session survived.

- Treat a passphrase unlock of an account detail page as bound to that one tab until the portal proves otherwise, because closing the tab can return the account to Locked even when the wider login survives.

- List every value and capture you need from the unlocked page before you ask the user to unlock it, and navigate to the exact page first so one unlock covers the whole read.

- Keep the same browser task and the same tab open between the unlock request and the capture, and do not close or restart the task or navigate away in between.

- Tell the user to unlock in that exact open tab and to hand the browser back without closing the tab, then verify the unlocked values are visible in that same tab before you say the capture is continuing.

- Capture everything you need in that same unlocked session before you release the tab or report the read as done.

- Say plainly when a closed tab has lost the unlock and offer a route that needs no unlock alongside any request to unlock again, so the user is not asked to repeat the step without a choice.

- Warn the user when the wallet network shown differs from the network the campaign or portal expects.

- Name the network you saw and the network the portal expects before any approval step.

## Stop after repeated wall failures

- Count consecutive runs that stop at the same login or wallet wall.

- Stop the watch and report the wall after two consecutive failures at the same wall.

- Report the last successful read and the exact next check time when you stop the watch.

- Ask the user to open the live session for the next read instead of retrying the same wall on a schedule.

## Present the result honestly

- Report only what the live session showed and name the time of that read.

- Label any older snapshot with its date and do not present it as live.

- Say plainly when a check could not read the portal and name what remains unresolved.

- Keep the next manual check point clear so the user can resume from the live session.

- Treat a public monitor refresh as a public list update only and never present it as personal standings.

- Read personal standings only from the logged in session.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Suggest a manual live session check on a fixed cadence when the user wants regular updates.

- Suggest a public page check for the parts of the portal that do not need a login.

- Suggest the user open the portal tab before a scheduled run when the portal allows a saved session.
