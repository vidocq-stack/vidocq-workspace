---
name: viduke-illustration
description: Make the Viduke illustrations of a vidocq.dev blog post (the banner and the inline images) in the user's image generator (Gemini web by default, Mistral Le Chat or another one) through Claude in Chrome, with a reference image attached so that Viduke keeps his look (no face). Use when a post of the pages repository needs a banner or an image, or on phrases like "image de Viduke", "Viduke illustration", "blog banner", "make the images of the post".
argument-hint: "[gemini|mistral|<generator URL>] <what the post is about>"
---

# viduke-illustration

Viduke is the Vidocq mascot. The illustrations of the `pages` repository (vidocq.dev, Quarkus Roq) are made in the
web app of an image generator, through Claude in Chrome, in the user's own logged-in Chrome, never through an API.
Load the Claude in Chrome tools first (one ToolSearch with `tabs_context_mcp`, `tabs_create_mcp`, `navigate`,
`computer`, `find`, `file_upload`, `javascript_tool`, `tabs_close_mcp`), and work in a tab of your own.

## Choosing the generator

Use the generator the user names in the arguments or in the request. If they name none, ask which one, with
Gemini as the default: each person uses the subscription they have.

| Generator | Where | Status |
|---|---|---|
| **Gemini** (default) | https://gemini.google.com/app | Tested: every step below was used on it. |
| **Mistral Le Chat** | https://chat.mistral.ai | Not tested yet: same steps, find its prompt editor and download button on the page. |
| Another one | the URL the user gives | Same steps. It must accept an attached image as a reference. |

The user must already be signed in: never type a password or sign in for them. If the generator cannot take an
attached image, say so and stop: text alone does not keep Viduke's look.

When a generator other than Gemini works, add what you learned (its editor selector, its download button, its
output sizes) to the table and to the steps below, in the same pull request as the post or in one of its own.

## Earlier images

Every image published so far is in the `pages` repository, `public/images/posts/`:
https://codefloe.com/Vidocq/pages/src/branch/main/public/images/posts

Look at them before writing the prompt: they show what Viduke looks like, the style and the settings already
used, so that the new image fits the series without repeating a scene. A banner is `<date>-banner.jpeg`; the other
files of the same date are the inline images of that post.

## Who Viduke is: never deviate

Viduke is the Java Duke silhouette dressed as the detective Vidocq:

- **NO face at all**: plain black head, no eyes, no mouth, no eyebrows. Generators break this rule most often.
- A glossy red ball nose on the seam between the black head and the white body.
- A white body ending in two rounded lobes: no feet, no legs.
- Thin black stick arms.
- A black cape with a red lining, and a tall black top hat.
- Props when the scene calls for them: a magnifying glass, a suitcase.

The style is ink and watercolour. The usual setting is Paris rooftops at night, the Eiffel Tower, domes, a
teal-green glow and floating hex digits. Adapt the setting to the post, and keep the style.

## The reference image is mandatory

Text alone makes the generator draw a face. Before **every** prompt, including the second and third image of the
same chat, attach a reference image from the `pages` repository:

- `public/images/posts/2026-10-26-banner.jpeg`: the canonical Viduke, on a Paris rooftop.
- `public/images/posts/2026-12-14-banner.jpeg`: Viduke flying a plane from Paris to San Francisco.
- Any other image of the folder (see *Earlier images*) whose pose is closer to the scene you want.

The prompt starts with "Copy the character in the attached image EXACTLY", then gives the character description
above, then the scene. It ends with "Same ink and watercolour style. No text, no letters, no logos." For another
image in the same chat, say "a second, different image".

### Attaching the file

A generator's own upload button opens a native file picker that Claude cannot use. Instead (the selectors are
Gemini's; on another generator, find its prompt editor and its image elements on the page):

1. Copy the reference into the scratchpad: `file_upload` takes files the session may share.
2. With `javascript_tool`, inject
   `<input type="file" id="claude-ref-upload" aria-label="Claude reference image upload">` with a visible size
   (`position:fixed; top:10px; left:10px; width:200px; height:40px; z-index:99999`). Skip this if it is already
   there: it survives Gemini's navigation between chats.
3. `find` "Claude reference image upload", then `file_upload` the scratchpad copy into that ref.
4. With `javascript_tool`, take `input.files[0]`, put it in a `DataTransfer`, focus the prompt editor
   (`rich-textarea .ql-editor`) and dispatch on it
   `new ClipboardEvent('paste', {clipboardData: dt, bubbles: true, cancelable: true})`. A thumbnail appears above
   the prompt.
5. Shrink the input back to 1x1 px.

If the page ignores the paste, look for the generator's own `input[type=file]` (`find` lists hidden ones) and
`file_upload` into it directly.

Then click the prompt box, type the prompt and press Return. Wait for an image larger than 500 px in the answer
(`model-response img` on Gemini): generation takes about 20 to 60 seconds.

## Formats

| Image | Ask for | Comes out around (Gemini) |
|---|---|---|
| Banner | "3:1 aspect ratio" | 1728x576 or 1792x592 |
| Inline image | "16:9 aspect ratio" | 1376x768 |

Another generator may round the ratio differently: a banner must stay close to 3:1, since the site crops it to
that shape.

## Check before downloading

Zoom on Viduke: draw the generated image into a canvas, show the crop on the page and take a `zoom` of it, then
remove the crop. Regenerate if he has eyes, a mouth or feet, if he lost the red nose, the cape or the hat, or if
the image contains any text.

## Downloading

1. Note the time (`date +%s`) before clicking.
2. Click the image's own download button: its aria-label contains "Télécharger" or "Download". When the chat
   holds several images, `find` cannot tell their buttons apart: tag them with javascript and click the last one,
   since DOM order is image order.
3. Take the newest image file in `~/Downloads` modified after that time (`Gemini_Generated_Image_*.jpeg` on
   Gemini; another generator names its files its own way), and check with `md5`
   that it differs from the previous download: a missed click downloads the old image again. In zsh, a glob with
   no match is an error: list one extension at a time.

## In the post

- The banner goes to `public/images/posts/<post-date>-banner.jpeg`, and is the post's first line:
  `image::/images/posts/<date>-banner.jpeg["<alt text>",role=blog-banner]`
- An inline image goes to `public/images/posts/<date>-<topic>.jpeg`, as `image::…["<alt text>"]` under its
  heading.
- The alt text is English: one sentence describing what is really in the image, starting with "Viduke, the
  Vidocq detective, …".
- Preview the post before any push. A post dated in the future is hidden unless the preview runs with
  `-Dsite.future=true`.
- Close the Chrome tabs you opened.
