---
name: verify
description: Check a Flows change in the running app, not only with types and lint. Use after changing a screen, component, token or the research page, and when the user types /verify.
---

# Verify a change

1. **Code checks.** `npx tsc --noEmit`, `npm run lint`, `npm run build`.
2. **Server.** Desktop app: `preview_start` when `.claude/launch.json` has a config for it. Cloud or terminal: `npm run dev` in the background and open the page with Playwright. The app is on `http://localhost:3000`.
3. **Look at the change itself** at widths 1440 and 375, in light and dark theme where the app has both:
   - no horizontal scroll, no clipped text;
   - browser console without errors;
   - hover, focus and keyboard work on whatever was touched.
4. **Report** what was opened and checked, with a desktop and a mobile screenshot of the changed place. Name anything that could not be checked.
