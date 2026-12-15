# Langton's Ant War

A browser simulation of competing Langton’s ants using a canvas and TypeScript rules.

[Run the simulation](https://gabecodez.github.io/langtons_ant/)

## Run locally

Open `index.html` directly or use the [live simulation](https://gabecodez.github.io/langtons_ant/). To regenerate the checked-in browser script after editing the TypeScript, run `npx --yes --package=typescript@5.9.3 tsc --project tsconfig.json`.

## Development

`ant.ts` holds the rules and rendering, and `index.html` loads `ant.js`. Open the simulation after compiling and confirm that the ants move and leave colored trails without browser console errors.
