---
name: tella-anti-slop
description: "The defaults that make an edited Tella video look machine-made, and what to do instead: for motion graphics, titles, text overlays, B-roll and on-screen words. Use whenever you add or change something a viewer sees in a Tella video, together with the skill for that kind of edit. Not needed for cutting, audio or transcript work."
---

# Avoid the generated look

Viewers recognise an AI-made edit by a handful of defaults that models reach for every time. Each item below is one of those defaults and what to do instead. They apply to everything you put on screen; the other skills say how to build it.

## Graphics and text

- **The same scaffold on every graphic.** A small label in a pill, a big title under it and a diagram below, repeated graphic after graphic, reads as a filled-in template. Build each graphic around its one idea and lay it out for that idea. Graphics in one video share a look (typeface, colours, easing), not a layout.
- **Eyebrows and micro labels.** Small, letter-spaced all-caps labels above or beside a title ("HOW IT WORKS", "STEP 1", "TRANSCRIPT") are unreadable on a phone and add nothing. Leave them out. Every text on screen is big enough to read at a glance on a phone.
- **Decoration in place of design.** Glow orbs, gradient blobs, translucent circles and glassy cards behind the content, and shadows on things that sit flat. Use a flat colour from the video's palette, or the footage itself. A shadow that shows a piece lifted off what is behind it (the depth in `tella-ui-parallax`, `tella-ui-redraw` and `tella-carousels`) stays.
- **Placeholder stand-ins.** Grey bars standing in for text, boxes labelled with what they are ("IMAGE", "CLIP", "B-ROLL"), generic play-button cards, an empty browser frame. Show the real thing: the product's screen, the page, the actual number, the actual words. Without it, draw one concrete object that means the idea, or use type alone. Two placeholders are fine: a labelled placeholder waiting for the user's real material, which `tella-launch-video` and `tella-ui-redraw` ask for (keep it and list it in your report), and the skeleton bars of a loading state the UI really shows.
- **Text glyphs as icons.** ★ ▶ ✓ → and emoji standing in for icons. Draw the shape, or leave it out.
- **Every element enters the same way.** Everything fades, pops or slides up with the same easing, one after another. Give each graphic one main move that carries its idea (a bar fills, a list reorders, a waveform loses its gaps, the camera pushes into the number) and keep the rest still or quiet. When something changes state, transform it in place instead of swapping it for a new element.
- **The accent everywhere.** When every shape is in the brand colour, nothing stands out. Put the accent on the one thing to look at; keep the rest neutral.
- **Crowding.** Several labels, chips, cards and arrows in one graphic. One idea and a few elements; split it into two graphics or cut.
- **Saying it three times.** With captions on, a title that repeats the spoken sentence is the third copy of it. Show what the words don't: the number, the result, the before and after.
- **Text over text.** A graphic's text under or against the captions. Move the captions or the graphic so no two texts touch.

## B-roll

- **Stock-footage prompts.** A generic scene (a laptop on a desk, a podcast studio, a team high-fiving) described as "cinematic, shallow depth of field, warm light, slow push-in". Generate footage only of something specific the speaker describes, and describe that thing and what happens in it; otherwise use the speaker, the product or a graphic.

## Words on screen

- **Headline clichés.** "Game changer", "Level up", "Unlock", "Supercharge", "The secret to", "Here's the thing", rocket and fire emoji, and "Name: what it does" subtitles. Use the speaker's own words.
- **Title Case and ALL CAPS for emphasis.** Write sentence case, and make a word stand out with size, weight or the accent colour.

## Check

Look at a frame of every graphic and shot you made and ask: seen on its own, would this frame pass for something a designer made for this video, or for a template a tool filled in? Fix every frame that reads as a template before you report.
