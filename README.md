# Digital Clicker

Start with one bit per click. Spend your first 15 bits on a GPU Rig to double your click output, or save 40 for an ASIC Rig that earns bits while you play.

## Play locally

Download and extract the repository, then open `index.html` in a browser. Keep `game.js`, `ui.js`, and `styles.css` in the same folder. No build step is required.

## Build your first setup

1. Press **Tap Core** to generate bits. Watch **Per Click** and **Per Second** to see what each upgrade changes.
2. Add a **Server Rack** to increase both rates. Each purchase raises the price of the next one.
3. Try **Shrink Inner Loop** to speed up automatic production, or **Recursive Learning** to double your earnings.

The game saves progress in your browser every five seconds. **Reset Run** asks for confirmation before clearing your progress.

## How it works

[game.js](./game.js) defines upgrade prices, production, and saves. [ui.js](./ui.js) handles the upgrade panel, counters, and click effects.
