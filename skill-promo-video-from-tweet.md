# Make a Short Campaign Promo Video

## Plan the video from the source

- Read the source the user supplied, whether a tweet, a brief, screenshots or their own recording, and pull out its argument, its key numbers and what the recording or screenshots actually prove.

- Ask for the target length and language only when the user did not give them and default to the source language when they are missing.

- Build the narration from the source argument in the requested language and keep it shorter than the video.

- Choose the fast Python PIL and ffmpeg route by default and use it for a quick turnaround.

- Use the Lemo-Opuscar film route only when the user names a Lemo style or asks for a cinematic code-made film.

- Tell the user before you start a Lemo film that it takes about 30 to 60 minutes to render.

- Check whether the core and voice tools are already installed before you quote install time.

- Do not offer Text Flash Cuts, Comic History Cartoon or Manga Panels without an image generator from the user.

- Use original assets only when you imitate a style and never copy the source brand logo or characters or interface.

- Sketch the scenes as a short list with one idea per scene and the exact on-screen text for each scene before you render anything.

- Treat a reused style as grammar only and make the background and the music and the items new for each video and tailored to the specific project, varying the palette and the background motion and the music key and the tempo and the instrumentation from the last video instead of recycling it.

- Use a living background with moving light or particles or texture and never use a flat dead-black background.

- Keep foreground text and panels fully readable over the living background.

- For a Jadebound video, choose a living fantasy look from the Games category and never use a technical or line diagram style.

- Vary the background for every Jadebound video instead of reusing the same look and build the named items and characters before you animate them when the user names that order.

- Ground every Jadebound fact in the whitepaper or the supplied tweet and never invent supply figures, earning rates, caps or vault capacity.

- Check every planned on-screen string and keep internal task labels and scene numbers and production numbering such as ANGLE or ROUND or R1 labels off the screen.

- Mask every wallet or account address in published video and post images and show only a truncated form.

- Test a requested watermark on a frame first and leave it out when a low resolution image would spoil a clean layout.

## Verify the brief inside the asset

- Read the campaign brief before you render a campaign scored video and list every required handle and link and format rule and claim limit from it.

- Open the official project site or product live on the production day and verify every figure and date and tier and supply number against that live source before you write the narration.

- Take every deadline and closing time and window length and price term from the binding page where the action happens, such as the ticket or raffle or mint or checkout or campaign terms or reward table page, and never from an announcement or article or timeline post or brief summary alone.

- Open that binding page itself before you write that something closes today or lasts a set number of hours or that an exact closing hour has not been announced, because silence in an announcement is not evidence that the binding page has no exact time.

- Let the binding page win when it conflicts with an announcement or article, and stop and rebuild the package and flag the conflict to the user before production instead of rendering the older date.

- Recheck the binding page close to delivery when the narration or post depends on today or on a closing window, because a window can be extended after the package was prepared, and do not deliver the video as-is when that recheck changes the date or hour.

- Never reuse figures from an earlier post or package or brief summary without checking them against the live source first because project figures change between posts.

- Note the live source and the check date in the project notes so the next package can tell fresh figures from stale ones.

- Build the video around real screenshots of the official site or product when one exists and use generic animation only as support around that evidence.

- Put the project identity inside the asset itself through the narration or the on-screen text or a closing end card with the project name and handle.

- Treat identity that appears only in the caption as missing because a viewer or scorer who sees the video alone cannot tell which project it is about.

- Check the finished asset itself against the brief list before delivery and confirm the required handle and link and identity are present in the video and not only in the caption.

- State in the delivery report which live source you checked and on what date so the user can see the figures were verified before posting.

- Flag a figure that changed after an earlier post was published and prepare a correction for the user instead of deleting a counted post without the user directing it.

## Render frames that stay readable

- Render the fast route at 1280 by 720 and render a Lemo film at 1920 by 1080.

- Measure every text block against a safe margin and shrink the font or shorten the text until it fits inside that margin.

- Animate elements inside each panel instead of zooming a static panel with the camera.

- Keep any camera move slow and gentle and test it on the edge text first.

- Use a crop the user supplied as-is when the user provides a crop for screenshot evidence.

- Crop phone screenshots to the screen only and keep every row readable when the user did not supply a crop.

- Recover a real screenshot from the browser session viewport snapshot at the snapshot path for the browser task and the capture time.

- Find the snapshot that matches the page and the moment and convert or crop it with PIL when you need a still for the video.

- Crop below the app header so no wallet address shows in the delivered image.

- Verify sharpness visually and keep every number readable as it appears on the page.

- Deliver the screenshot file itself and never hand the user crop guidance instead of the file.

- Use Save as PDF to image conversion only as a fallback when no viewport snapshot exists.

- Expect a PDF render to reflow some pages into a card layout and check the result before you use it.

## Add narration and music

- Generate the narration in the requested language with the voice the user has specified for productions, never substitute a generic text to speech voice when a specified voice exists, and mix it over a quiet synth bed that stays below the voice.

- Synthesize the narration line by line and keep each line as its own file so one defective line can be replaced without redoing the whole track.

- Run a speech recognition check on every narration line against the script before mixing and separate recogniser artefacts on proper names and numerals from real defects such as inserted fragments or wrong or missing words.

- Re-synthesize only the defective lines and check each replacement the same way before it goes into the mix.

- Queue every voice synthesis run, first attempts and retakes alike, behind one shared synthesis lock file with `flock`, and hold the lock from before the voice model loads until the synthesis process exits, because a production that starts outside the lock can still exhaust memory when another production starts beside it.

- Give a short voiceover over a user recording the same line by line synthesis and the same lock as a full film, with no exception for a quick single take or for production done directly in the chat instead of by a delegated worker.

- After a virtual machine or service restart, treat the synthesis queue state as unknown, check for synthesis or voice model processes already running, re-enter the same shared lock, and resume only the lines still missing, because restarted productions that resume outside the lock run concurrently and exhaust memory.

- Let the shared lock be the serial mechanism and never add a separate free memory threshold that can stall synthesis for hours, and when memory stays low report the slipped queue expectation to the user instead of waiting silently behind the gate.

- Use that exact lock path in every production and never substitute a per project or temporary lock, because two different locks let two syntheses run at once while each production believes it queued.

- Pass the exact lock path and the serial rule into every delegated production brief, and check that no other synthesis or voice model process is already running before you load the model.

- Wait in that queue instead of starting synthesis alongside another synthesis or a heavy render, even when several productions were ordered at once, and do the non-synthesis work while waiting.

- Tell the user at production start when another film is already queued or running ahead of this one, name the order they will finish in, and say plainly when serial synthesis makes delivery late that evening or past midnight, instead of waiting for the user to ask whether it is still long.

- Give that queue warning as an estimate from the narration length and the productions ahead, never as a promised finish time, and update the user when the queue slips past the expectation you set.

- When a synthesis run is still killed for memory, retry the single defective line through the same lock after the other heavy work finishes and before shipping it instead of repeating the same attempt under the same load.

- Ship a take with a known narration defect only after that isolated retry has also failed, and treat a speech recognition similarity score on its own as no disclosure.

- Read the speech recognition section of every production report before you deliver, and when it names a remaining filler, inserted fragment or wrong word either send that line back for a retake or copy the exact defect into the user facing delivery, because a defect named only in the report has still shipped undisclosed.

- Compose an original music bed for each video and never reuse the same melody or progression or synth bed across videos.

- Keep music and narration in separate files in the project folder so you can rebuild one without redoing the other.

## Check frames and deliver

- Inspect frames from the start and the middle and the end and from every scene with on-screen text before you tell the user the video is ready.

- Fix any clipped text or unreadable overlay before delivery.

- Check the final frames again for internal labels and full addresses and cut off characters or text.

- Check every screenshot in the video for sharpness and confirm it came from a viewport snapshot when one exists.

- Confirm the project name or handle is visible or spoken inside the video before delivery and rebuild before delivery when it appears only in the caption.

- Deliver the finished file path and its length in seconds and its size and the render script path in one short report.

- Deliver copy-ready X post text in the same pass as the finished video file.

- Check the copy-ready text for unresolved placeholders and dangling lead ins such as a link line with nothing after it, and put every required link inside the text block itself instead of only in a separate link card, so one copy and paste carries the whole post.

- Give a corrected video a distinct filename and say which file to post in plain words.

- Append the clean JADEBOUND logo sting with only the JADEBOUND wordmark as the closing outro of every Jadebound video unless the user says otherwise.

- Hand over the finished file and stop there and do not offer to post it because the user posts his own videos.

- Keep the render script and the narration file beside the finished video so the next rebuild starts from the same project folder.

## Rebuild after a blunt correction

- Rebuild from scratch at once when the user calls the video ugly or gives a one word correction and do not ask what to change.

- Remove the element the user reacted to when it reads as stiff or out of place.

- Deliver the rebuilt video with a one line note naming what changed and do not ask the user to choose between versions.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- X for opening the tweet the user supplied and reading its text and numbers.

- The official project site for live figures and screenshot evidence when the video promotes a named project.

## Alternatives for better results

- Offer a shorter cut when the user wants the same argument for a feed that favours short video.

- Suggest a still poster version when the user only needs the key stat and closing line without motion.

- Split a long argument into two videos when one video would need more than about sixty seconds to say it well.

- Do not offer mouth swap talking animation again after the user rejected it and instead offer clean full body cutouts and scripts and storyboards for the user's own AI video tool.
