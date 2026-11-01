# PORT-PROJ-002 — Import both approved Kartikaris screenshots

**Status:** READY FOR LOCAL BINARY TRANSFER — no user art review required.
**Website branch:** `preview/projects-page` (do not touch `master`).
**Source on Mintbase:** `~/Documents/GitHub/Kartikaris-Unity/PortfolioCaptures/PhotoSession/`.

## Approved images and output paths

- Folded photo: `kartikaris_alt2_folded_02.png` -> `assets/img/projects/kartikaris_folded.webp`
- Deployed 30-degree photo: `kartikaris_alt2_unfolded_30deg.png` -> `assets/img/projects/kartikaris_deployed_30deg.webp`

Both are real 1600×900 Unity captures and explicitly approved for the public-facing Projects page. Use them exactly, without cropping, invented effects, or upscaling. Create high-quality WebP (suggest `quality=84`) via Pillow or ImageMagick at original native dimensions. The user has also shared the exact same two source PNGs as conversation uploads.

## Work

1. In the **website repository only**, check out `preview/projects-page` and pull safely. Confirm working tree clean and original images readable. Do not start or modify a gameplay repository or a photo capture task.
2. Copy/convert the two approved source PNGs into the above `assets/img/projects/` paths, preserving original aspect and pixels. For the deployed shot, use exactly the **30° elevated** cannon photo, not the fully vertical alternate.
3. Replace the two `<div class="projects-image-pending">` elements in `projects.html` with these two real `<img>` tags, inside existing `<figure>` elements. Preserve their current order and natural text captions:

   ```html
   <img class="img-fluid" loading="lazy" width="1600" height="900"
        src="assets/img/projects/kartikaris_folded.webp"
        alt="Kartikaris mech in a procedural forest with the artillery cannon folded for travel">
   <img class="img-fluid" loading="lazy" width="1600" height="900"
        src="assets/img/projects/kartikaris_deployed_30deg.webp"
        alt="Kartikaris mech with its artillery cannon deployed and aimed thirty degrees above horizontal">
   ```

4. Ensure **both directions of page navigation work**:
   - `index.html` has an independent `Projects` link inside the `#filters` row, **without a `data-filter` attribute**. `assets/js/main.js` has been updated so Isotope only intercepts `#filters a[data-filter]`. Verify clicking Projects actually opens `projects.html` and the original Web/Mobile/Desktop filtering still works.
   - `projects.html` header uses a direct **Games** link to `index.html`, alongside an active Projects item. Preserve standard footer and contacts.
5. Check responsive desktop/mobile layout, all image paths, actual binary decodability and normal site links. **No subjective image review** is needed; the user already approved both source captures.
6. Commit and push binary images plus the small `projects.html` update to **`preview/projects-page` only**, report the exact commit and paths. Do NOT merge to `master`, publish the website, or modify the images/other screenshots without explicit permission.

## Codex prompt

```text
In Shikirashi/Shikirashi.github.io on branch preview/projects-page, read tasks/PORT-KARTIKARIS-ASSET-IMPORT.md. This is a mechanical website asset transfer, not a photo session or visual art review. Use the approved local original screenshots in ~/Documents/GitHub/Kartikaris-Unity/PortfolioCaptures/PhotoSession/ to create same-resolution high-quality WebP photos, put them under assets/img/projects/ and replace the corresponding HTML pending-image slots. Confirm that Games and Projects tabs navigate both ways and that normal Games filters still work after the JS fix. Check links/asset dimensions. Commit and push to preview/projects-page ONLY, not master. Don't spend Codex usage analyzing aesthetics; don't modify game repo. Stop and report.
```
