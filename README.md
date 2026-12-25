# BetterSiquijor post templates

Open [Post-Editor.html](./Post-Editor.html) in a browser. The editor works offline. It contains the church photograph, the logo, the fonts and the layout.

![Three examples showing a feature spotlight, an announcement and a community post](./Preview.png)

## Make a post

1. Choose **Feature**, **Announcement** or **General**. Each keeps a separate draft while you work.
2. Replace the example copy. Use **Clear text** for a blank post or **Use example** to restore the sample. **Undo** reverses either action until the next edit.
3. Use a short category, a headline and one helpful detail. Press Enter to choose a line break. The final headline line appears in blue. Leaving the category blank also hides the yellow icon.
4. Add a date or a short note if needed. To point to a specific page, type only the part after the domain, such as `barangays`. Check the date, facts and destination before publishing.
5. Choose **Download PNG** for a 1080 × 1080 Facebook image. Choose **Save SVG** to keep a reusable copy. Use **Open SVG** to load the copy later.

Each browser handles local storage differently. Keep an SVG for any draft you need to retain. The editor reads the saved fields inside its own SVGs. Changes made directly in a vector application stay in that application’s file and do not update the editor’s fields.

## Files

| Starting point | SVG with layers | PNG |
| --- | --- | --- |
| Empty background with the permanent branding | [Background.svg](./Background.svg) | [Background.png](./Background.png) |
| Feature spotlight | [Feature.svg](./Examples/Feature.svg) | [Feature.png](./Examples/Feature.png) |
| Announcement | [Announcement.svg](./Examples/Announcement.svg) | [Announcement.png](./Examples/Announcement.png) |
| General post with a custom category | [General.svg](./Examples/General.svg) | [General.png](./Examples/General.png) |

For a different design tool, place **Background.png** on a square canvas and lock the layer. Add your copy in the empty space. Use an example SVG if you want editable text objects. A desktop vector editor may need Lato installed to match the browser.

## Design reference

- Use the original BetterSiquijor horizontal logo at the upper left. Preserve the island outline, sun, palm, waves and wordmark.
- Retain the stone church from `SAM_7328.jpg`, the gold and white sweep, the blue sky, the faint contour lines and the layered blue footer from the church Facebook cover. The SVG embeds the photo. The editor also contains a rendered background for fast previews.
- On the 1080 px square, keep roughly 66 px of left margin. Place the category icon at (96, 228) and the label at x = 145. Use Lato Black at 30 px with 1.8 px spacing for the uppercase label.
- Set the headline in Lato Black, up to 133 px across two lines or 84 px across three. Use navy `#062360` above and blue `#0057DE` on the last line. Keep the text clear of the gold curve and cross.
- Set details in Lato Semibold at 31–41 px, color `#213B67`. Aim for three short lines. Give the final line room above the waves.
- Keep the website in white at the lower left. The optional date goes in the upper right. Omit stars, sparkles and contact buttons.
- In the SVG, the main groups are `paper-layer`, `landmark`, `waves`, `brand`, `website` and `post-copy`. The wordmark and base web address use outlines. The post copy uses live text. Lato is included under the SIL Open Font License. See [Lato license](./Lato-license.txt).
