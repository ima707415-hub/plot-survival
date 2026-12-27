# OMILL — Netlify starter

An English, neon Geometry Dash-inspired static website for the Omega Mentally Impossible Level List.

## Files
- `index.html` — single-page site with Home, Main List, Extended List, Rules and Submission sections.
- `style.css` — responsive neon-purple theme.
- `script.js` — list rendering, search and mobile navigation.
- `assets/omill-mark.svg` — favicon.

## Deploy to Netlify
1. Unzip the project.
2. Open Netlify and choose **Add new site → Deploy manually**.
3. Drag the `OMILL` folder (the folder containing `index.html`) into the deploy area.
4. After deployment, open the generated site URL and test the navigation and form.

You can also push the folder to a GitHub repository and import that repository into Netlify for automatic deployments.

## Netlify Forms
The submission form uses Netlify Forms markup (`data-netlify="true"`). Netlify detects forms at deploy time. After deploying, check **Site configuration → Forms** (or the Forms section in your Netlify dashboard) to confirm form detection and enable form notifications if desired. Test with a real deployed form; local preview submissions will not be stored by Netlify.

## Adding reviewed levels
Open `script.js` and add objects to `levels.main` or `levels.extended`, for example:

```js
main: [
  {
    rank: 1,
    name: "Example Level",
    creator: "Example Creator",
    id: "12345678",
    status: "VERIFIED"
  }
]
```

Only add entries after the OMILL team has reviewed the evidence. The sample format is not an endorsement of any actual level.

## Important project note
A claim that something is impossible for *any conceivable bot* is not practically verifiable. Publish a clear, fixed model of Geometry Dash mechanics, allowed inputs and bot capabilities, and evaluate submissions against that model. Keep statuses such as `PENDING`, `UNDER REVIEW` and `VERIFIED` distinct.
