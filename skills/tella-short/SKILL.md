---
name: tella-short
description: "Turn a Tella video into a short social video through the Tella MCP: a vertical Short, Reel or TikTok, or a post for Instagram, LinkedIn or X. Asks once up front (platform, length, takeaway, captions, music), then picks the strongest part, makes a trimmed copy at the platform's size, tightens it, adds captions, a headline hook and music, lays it out at Shorts pace and checks the finished video. Use when asked for a social video, a Short, Reel or TikTok, a video for Instagram, LinkedIn, TikTok or X, a clip, teaser, cut-down or vertical version, or to repurpose a video for social. Not for tightening, laying out or captioning a video in place when no shorter social cut is wanted."
---

# Make a Short from a Tella video

A Short (any short social video: a Short, Reel or TikTok, or an Instagram, LinkedIn or X post) is watched on a phone, often muted, by someone one swipe away from leaving. It needs a first frame that already says what it is about, a hook in the first seconds, framing that changes on the words that matter, captions that carry the words, and an ending that pays off the hook. Pick the part of the video that can do that, copy it into a new video at the platform's size, and edit the copy at that pace. Never edit the original.

This skill needs the Tella MCP. If tools such as `get_timeline` are missing, follow the connection steps in the `tella` skill first.

## Scope

Read the video and find the candidate segments first, then ask once, before the first write, in a single form (`ask_form` in the Tella editor; elsewhere, one message listing each question with your recommendation). Fill in every field with your pick so the user can just submit:

- the platform, which sets the size: TikTok, Reels or YouTube Shorts at 9:16 (1080×1920, the default), or a feed post on Instagram, LinkedIn or X at 4:5 (1080×1350);
- the length in seconds: your pick between 30 and 45; never past 60 unless the user asks;
- the one takeaway: the two or three strongest segments you found, each shown as its hook headline, your best first;
- captions on or off (on);
- quiet background music on or off (on);
- animated graphics on or off (on): the motion graphics your plan gives the Short's numbers, lists, steps and names, and any Tella Motion B-roll (see The speaker and the visuals);
- generated B-roll on or off (off: it costs AI Credits).

Whatever the user already said (a time range, a chapter, a length, a platform, a style) wins over everything below and gets no field. After the form, build the whole Short without asking again; the user can ask for changes.

The length is a guide, not a limit. Get as close to it as you can without making the Short worse: to fit, cut from the middle (retakes, side remarks, a long explanation shortened to its point), never the hook or the closing line. When the Short needs a few more seconds to land, run over and say so in the report with its length.

## Workflow

1. **Read the video.** `get_video`, `get_timeline`, and `get_transcript` for each clip (in windows for long clips). `get_filmstrip` over the whole video shows what is on screen and where screen recordings, demos and results are.
2. **Find the segments.** Find self-contained ideas that open on a line that works as a hook, build, and end on a payoff or takeaway. A long video usually holds several; keep the strongest two or three for the form. A segment can be one stretch, or a few stretches of the same thought when the middle wanders. Count the closing line as part of the segment: the takeaway, or a short call to action the speaker says, such as "follow for part 2". Start and end on whole sentences, and end each stretch where the speaker pauses before the next word: where they run straight on into a line you drop, the cut has no quiet spot and clips a word. Write each one's hook headline (see The hook).
3. **Ask the form** (see Scope).
4. **Plan the Short** with the rules below: the segment, its hook headline, and one line per shot with the stressed word it changes on, the layout and what is on screen, plus the B-roll sources and the motion graphics. Write each shot against its words, not its times: the times move once the copy is tightened.
5. **Make the copy.** `duplicate_video` with `startTime` and `endTime` (seconds on the video timeline, or `chapterIndex` for a chapter) and a name such as "<title> (Short)". For a segment made of several stretches, duplicate the span that covers them and cut the parts in between with `cut_clip_by_transcript`. Do every later step on the copy.
6. **Tighten it.** Run the `tella-auto-cut` skill on the copy with the `fast` silence mode, so mistakes, fillers and pauses go and the seams get checked. Its final pass keeps 120 ms after the last word; keep about 0.3 s after the closing line's last word instead, and start any later cut of what follows it there too, since a cut can't give the tail back. Then cut whatever the plan drops, and lines from the middle that make it run long, with `cut_clip_by_transcript`. Keep the `seams` the last cut calls return. Where a clipped seam names words in `trimToPauseBefore` or `trimToPauseAfter`, cut them if the line still says the same without them (a leading "And", "So" or "But" usually does), in one `cut_clip_by_transcript` call; otherwise keep the join and put a framing change on it. Re-read the transcript after the last cut: every later time comes from it.
7. **Set the size.** `update_video` with the platform's `dimensions`. This remaps every layout, so run `list_layouts` and `get_filmstrip` on each clip before laying it out.
8. **Captions**, if on. Turn them on with `update_video` (`captionsEnabled: true`, `subtitlesEnabled: true`, `captionGrouping: "chunked"`, `captionLinesPerBlock` 1 or 2). Pick the caption look in this order: a subtitle preset the user saved (`list_subtitle_presets`), applied with `apply_subtitle_preset`; otherwise the brand from `get_brand_kit` (in the Tella editor, search for the tool; skip this only when it isn't there or has no brand color), its body font and brand color set with `update_video` (`captionFontFamily`, and `captionStyle` with the brand color as the highlight, or a darker or lighter shade of it where it lacks contrast); otherwise a built-in preset whose type suits this video's tone, with its highlight changed in `captionStyle` to an accent taken from the video itself (a color in the speaker's frame, the product or the topic), again shaded darker or lighter where it lacks contrast. Build the motion graphics from the same colors, so the Short has one look. Place them with `captionPosition` (see Captions below). Fix misspelled names and terms in the transcript with `update_transcript_words`, since captions show its text.
9. **Music**, if on. `list_library` with `scope: "default"` and `type: "music"`, pick a calm instrumental track that suits the tone, and `set_background_music` with its `presetId` and `volume` about 0.1, so it sits well under the voice.
10. **Lay it out** shot by shot from the plan, using the rules below and the layout mechanics of the `tella-auto-layouts` skill (which tools, keeping the camera style, transitions). Add the B-roll with `add_layout` and `media`.
11. **Add graphics.** Load `tella-motion-design`, then the skill for each kind of graphic in the plan, and build them as they say: the hook headline (see The first frame) with `tella-kinetic-type`, then the motion graphics from the plan (see The speaker and the visuals).
12. **Check it** (see Check below) and fix what fails, before you reply.
13. **Report** a link to the copy, its length against the length asked for, the segment it came from, the music track, one line per shot with why it is there (the stressed word or the cut join it sits on), and what the user should listen to.

## Shorts rules

### The first frame

Frame 0 is the thumbnail in the feed and the frame a viewer decides on, so compose it fully:

- Start the copy on a frame where the speaker faces the camera, not looking down or away. Check it with `get_video_frame` at 0 ms; move the start by a word or two if needed.
- The hook headline is on screen at 0 ms, whole, with no intro animation (it may animate out): large, high contrast, and clear of the face (`get_camera_faces` gives the face box).
- Set the thumbnail to that frame with `set_video_thumbnail` and `inpointMs: 0`.

### The hook

- The first words are the hook: the most surprising claim, the result, or the question the Short answers. Move a stronger line to the front by starting the segment there; don't open on a greeting, a name or "so, today".
- The on-screen hook can be the opening line itself, a few words that sum it up, or the question the Short answers; pick what reads strongest with the sound off. Keep every claim in it one the speaker makes.
- The first 3 seconds must make sense with the sound off: the speaker's face and the headline, plus captions.
- The hook raises one question, and the Short answers it before it ends. Cut a segment that never pays off.
- End on the speaker saying the closing line: the takeaway, or a short call to action they say, such as "follow for part 2". A Short that stops on the last item of a list feels cut off. Where it fits, bring back the opening visual so the Short comes full circle. Leave out "thanks for watching" and long sign-offs.
- End the copy a short beat after the last word, about 0.3 s, while the speaker still faces the camera: speakers often look away or reach for the camera the moment they finish, and that last frame is what the viewer is left with. Check it with `get_video_frame`, and end sooner if they have already looked away. Step 6 keeps that tail through the cuts, and the music fades out by itself. Take the last graphic off before the end, or replace it with an end card, so the final frame doesn't belong to the middle of the Short.

### Pace and framing

- Change the framing on a stressed word: a number, a name, the payoff of the sentence, the word the speaker leans on. Never on the first word of a phrase. The first change comes within about a second, on the first strong word.
- On the speaker's camera shot, every cut is a visible jump. Put a framing change exactly on each cut join, at its playback time (a seam's `timeMs`, or where the kept words on either side of the cut meet in the transcript), punching in at one join and back out at the next. Keep every other change at least 400 ms from a join: a change just beside one plays as two jumps in a row.
- About 4 seconds is the longest one framing of the speaker may hold, not a rhythm to fill. When no join or stressed word comes sooner, change on the next stressed word; hold longer only while a demo plays out. A change with neither a join nor a stressed word under it looks like zooming for no reason.
- On a talking head, cut both ways: the punch-in and the return to the wider framing both use `transitionStyle: hardCut` (the section after a punch-in sets the return; see Transitions in `tella-auto-layouts`). Never spring back out.
- When the speaker names several things in a row, give each its own shot, card row or list item, on its spoken word.
- Use each B-roll clip once.

The "few changes per minute" guidance in `tella-auto-layouts` is for long videos. It does not apply to a Short.

### The speaker and the visuals

- Keep the speaker on screen for at least half the Short: people stay for a face. End each full-screen B-roll shot within about 3.5 seconds.
- Shots, in the order to reach for them: the speaker full frame; a punch-in for emphasis (`fullscreen` with `style: stretch` on a camera clip, `camera-only` with `punchIn: true` on a screen-and-camera clip); a split with the visual on top and the speaker below; B-roll full frame while the speaker keeps talking. The `add_layout` schema lists which kinds each clip's `layoutSceneType` accepts.
- A visual shows what the words don't: the product doing the thing, the result, the proof. Look first for media that exists: the recording itself (`media: {type: "recording", startTimeMs}` plays the clip's own screen recording from that moment), the user's library (`list_library`), and the product's official pages and demos (`import_from_url`, with `scroll: true` for a page). To make a shot instead, pick the tool by what it shows. A graphic (UI, a diagram, a process, data, an abstract idea such as a waveform or a timeline) is a full-frame Tella Motion shot, if animated graphics are on, placed with `add_layout` and `media: {type: "motion", documentId}`: the product's screens redrawn and acting out what the speaker describes (`tella-ui-redraw`), a screenshot given depth (`tella-ui-parallax`), or the idea as an animated scene (`tella-explainer-graphics`). It matches the Short's other graphics and needs no AI Credits. Footage of the real world (people, places, objects, a scene) is `generate_video`, if the user turned on generated B-roll. Only use media the user has the right to use.
- A motion graphic is the other way to show what the words don't, and the main one on a talking head with no screen recording or B-roll: a number the speaker says as a data callout (`tella-data-callouts`), a list or steps counted off as kinetic type (`tella-kinetic-type`), a process or a before and after as a diagram (`tella-explainer-graphics`), a product or a name as a title card (`tella-title-cards`). Plan one for each such line, often two to four in a Short, each a Tella Motion document (`create_motion_document`) placed as an overlay or a B-roll layout, as `tella-motion-design` describes. A graphic arriving on a stressed word is also a beat, so it can take the place of a punch-in. It shows what the line means, not the words the captions already show, and the plan says what moves in it (the number counts up, a line draws on, an icon pops in): a graphic that only fades its words in looks like a second caption.
- Everything off the speaker moves. Never leave a still image or a static page as B-roll: record a page scrolling, use a video, or give an image a slow `add_zoom` (`manualZoom`) across its shot.
- Text on screen must be readable on a phone at a glance. When UI is too small, zoom into one whole card or field rather than cropping text at the edges.
- Never put a graphic, card or B-roll bubble over the speaker's face. Never show a video that has its own captions under this Short's captions.
- Never invent a number, result or quote. Every number on screen is one the speaker says or the source shows. Show a logo only from the brand's official file; without one, write the name.

### Captions

On a phone, the bottom fifth of the frame sits under the app's buttons, the account name and the description, and the top tenth under the status bar. Keep captions between them: above the bottom 20% of the frame, clear of the speaker's face (`get_camera_faces`), and clear of text in a split's top panel. Short blocks of a few words read best. Look at a frame of each kind of shot to check.

## Check

Look at the finished copy as the viewer will, then answer each of these yes or no, and fix any no:

1. **The whole Short.** `get_video_preview` over the whole copy in 30-second pieces (its maximum): download them, look at frames across each and listen to the audio (`describe_audio` in the Tella editor). Does it play through with no blank, frozen, stretched or wrongly framed frame, no clipped word, and the music under the voice? Is the length close to what the user picked, without a line the Short needs cut to get there?
2. **Frame 0.** `get_video_frame` at 0 ms. Is the headline there whole, and does the speaker face the camera?
3. **The opening.** `get_filmstrip` with `timesMs` every 250 ms over the first 3 seconds. Does the hook land, and does it read with the sound off?
4. **Every join.** For each cut join and each remaining `seams` entry: is there a framing change exactly on it, and no other change within 400 ms? Did you listen to each seam with an issue in the preview?
5. **Every shot change.** `get_filmstrip` with the frames just before, at and just after each layout change. Does each sit on its stressed word or a join, with no blank, frozen, stretched or wrongly framed frame?
6. Is the speaker on screen for at least half the Short, with no full-screen B-roll over about 3.5 seconds and no speaker framing held past about 4?
7. Do the captions stay clear of the face, the app's bottom area and the text in a split's top panel?
8. Is all text and UI on screen readable at phone size, with nothing cut off at a frame edge, and does every off-camera shot move?
9. Is every number on screen one the speaker said or the source shows, and every logo from an official file?
10. Does each motion graphic land on its word, show something the captions don't, and move as more than a fade? Is the face clear of every graphic, and is there no captioned video under the captions?
11. Does the Short answer the question its hook raises and end on the speaker saying its closing line, ending a short beat after the last word on a frame where the speaker still faces the camera, with no graphic left over from the middle? If not, put the closing line back, even when that runs over the length. To get back a closing line or tail that a cut took, restore the cuts with `update_clip` as `tella-auto-cut` describes (Restoring) and redo the cuts after it.
12. Was every generated asset one the user turned on? With animated graphics on, does each line the plan gave a graphic have its Tella Motion graphic?

After a fix, check that range again. If a write's outcome is unclear, read the state back before retrying, and never add the same layout or overlay twice.

## Looks worth keeping

When the user gives a note about the look (a caption style, a font, a layout), offer to save it so the next Short starts from it: `save_subtitle_preset` for captions, `save_text_preset` for a text style, `save_layout` for a layout as a Favorite.
