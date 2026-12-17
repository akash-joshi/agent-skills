# Before/After Evidence for a PR

Use this for any UI change that goes into a pull request or ticket. A reviewer who has not seen the code must be able to see what changed from the screenshot alone, without having to spot the difference.

Two plain full-page screenshots of the same screen are not evidence. The change is usually a few pixels in a big page, and nothing points at it.

## What to produce

Put all three files in the ticket's evidence folder (for example `<repo>/.artifacts/<TICKET-ID>/`). Keep that folder out of git.

- `before-after.mp4` is one recording. It plays the before stage, then the after stage, with the same data, viewport and steps.
- `before.png` and `after.png` are cropped to the changed area, with the same crop in both.
- Each stage shows the same annotations:
  - a chapter card that names the stage, for example `Before (main)` or `After (TICKET-ID)`, with one sentence on what to look at;
  - a red outline around each element that changed;
  - a red label pill, for example `<Area>: Before (main)`, placed next to the outlines so that it covers nothing important.

Outline the element that changed, not the whole component. If an unchanged neighbour helps the reader compare (for example a row that already had the icon), leave it without an outline.

## Serve both versions at the same time

A single recording needs the base code and the branch code running side by side, on two ports.

1. Serve the base commit on one port and the branch on another. Use the merge base of the branch (`git merge-base origin/main HEAD`), so that the only difference is the diff.
2. Use the same database and the same session cookie for both. Cookies are shared across ports on `localhost`, so one `state-load` covers both servers.
3. Check both URLs with `goto` before you record.

Example with a git worktree for the base and a Next.js app (swap in your own dev command):

```bash
git worktree add --detach ../<ticket>-base "$(git merge-base origin/main HEAD)"
(cd ../<ticket>-base && pnpm install --frozen-lockfile && pnpm exec next dev -p 4000 > /tmp/<ticket>-base.log 2>&1 &)
# the branch checkout serves the after stage
pnpm exec next dev -p 4001
```

If the app runs in a remote dev environment, start both servers there and forward the two ports to your machine.

Pick the ports so that `4000` is the before stage and `4001` is the after stage. Avoid port 3000, which is often taken by another dev server.

After recording, stop the extra server and remove the worktree. On a remote host, do not use `pkill -f <path>` inside the same `ssh` command: the pattern also matches the SSH shell running it, which kills the rest of the command without an error. Stop the server in one call, then run the other steps in a second call.

## Recording script

Find the locators first with `snapshot` in the CLI. Then write the script to a file and run it with `playwright-cli run-code --filename=record.js`. Keep the script next to the evidence so that the recording can be made again.

```js
async page => {
  const OUT = '/abs/path/.artifacts/TICKET-ID';
  const PATH = '/route/to/the/screen';
  const STAGES = [
    { base: 'http://localhost:4000', name: 'before', title: 'Before (main)', description: 'What is wrong here.' },
    { base: 'http://localhost:4001', name: 'after', title: 'After (TICKET-ID)', description: 'What is different now.' },
  ];
  const SIZE = { width: 1440, height: 900 };

  await page.setViewportSize(SIZE);
  await page.screencast.start({ path: `${OUT}/before-after.webm`, size: SIZE });

  for (const stage of STAGES) {
    await page.goto(`${stage.base}${PATH}`);
    // Wait for hydration. Before it, client components ignore clicks.
    await page.waitForLoadState('networkidle');
    await page.waitForTimeout(1500);

    await page.screencast.showChapter(stage.title, { description: stage.description, duration: 3000 });

    // Measure everything you need for the crop BEFORE you open a menu or dialog (see Gotchas).
    // Then do the interaction that shows the change.

    const box = await page.getByRole('option').filter({ hasText: 'Changed row' }).boundingBox();
    const outline = `<div style="position:absolute;top:${box.y}px;left:${box.x}px;width:${box.width}px;height:${box.height}px;border:2px solid #e53935;border-radius:4px;"></div>`;
    const label = `<div style="position:absolute;top:${box.y + box.height + 12}px;left:${box.x}px;padding:4px 10px;background:#e53935;color:white;border-radius:6px;font:600 14px sans-serif;white-space:nowrap;">Area: ${stage.title}</div>`;
    const overlay = await page.screencast.showOverlay(outline + label);
    await page.waitForTimeout(4000);

    // Overlays are part of the page, so they appear in the screenshot.
    await page.screenshot({ path: `${OUT}/${stage.name}.png`, clip: { x: 0, y: 0, width: 600, height: 400 } });
    await overlay.dispose();
  }

  await page.screencast.stop();
}
```

Then transcode and check the result:

```bash
ffmpeg -y -i before-after.webm -c:v libx264 -crf 18 -preset slow -pix_fmt yuv420p before-after.mp4 && rm before-after.webm
ffmpeg -loglevel error -y -ss <seconds> -i before-after.mp4 -frames:v 1 -vf scale=720:-1 frame.png
```

Open `before.png`, `after.png` and one frame from each stage before you report. Check that the outline is on the element that changed and that the label hides nothing important.

## Gotchas

- MUI marks the rest of the page `aria-hidden` while a `Select` menu, `Menu` or `Dialog` is open. Role locators outside the popup then time out. Measure the trigger field before the click.
- A script that throws leaves the screencast running. The next run then fails with `Screencast is already started`. Run `async page => { await page.screencast.stop().catch(() => {}); }` first, and delete the half-written `.webm`.
- A fresh `next dev` compiles on the first request. Load each URL once before recording, so that the video does not show a long spinner.
- Element refs from `snapshot` change between page loads, and can get a prefix (for example `f5e56`). In scripts, use role locators, not refs.
- A script that throws also leaves its undisposed overlays in the browser session, and they persist across page loads into the next recording. Stopping the screencast does not clear them. Run `playwright-cli -s=<session> close`, then open and `state-load` again before you re-record.
- `run-code` scripts have no `URL` global. Read the path with `page.url().replace(/^https?:\/\/[^/]+/, '')`.
- The screencast only writes a frame when the page repaints. An overlay you change on a static page (for example after a click that does nothing) may not show up in the video. Check the recording with a contact sheet: `ffmpeg -i before-after.mp4 -vf "fps=1,scale=400:-1,tile=6x6" -frames:v 1 sheet.png`.
