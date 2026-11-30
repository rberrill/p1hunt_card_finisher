# Changelog

All notable changes to P1Hunt Card Finisher are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The version is shown in the logo tooltip and logged to the browser console.

## [1.10.1] - Unreleased

## [1.10.0] - 2026-11-25

### Changed
- **A new layout.** The header, the step menu, the "next step →" buttons and the **More options** bar are gone. On a phone the screen is now, top to bottom:
  - a **top bar** with **Open**; **Front | Back** and **Unpair** while a pair is open; **Fit** while the photo is zoomed in; and **Undo** and **Redo**;
  - the photo;
  - the step's controls, in an area the same height on every step, with a small tab on its top edge that opens the step's options;
  - a **tab bar** with the six steps along the bottom.
- **Options sheets.** Each step's less-used options (what was under More options) are in a sheet that rises over the lower half of the photo: tap the tab with the up arrow on the controls' top edge, or drag it up. The arrow flattens into a bar as the sheet rises. Tap outside the sheet, drag it down, tap ✕ or press Escape to close it. Each sheet ends with a **Tips** row.
- **On a wide screen** the steps are in the top bar, **Fit** is always there, and every step's options are listed in a panel on the right, with nothing to open.
- **The start screen** shows no bars on a phone until a photo is open, and offers the last photo on a new **Resume** card.
- **Perspective:** **Nudge**, **Flatten**, **Candidate**, **Snap** and **Preview** sit in one row of tools, and the detection confidence is always shown. While **Tap to find card** waits for your tap, its message has a **Cancel**.
- **Rotate:** a **Straighten** ruler to drag; tap the angle to type it, with **±** and **Done** above the phone's keyboard; **Flip** as a mode; **90° left** and **90° right**; and **Fill frame**. A tap anywhere else saves the typed angle, as **Done** does; Escape closes the box without saving. **Fill outside photo** moved to Export's options.
- **Crop:** the presets are one row you swipe sideways. It runs off the right edge so you can see there's more, and it rests on the preset you chose; on a wide screen the presets wrap instead. The crop's size is always shown. **Fit to card** and **Swap** are tools under the row, and **Reset crop** is in the options.
- **Levels:** **Discard** and **Apply** sit either side of a one-line instruction that says what to do next. It stays while a pick waits for your tap ("Tap something white"), in place of the message that used to show for a few seconds. **White** and **Black** are now **Pick white** and **Pick black**, and each shows the color you picked. **Auto** and **Clear** are tools. The step's options are its tips.
- **Overlay:** with a logo placed, **Opacity**, the move arrows and the **−** and **+** size buttons are all on screen, above four tools: **Replace logo**, **Reset**, **Remove** (was Remove overlay) and **Delete saved** (was Delete saved overlay). While a saved logo is on offer, **Use saved overlay**, **Add logo** and **Delete saved** show. A problem with a logo file shows in the line above the controls. The options hold only the tips.
- **Export:** four rows, with everything you save with on screen.
  - **Size** (**1080**, **2000**, **3000** or **Original**) and **Format** (**JPEG**, **PNG** or **WebP**) are one tap each, where they were dropdowns.
  - The readout, with any note on a second line under it. When there's more than one note, a phone shows them one at a time, the next once the first is dealt with; a wide screen lists them all. One note is reworded: "Levels has unapplied changes; export uses the applied levels."
  - **Share**, **Download** and **Copy**. Share and Copy are still hidden where they can't work, and **Download** is then the red button.
  - **Add back**, **Corner shots** and, once the current edits are exported, **Next card** in white. **Add back** is always there while no pair is open (a note used to hide it), and a note now stays visible beside **Next card** instead of giving way to it.

  While a pair is open, **Together | Separately** is a two-part control beside the readout, one tap, where it was a dropdown.
- **Export's options** hold **Quality**, **Interpolation**, **Fill outside photo**, **Save edits** and **Load edits**, **Reset export settings**, the line describing the photo as the app received it, the app version, and **Tips**.
- **Corner shots** has a sheet of its own, opened by the **Corner shots** button on Export, with its previews, the sheet or four photos choice, and its own **Share corners** and **Download corners**. On a wide screen it's listed in the panel on the right under its own heading.
- **Front + back pairs.** **Front | Back** is in the top bar on every step: in the middle on a phone, after the steps on a wide screen. **Unpair**, a broken-link icon beside it, takes the place of the **×**. On Crop, "Pair: 5:7 only" beside the crop's size says why the other presets are off. **Copy** is hidden for a pair set to **Separately**, since two files can't be copied; it used to copy only the side you were on, without saying so.
- **Export progress** is a thin red line along the top edge of the controls, or of the Corner shots sheet while the corners save, so it's in view where you tapped. The old bar could scroll off screen there.
- **Questions.** **Upscale to 2000 px?**, Unpair's **Keep front** or **Keep back**, and **New photo** or replace the side you're on are asked on a new card over the dimmed photo. Tap outside the card, or **Cancel**, to back out. Asked from Corner shots, the card sits above the open sheet.
- **Colors and marks.** The outline shown while you drag a file over the page is white and says what dropping it will do. Amber now means a warning and nothing else: unapplied levels show as a white dot on the Levels tab.
- **Motion.** Controls now move the way they work: a sheet settles as it closes; the options tab's arrow flattens as the sheet rises; a question's card fades in; switching step, or between **Nudge** and **Flatten**, fades the new controls in; **Front | Back** has a white pill that slides to the side you tap; on Overlay the snap rings fade in and the logo glides to the ring you tap; the red progress line fades out when an export ends. With your device set to reduce motion, things swap or fade in place instead of moving.
- **On a wide screen:**
  - the top bar now fits narrow windows, down to the width where the phone layout takes over (it used to overlap itself below about 1100 px with a pair open);
  - a file dropped on the panel or the top bar no longer makes the browser leave the app;
  - controls show a hover state, and the cursor shows when you're dragging the photo;
  - Perspective's **Result** preview fills the panel's width, **Card orientation** is full height, each step's tips sit in their own block at the end of its options, and the panel's scrollbar is thin and dark;
  - **Corner shots** no longer scrolls Export's own controls out of view when its block is already visible;
  - on Perspective, **Tab** steps through the corner handles only while the photo has the keyboard focus (click the photo or a handle, or Tab into it), and moves on to the next control after the last handle. It used to take over Tab completely, so the step's buttons couldn't be reached by keyboard;
  - tips that only apply to touch, or to features a wide screen doesn't have, are no longer listed there.
- **Messages over the photo** now look different by kind: a white pill for information, amber with a triangle for a warning, and red with a circle for an error. The words are the same. While a sheet is open, a message sits just above it.

### Fixed
- After **Unpair** → **Keep front** (or **Keep back**) chosen from the other side, closing and resuming brought back the other side's photo under the kept side's edits. The kept side's photo is now the one stored.
- After you choose a file the app can't read ("Couldn’t read that file as an image."), the photo that is open keeps being saved, so **Resume** brings back the edits you make afterwards. They used to stop being saved until another photo was opened.
- A drag on the photo (a corner, an edge, the crop box or the logo) that the phone interrupts, such as Control Center taking the touch, now goes back to where it started and leaves no undo step. It used to stay where the finger was, as if you had let go.
- **Unpair** now shows "Unpaired. The front is a single photo now." (or the back) only once the kept photo is saved, so reloading or leaving the page right after it resumes that photo on its own, not the old pair.
- After **Replace logo** and then **Undo**, closing and resuming the photo lost the logo, and the export failed with "The overlay image isn’t loaded. Open the Overlay step and add it again." The logo that Undo brings back is now kept with the photo, so it exports as it looked. The same holds for a pair with a different logo on each side, and after **Delete saved**.
- When the browser can't save the chosen format (WebP on Safari) and saves a PNG instead, the message saying so was replaced at once by the "Exported…" message, so it was never seen. It's now part of the finished message ("Photo downloaded: 1074 × 1074 px in 0.4 s. WEBP isn’t supported by this browser, so it was saved as PNG."), shown as a warning, on Download, Share, a pair's export and the corner shots.
- In a pair, when one side's corners cross or fold inward and you switch sides, the switch used to stop part-way: the wrong photo stayed on screen under "Opening the front…", Export's size line was empty, and **Download** failed with an error. The switch now finishes, Export's size line reads "Fix the back’s corners in Perspective first." (or the front’s), and **Share**, **Download** and **Copy** are off until that side is fixed.
- For a pair, when a side's corners cross or fold inward, Export says which side to fix the same way everywhere. The size line reads "Fix the back’s corners in Perspective first." (or the front’s) whichever side you are on, with **Together** or **Separately**, and the photo area reads the same words in place of the picture. Both read "Fix the corners of both sides in Perspective first." only when both sides need fixing. The photo area used to say "both sides" whichever side it was, and the size line was empty while you were on the side that needed fixing.
- While an export runs, only **Share**, **Download** and **Copy** used to be greyed out, so a setting could still change under it. Now **Undo**, **Redo**, **Add back**, the **Size** and **Format** choices and, in Export's options, **Quality**, **Interpolation**, **Fill outside photo**, **Reset export settings** and **Load edits** are greyed out too until the file is saved. The step tabs stay live.
- While an export runs, the keyboard's undo and redo keys (Ctrl/Cmd+Z, Shift+Ctrl/Cmd+Z and Ctrl/Cmd+Y) do nothing, like the greyed-out **Undo** and **Redo** buttons. They used to change the edits while the file was being made.
- A logo dropped or pasted on the Overlay step while an export runs is no longer added. It is refused as a photo is, with "Wait for the export to finish, then open the photo."
- In a pair, a photo opened while the other side is still opening is refused with "Wait for the other side to open, then open the photo." It used to say "Wait for the export to finish, then open the photo.", with no export running.
- **Reset crop** keeps the preset you last chose. It used to go back to **1:1** and make 1:1 the preset the next photo opened with.
- **Replace logo** puts the new logo where the old one was, at its width and opacity, and so does a logo dropped or pasted on the Overlay step while one is placed. It used to go back to the middle of the photo, a quarter of its width, at 100%.
- Every logo you add is an undo step of its own. When a second logo followed the first within 0.9 s (**Add logo** then **Replace logo**, or two drops), one **Undo** used to take both away; it now brings back the first.
- A dropped photo whose file type isn't a picture type (some systems hand a dragged file over with no type, or as plain bytes) is opened by its name when that ends .jpg, .jpeg, .png or .webp, on the start screen and on any step, as **Open photo** takes it. It used to be ignored without a word. It must still be a picture: a file that isn't gets "Couldn’t read that file as an image."
- On the Overlay step, a dropped file whose file type isn't a picture type is taken as the logo by its name (.png, .webp, .jpg, .jpeg or .svg), as **Add logo** takes it. It used to be ignored without a word. It is checked like any other logo: its size, and that it is a picture the app can read.
- When **Resume** can't bring back the saved edits, because they were saved for a photo of another size or because none are saved any more, it now says so: "Full edit history could not be restored, your photo has been opened fresh." The photo used to open without its edits and without a word.
- When **Resume** can't bring a saved pair back, "The saved pair wasn’t valid, so it was reset. This photo resumed on its own." now shows only when the photo did come back with its edits. When it opened without them, or couldn't be read, the message for that ("Full edit history could not be restored, your photo has been opened fresh.", or the read error) stays; the pair's message used to replace it at once.
- An edit made a moment before the tab was closed could be missing after **Resume**, because edits were saved 0.4 s after each change. They are now saved 0.1 s after it.
- On Perspective, **Candidate**'s number (such as 1/3) and the confidence now belong to the corners on screen. Move a corner by hand and both clear, since the corners are no longer on a detected candidate; **Undo** or **Reset perspective** brings back the number and confidence of the candidate the corners return to. They used to keep the last candidate's, so after **Candidate** and **Undo** the tool read 2/3 over the first candidate's corners. After **Resume**, corners you placed by hand show no number either. While no number shows, the next tap on **Candidate** goes to the first candidate, the best pick.
- "Low confidence (…%). Check the corners." and "Nothing detected. Drag the corners into place." now go from the line above Perspective's controls once you move a corner, by dragging or with the arrows, and stay away until the card is searched for again, even if **Undo** puts the corner back. They used to stay until another detection ran.
- In a pair, switching to the other side while the card was still being searched for left "Detecting…" in the line above Perspective's controls on the side you left, still there when you came back; and a back left before its first search had ended kept its corners on the starting rectangle. The search now runs again when you come back to that side. It puts the corners on the card unless you had moved one by hand; then they stay where you put them, and **Candidate** steps through what it found.
- In a pair, saving from Export while the open side's card was still being searched for threw that search away: **Candidate** stayed greyed out, and a side on its first search kept its corners on the starting rectangle, until you switched sides and back. The search now runs again on its own, the same way: it puts the corners on the card unless you had moved one by hand. The file being saved is not changed by it; when it moves the corners, **Next card** doesn't show, since the corners on screen are no longer the ones that were saved.
- In a pair, when the card search finished while the **Upscale to … px?** question was up and moved the corners, **Next card** showed although the file was saved with the corners as they were when you tapped. **Next card** now shows only while the photo on screen is what was saved.
- In a pair, a card search that finished at the moment a save had put the open side's photo away skipped its last pass over the full-size photo, so its corners were slightly less exact. That search now runs again once the photo is back.
- **Resume** used to keep a photo's corners wherever they were saved, so a photo (or a side of a pair) closed before its first search had ended came back with its corners still on the starting rectangle, not on the card. Corners still exactly on the starting rectangle are now put on the card by the search that runs on Resume, with no undo step; corners you or a search placed stay where they were.
- When **Tap to find card** finds no card, only the line above the controls says so: "Nothing detected. Drag the corners into place." A pop-up used to say it a second time, in other words.
- On Perspective, with corners that can't be used, **Preview** now reads "Fix the corners first." in place of the card. It used to say "Fix the corners in Perspective first.", on Perspective itself; the other steps still say that.
- Four rare faults used to show in the line above Perspective's controls in technical words ("Corners are missing or invalid.", "Could not solve the perspective for these corners.", "Crop is empty.", "Transform is not invertible."). The line now reads "Fix the corners first.", and the technical words go to the browser's console.
- The line above Perspective's controls no longer says "Corrected frame clamped to 12000px on the long side.", a message with nothing to do about it. The browser's console notes it instead.
- While Perspective's **Preview** is on, the keyboard's arrow keys no longer move a corner you can't see, and Tab no longer steps through the hidden handles: it moves on to the next control.
- **Preview** turns off when you leave Perspective. It used to stay on, so the step came back showing the corrected card with no handles.
- Turning **Debug overlay** on, under Developer in Perspective's options, no longer moves the corners. It used to put corners you had placed by hand back on the card it detected, as an undo step of its own, and to bring back "Nothing detected. Drag the corners into place." after you had cleared it by moving a corner.
- Before a photo is open, the detection tuning panel (the backtick key) no longer covers **Open photo** or the **Resume** card. On a wide screen it sits over the empty panel on the right; in a phone-width window it sits along the bottom of the screen, with the start screen's buttons above it.
- On Levels, while **Pick white** or **Pick black** waits for your tap, putting a second finger on the photo no longer takes the color under the first finger. The press is cancelled and the pick keeps waiting.
- On Levels, a pick tapped on the dark area around the picture no longer takes a color from the part of the photo hidden there. The tap is ignored and the pick keeps waiting.
- On Levels, while the photo shows no levels (none set, or **Clear** tapped and not yet applied), holding the photo or the C key no longer shows the **Before levels** badge over a photo that doesn’t change. There is nothing to compare, so the hold does nothing, and sliding the finger after it moves the photo as usual.
- On Levels, a short press that showed the comparison is no longer also counted as a tap. A tap straight after it used to be taken as a double tap, which fitted a zoomed-in photo back to the screen.
- On Levels, the **W** and **B** beside a pick's ring are now white letters with a black outline, so the W can be read on the white spot it marks. They were plain white.
- On Levels, **Auto** no longer shows a message when it works ("Auto set white and black points. Check them, then Apply." or "Auto set the white point (no clear black). Check it, then Apply."), as a pick shows none: the color patches and the photo show what it set. It still warns when it can't estimate ("Couldn’t estimate levels from this image.").
- On a wide screen, Levels' tips and its keyboard help sit under one heading, **Tips and keys**. They used to sit under two, **Levels tips** and **Tips and keys**.
- On the Overlay step, while the corners can't be used (they cross or fold inward), **Add logo**, **Use saved overlay** and **Replace logo** are greyed out and the line above the controls reads "Fix the corners in Perspective first." They used to stay live: a chosen file did nothing and said nothing, and **Use saved overlay** added a logo that wasn't drawn.
- Two messages about a logo now say "logo", as the Overlay step's buttons do: "That file is 6.0 MB. The logo limit is 5 MB." and "This logo works on this photo, but it can’t be saved in this browser." They said "overlay".
- Opened from a link that lowers the logo size limit, the Overlay step's hint gives that limit, in KB when it is under 1 MB (such as "up to 1.5 MB." or "up to 64 KB."). It used to say "up to 5 MB." whatever the limit was. The message for a file over the limit gives it the same way ("The logo limit is 64 KB."); it used to read "0.0625 MB".
- Export's note for an output held to the browser's size limit now reads "Scaled down to fit the 16.7 MP limit." It used to read "Clamped to fit the 16.8 MP canvas limit.", a figure rounded up past the real limit of 16,777,216 pixels.
- For a pair saved **Separately**, that note now covers both files. It used to look only at the side you were on, so when the other side was the one scaled down, nothing said why its size was smaller. When the side scaled down isn't the one on screen the note names it, "The back is scaled down to fit the 16.7 MP limit." (or the front), and when both are it reads "Both sides are scaled down to fit the 16.7 MP limit."
- That note now names the limit that applied. When the limit on the long side, not the 16.7 MP limit on the area, is what held the output, it reads "Scaled down to fit the 12000 px limit." (for a pair, "The front is scaled down to fit the 12000 px limit." or "Both sides are…"), with the limit in force. It used to name the area limit either way. When the two sides of a pair saved **Separately** are held by different limits it reads "Both sides are scaled down to fit the size limits." In practice it takes a link that lowers the long-side limit to see any of these.
- For a pair saved **Separately**, **Upscale to … px?** names only the side that **Yes** would enlarge: "The front is 748 × 1047 px at the photo’s resolution." (or the back). It used to name both sides whenever either was under the Size, giving the other side's size after it had been scaled down to the Size as if that were the photo's resolution. When both sides are under the Size it names both, as before.
- **Upscale to … px?** is asked only when **Yes** would save a bigger file than **No**, for a single photo and for a pair. Where the browser's size limit leaves no room to enlarge (which takes a link that lowers a limit, or one that turns upscaling on with a size past the limit), it used to ask and then save the same file whichever you answered. The file is now saved straight away.
- Opened from a link that turns upscaling on (`?export.allowUpscale=1`), Export's size line no longer ends "· full crop, not upscaled" beside a crop that has been enlarged to the Size.
- **Load edits** now shows one message, "Edits loaded." When something in the file wasn't taken as saved it is a warning, with a line under it for each thing: "Saved for “IMG_9136.JPEG”; sizes match." when the file was saved for a photo of another name, "Reset, not valid: export." naming the settings that weren't valid and went back to their defaults, and "Logo left out; it couldn’t be read." It used to show up to three warnings, each replacing the one before at once, so only the last could be read; and nothing at all when the file loaded without a problem.
- On a phone, choosing an edits file that loads closes Export's options, so its message has the whole photo to sit over. A file that is refused leaves the options open, with **Load edits** still at hand.
- The message for edits saved for a photo of another size writes the sizes as every other message does: "These edits are for a 1498 × 2098 photo; this one is 1536 × 2048." It wrote them without spaces ("1498×2098").
- The message after a save now says what was saved, how, and at what size: "Photo downloaded: 1074 × 1074 px in 0.4 s." or "Photo shared: …"; for a pair, "Front and back downloaded: 1583 × 1100 px in 0.6 s.", and saved **Separately** both files' sizes, the front's first ("748 × 1047 px and 785 × 1100 px"); for corner shots, "Corner sheet downloaded: 314 × 314 px in 0.2 s." or "4 corner photos downloaded: 156 × 156 px each in 0.3 s." It used to read "Exported 1074 × 1074 px in 0.4 s." for a photo, "Exported the Together image in 0.6 s." or "Exported the front and back in 0.6 s." for a pair, and "Saved the corner sheet in 0.2 s." or "Saved 4 corner shots in 0.3 s." for corner shots.
- While a share waits for **Share now**, that message says "ready", since nothing is shared yet: "Photo ready: 1074 × 1074 px in 0.4 s. Tap Share now to open the share sheet."
- When the message after a save has more to say, each sentence is a line of its own: what was saved, then "WEBP isn’t supported by this browser, so it was saved as PNG." and "Tap Share now to open the share sheet." when they apply. On a phone the three together, for a pair or for corner shots, ran past three lines and were cut there, so the end of the Share now sentence was lost.
- **Copy**'s message says what was copied: "Photo copied (PNG)." or, for a pair, "Front and back copied (PNG)." It read "Copied to clipboard (PNG)."
- When something fails for a reason the app can't explain, the red message is one short line: "Detection failed.", "Export failed.", "Copy failed.", "Share failed.", "Corner shots failed." or "Couldn’t resume." It used to add the browser's own error text ("Couldn’t resume: Failed to execute 'transaction' on 'IDBDatabase'…"). The technical detail goes to the browser's console, now for a failed share too. Two failures the app can explain keep their advice and show it on its own, with no "Export failed:" before it: "The logo isn’t loaded. Open the Overlay step and add it again." (it said "The overlay image isn’t loaded.") and "The photo isn’t loaded after the last export. Tap Front or Back to switch sides, then switch back."
- Export's **Tips** no longer end with "An edits file is small. Re-open the same photo, load it, and the export is identical." The hint under **Save edits** and **Load edits** already says it.
- In **Corner shots**, when the close-ups can't be made from a card whose corners are otherwise usable, the size line gives the reason: "Sheet · the card is too small" (or "4 photos · …") when that is why, and "Sheet · fix the corners in Perspective first" for anything else. **Share corners** and **Download corners** are greyed out. The line used to say "the card is too small" whatever the reason, and the buttons stayed live: a tap saved nothing and showed a red message, sometimes in technical words ("Transform is not invertible.").
- **Share corners** is shown or hidden as Export's **Share** is, each time the screen updates, and **Download corners** is the red button only while it is hidden. It used to be decided once, when the app started, so a browser that became able to share files afterwards showed **Share** but never **Share corners**.
- On a phone with a keyboard, Enter and Space on the options tab (the tab with the up arrow on the controls' top edge) open the step's options, as a tap does. The keys used to do nothing there.
- A tap on a control that lies under the options tab's touch area (the end of Rotate's angle, the tops of Export's **Size** and **Format** choices) now reaches the control while the controls are still fading in too: in the first tenth of a second after a step change, and after a tap on **Straighten** or **Flip**. It used to open the step's options instead.
- On Rotate, closing the angle's text box with no number in it (empty, letters, or a decimal point or minus sign alone) keeps the angle as it was and adds no undo step, whether you tap **Done**, press Enter, tap somewhere else or change step. It used to set the angle to 0.0°.
- Rotate and Crop each fit the photo their own way, whichever you open first: Rotate with 24 px of space around it, Crop with 36 px. They used to share the fit of whichever was opened first, so Crop's photo could sit 12 px closer to the edges than usual, or Rotate's 12 px further in. A photo you have zoomed or moved stays as you left it from one to the other, until **Fit**.
- A tap or a press on the photo during which the finger shifts by a few pixels (4 or fewer) no longer counts as a drag. It used to move the photo by that much, so on a phone **Fit** showed after what was only a tap, and after such a tap on Crop, Rotate kept Crop's wider space around the photo. A real drag moves the photo as before.

### Security
- The photo name read from an edits file is shown in the **Load edits** message with any line break, other control character or text-direction mark replaced by a space, so a crafted file can't add a line to the message or turn its words round.

## [1.9.0] - 2026-11-10

### Added
- **Front + back pairs.** On the Export step, **Add back** keeps the photo you're on as the card's front and opens the photo picker for its back, which then goes through every step like any photo. While a pair is open:
  - a **Front | Back** switch in the header takes you to the other side on the step you're on (Crop on the back opens Crop on the front), with its own edits and its own Undo and Redo;
  - **×** in the header ends the pair; a card over the photo, like the Resume question, asks which side to keep as a single photo;
  - both sides are cropped to the 5:7 card shape, and **Swap** turns both at once;
  - format, size and the other export settings apply to both sides;
  - **Open**, a dropped photo or a pasted photo asks, on the same kind of card, whether to start a new photo (ending the pair) or replace the side you're on. Tap outside a card to cancel.

  Export saves the pair **Together** (one image: portrait cards side by side, front on the left; landscape cards stacked, front on top; a thin divider between them and no border) or **Separately** (two files, `-front` and `-back`, each the same as exporting that side on its own). The choice is a dropdown beside Format and Size, and it's remembered. With Together chosen, the photo area shows the joined image before you save it. Each side keeps its own levels and logo in both. Share puts every file in one share sheet. **Next card →** shows once the pair is saved. Resume brings the whole pair back. On the phone, Open and Preview show only their icons while a pair is open, to make room in the header.
- **Corner shots** on the Export step, under More options: close-ups of the card's four corners, for condition photos in listings and posts. Save them as one 2×2 sheet (the first choice) or as four photos, with **Share corners** or **Download corners**, in a box of their own so they don't read as the main export's buttons. Each corner is cut from your original photo at its own resolution, framed like your export, with the same levels and no logo. Four small previews show the framing, and the readout shows the size, so you can judge whether to use the shot or take a closer one. When the sheet (or each photo) would come out under 2000 px, Share and Download first ask **Upscale to 2000 px?**: Yes enlarges and sharpens the corners so the file is a 2000 px square, No keeps the photo's own resolution. Until you export, a **Corner shots** button sits beside **Add back** (full width while a pair is open) and opens More options at the group; once you've exported, **Next card →** takes its place.
- **Upscale to 2000 px?** on the main export too. When the crop is smaller than the chosen Size, **Download**, **Share** and **Copy** first ask on a card over the photo: Yes enlarges the export to the Size (bicubic, then sharpened; a logo goes on afterwards, unsharpened), No saves the crop at its own resolution, as before. The readout's "full crop, not upscaled" tells you the question is coming; Original never asks. A pair asks once, for the file it saves: Together's joined image is fitted so its long edge is exactly the Size, and Separately's two files each get the Size.
- An app icon: a red P and a white 1 on black. It shows in browser tabs and bookmarks, and on the iPhone home screen when you use **Add to Home Screen**.
- The app version is shown at the bottom of More options on the Export step, so a phone can read it when reporting a problem, with a line above it giving the photo as the app received it: its pixel size, type, file size and name. On an iPhone that can differ from what Photos stores. The README says how to report one.

### Changed
- On the Export step, **Edits** under More options now sits in a box of its own, like Corner shots, so its buttons are set apart from the export settings.
- **More options** on every step is now a full-width button with a chevron, the same shape as the buttons above it, instead of a small muted line, with a little space above it. While it's open it turns red with the chevron pointing up, so you can see what expanded the panel. The phone's control area is 8 px taller to make room, so the photo is 8 px shorter on every step.
- Tests: four more sample photos, the front and back of a landscape card in a labelled one-touch and of a raw portrait card, both on white, with hand-placed corners. They're the pair and corner-shot cases the tests and the acceptance script now use. Nothing in the app changes.
- Two long functions (the geometry pipeline and the start of every touch) were split into named steps, and a new self-test pins the geometry's results so a future change can't move them unnoticed. Nothing you see changes; exports are identical.

### Security
- More link settings are kept inside safe ranges: the detection blur, support radius, vote spread and refinement sample count, the card size and the Rotate grid spacing. Before this, a crafted link could set one of them so high that the page stopped responding.
- A resumed session's stored step and photo name are checked more strictly before they're used.

## [1.8.0] - 2026-10-31

### Added
- **Next card →** on the Export step. Once the photo is exported (Download, Copy or a finished Share), it opens the photo picker for the next card. The new photo starts as one opened with **Open**: the same crop preset and export settings, no levels, and your saved logo offered. The button hides again if you change anything that would change the exported image. While it shows, it takes the place of any export note (such as the unapplied-levels warning), which comes back with your next change.

### Changed
- On the Perspective step, **Tap to seed** is now **Tap to find card**, and it takes two taps: the button, then the card. Detection runs as soon as you tap the card, and one Undo puts the corners back. The **Detect** and **Clear seed** buttons are gone, and no marker is left on the photo. While it's waiting for your tap you can still drag and pinch the photo; tap the button again to cancel.
- Tests: twelve more sample photos (raw cards, flat on dark and busy mats, cards on stands) with hand-placed corners. The detection check now holds every photo to its own measured baseline, so nothing that detects well today can quietly break, and it prints a scoreboard of how many photos are found. Nothing in the app changes.

### Fixed
- Corner detection now finds cards with faint edges, such as a black card on a black mat. When the first pick looks doubtful, detection takes a second, more sensitive look at the edges and keeps whichever result it's more sure of. Photos it already detected confidently are unchanged.
- **Auto** on the Levels step could give the whole photo a color cast when the darkest part of the photo was strongly colored, such as a blue slab label (which turned the photo yellow). Auto's black point now uses only near-neutral dark areas, and sets no black point when there are none. Its white point is unchanged.

## [1.7.0] - 2026-10-30

### Added
- Contributor docs: `docs/architecture.md` (how the app is built, the edits-file format) and `tests/README.md` (how to run the tests and what each one guards).
- Two privacy checks in `node tests/selftest.js`: sample photos may not carry a GPS location, and the published files may not contain private network addresses or local paths.
- The project's Claude Code setup is now in the repository (`CLAUDE.md`, `.claude/`): path-scoped rules, the verify / UAT / release workflows, and hooks. It doesn't change the app.
- A check in `node tests/selftest.js` that the engine's built-in defaults match `CONFIG`.

### Changed
- The code was rewritten for readability: whole-word names, one statement per line, short lines, and a comment on every function, following a written code style (`.claude/rules/code-style.md`) that `node tests/selftest.js` now checks. Nothing you see in the app changes; exports are pixel-identical to before.
- The Overlay step's button reads **Add logo** (then **Replace logo**) instead of **Upload**. Nothing is ever uploaded; the logo stays on your device.

### Fixed
- On the Overlay step, an empty "saved logo" thumbnail (a broken image next to **Use saved overlay**) no longer shows when no logo has been saved.

### Security
- Links can no longer lift the app's safety limits. URL settings that size images, memory or work (the preview size, the 16.7 MP export cap, the 5 MB logo limit and others) only accept values inside a safe range, and memory and size caps can only be lowered. Before this, a crafted link could make the app look broken or run a phone out of memory.
- Edits files are size-checked (8 MB at most) before they're read, and the photo name and size they carry are checked before any message shows them. Long names are cut short in messages and in the Resume prompt. A malformed crop in an edits file now gives the usual "reset" notice instead of failing silently.

## [1.6.0] - 2026-10-28

A security and best-practices release. No new features.

### Security
- Links can no longer inject content or load scripts. URL settings now accept only existing number and on/off settings (for example `?detect.cannyHigh=90`); text, lists and anything else in a link is ignored. Before this, a crafted link could add markup to the page or load a script from elsewhere.
- Edits files are checked field by field before they're used. A malformed field is reset to its default (with a notice) and unknown fields are ignored. Before this, a crafted edits file could add markup to the Export step. The same checks apply to resumed sessions and remembered settings, and an embedded logo has the same type and 5 MB limits as an upload.
- The interface no longer builds HTML from text; controls and readouts are created as page elements.
- A Content Security Policy allows only the site's own scripts and styles, with the engine worker as the one `blob:` exception, so even a future mistake can't run outside code. A no-referrer policy is set too.
- `SECURITY.md`: what's stored on your device and how to report a problem privately.

### Removed
- The **Listing preset** button on the Export step. It repeated what the Crop step and the size setting already do. A new photo still starts at 1:1, fit to card, 2000 px, JPEG 0.92.
- The optional OpenCV.js detector (`?detect.opencv.enabled=1`). It was off by default, little used, and the app's only outside resource. The app now has no external dependencies at all.

### Changed
- Tests: two new engine self-tests (link settings, edits-file checks), two new structural checks (no HTML-from-text or eval in the code; a strict Content Security Policy with nothing inline or off-site), and regression R14 (real edits pass the edits-file check unchanged, and every state field has a rule). The regression script can also be loaded as a script, since the policy blocks `eval`.

## [1.5.0] - 2026-10-28

### Added
- **Overlay** step, between Levels and Export: put a logo or watermark on the photo.
  - Upload a PNG, WebP, JPG or SVG (up to 5 MB), or drop or paste one while on the step. Transparency is kept.
  - It starts centered at a quarter of the photo width. Drag it, resize it with a corner handle or a pinch, use the on-screen arrows and − +, or tap one of nine rings on the photo to snap it to a corner, the middle of a side, or the center. Opacity is adjustable.
  - On this step the photo stays framed as in Crop: every touch goes to the logo.
  - Placement is stored relative to the final cropped photo, so the logo lands in the same spot at every export size, and stays inside the photo if the crop changes.
  - The logo is merged into the exported image (and Share / Copy), after Levels, which never changes its colors.
  - The last logo and its last-used placement are kept in the browser. On the next photo, **Use saved overlay** applies it in one tap; **Delete saved overlay** forgets it.
  - Edits files include the logo, so loading one rebuilds the export exactly.
- Regression checks for the overlay: compositing with alpha, opacity, resolution independence, edits round-trip, and an unchanged export without an overlay.

### Changed
- Start fresh (on the resume prompt) clears the photo session only; the saved logo stays.
- Line endings are kept as LF on every OS (`.gitattributes`).

## [1.4.0] - 2026-10-28

### Changed
- The code is split out of the single `index.html` into `css/app.css`, `js/config.js`, `js/engine.js`, and nine interface modules in `js/app/`. There are no behavior changes. It still has no build step or dependencies, and still works opened from disk.
- `tests/selftest.js` also checks module boundaries: every cross-module name goes through the shared namespace, and no module uses an undeclared name.
- Asset links carry the app version (`?v=`), so browsers pick up new files right after a release.
- **Copy** is hidden where the browser can't copy images to the clipboard (pages not on HTTPS), instead of showing as a greyed-out button. On those pages Export shows just Download, matching how Share already behaved.

### Fixed
- On wide screens (desktop), the Crop step showed only the first few aspect presets. The phone-only sideways-scrolling row also applied there, with no visible scrollbar. Presets now wrap onto more lines on wide screens and still scroll sideways on phones.

## [1.3.3] - 2026-10-28

### Added
- **Share** button on Export, with the share-sheet icon. It appears only where the browser can share files, which requires HTTPS. On iPhone, Save Image puts the export straight into Photos without leaving the app.

### Changed
- **Download** is always a plain download on every device. It's the main button when Share isn't available.
- Saving edits always downloads the JSON file.

## [1.3.2] - 2026-10-28

### Changed
- Crop presets follow the card's orientation after Perspective and Rotate. A portrait card gets portrait crops, and the preset labels show the ratio in use (4:5, 2:3, 9:16, 5:7 card; or 5:4, 3:2, 16:9, 7:5 card).
- **Swap** switches to the other orientation and keeps it across presets; swapping back follows the card again.
- Edits files record the crop orientation. Files saved by earlier versions load with the orientation they were saved with.

## [1.3.1] - 2026-10-28

### Added
- **Resume:** the last photo and its edits (including an unapplied Levels draft and the current step) are kept on the device. After a reload or a closed tab, the start screen offers **Resume** or **Start fresh**. Nothing is uploaded.

### Fixed
- On iOS Safari, exporting replaced the app with the image, and going back lost all edits.

## [1.3.0] - 2026-10-28

### Changed
- Phone layout: every step uses the same layout (photo, a fixed-height control area, then the action bar), so the photo no longer changes size between steps and is larger than before.
- The bottom tab bar is replaced by a step menu: the first action-bar button (e.g. `Crop ▾`) lists all five steps.
- Each step shows only its everyday controls; the rest are under **More options**, which expands the control area. Hints moved there too, and status messages appear only when something needs attention.
- Levels is a single row: **Auto · White · Black · Clear**, with the picked colors shown in the buttons. One Clear resets both points; Clear then Apply removes levels.
- Compare is now press and hold on the photo (or hold C).
- Export format and size are dropdowns; quality moved to More options. The output readout notes when a small crop isn't upscaled.
- Nudge arrows are ordered ▲ ▼ ◀ ▶, and the magnifier stays up for 4 s after the last nudge. Touching anything else hides it.

### Removed
- The separate Clear buttons for white and black, "Remove levels", and the "unapplied changes" message. The step's dot and the Apply button show unapplied changes.

## [1.2.0] - 2026-10-26

### Added
- **Preview** button: shows the corrected card full-size.
- Double-tap a handle to zoom in on it; double-tap again to fit.
- On-screen nudge arrows for phones, with hold-to-repeat.
- Per-step action bar with a next-step button (Rotate →, Crop →…).
- **More options** sections for less-used controls.

### Changed
- Phone-first layout: one-row header, step tabs in a bottom bar, and a shorter controls panel for a bigger photo.
- On touch screens, the magnifier pins to the top corner away from your finger instead of sitting under it.
- "Next candidate" is now **Candidate n/3**.

### Fixed
- On iOS, pressing and holding a handle started text selection and the magnifier bubble.

## [1.1.0] - 2026-10-24

### Changed
- Renamed from "Card Photo Straightener" to **P1Hunt Card Finisher**. No behavior changes.

## [1.0.0] - 2026-10-24

### Added
- Automatic card corner detection, with a **Candidate** button for the next-best pick, an optional tap-to-seed hint and an optional OpenCV.js detector.
- Perspective correction with a **Flatten** slider (squared-up to fully flat 5:7).
- Rotate: 90° turns, flips and fine rotation.
- Crop with aspect presets and **Fit to card**.
- **Levels**: white and black droppers, Auto, compare, and a draft that's applied on demand.
- Export to JPEG, PNG or WebP at preset sizes, rendered from the full-resolution original; copy to clipboard.
- Undo / redo, save / load edits, keyboard shortcuts, and settings remembered between visits.
- Engine self-tests and sample-photo regression tests.
