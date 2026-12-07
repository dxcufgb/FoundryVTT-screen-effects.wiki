# Effects

One effect for every D&D 5e and 2024 condition, plus low HP, dying and dead.

| Condition | On screen | Moves |
| --- | --- | --- |
| Low HP | Red vignette and draining colour, stronger the lower the HP | Heartbeat, faster as HP drops |
| Blinded | Darkness swallows the screen; only a dim, blurred smear survives in the middle | Murk drifting through |
| Charmed | Rosy haze at the edges, richer colours | Hearts drifting inward toward the charmer |
| Deafened | Colour drains, slight blur | Broken sound rings spread out and die away |
| Exhaustion | Worse with every level: 1 darker edges and draining colour; 2 eyelids rest lowered; 3 they sag shut now and then; 4 the world blurs and sways; 5 blinks close almost fully; 6 barely conscious, almost black | Slower, heavier breathing; blinks come more often and take longer to recover from at each level |
| Frightened | Red and black edges, dark tendrils reaching in | Heartbeat throb, the view jolts with each beat |
| Grappled | Shadowy fingers gripping both sides of the screen | Slow squeezes |
| Incapacitated | Grey, blurred, dazed | Faint spiral arms turning |
| Invisible | Cool, glassy shimmer, glints at the edges | Rippling heat-haze bands |
| Paralyzed | A great rune circle locked over the screen, drained colour | Violet crackles snap at the edges |
| Petrified | Cracked stone creeping in from every edge, grey world | The stone grinds forward and back, grit falls |
| Poisoned | Sickly green tint and edges, toxic vapour | Nauseous sway, bubbles drifting in |
| Prone | The far side of the map darkens out of reach, dust at the bottom | Dust hanging in the air |
| Restrained | Web strands across the corners | The strands tremble as you strain |
| Stunned | White-gold edges, throbbing blur | White flashes; four rings of stars of different sizes circle just inside the screen edges at different speeds and directions |
| Unconscious | Heavy eyelids over a dim, blurred world | Eyelids flutter, faint dream lights drift past |
| Dying (0 HP) | As unconscious, with a failing red heartbeat | Beats faster with each failed death save |
| Dead | Eyes closed, black and grey | Still |

Effects combine (for example poisoned at low HP). The low HP effect starts at the **Low HP threshold (%)** in [Settings](Settings).

## Whose effects you see

- **Whose effects:** the token you have selected. With several selected, the one you selected last. With none selected, your assigned character (players only; the GM has no assigned-character fallback). Only tokens you own count.
- The GM sees no effects unless they turn on **Show effects to the GM** in [Settings](Settings) (then for the token the GM selects).

## On the screen

- The effects sit over the game canvas and under Foundry's windows, stop at the sidebar (running under its tabs), and never block clicks.
- Made for a top-down map: effects close in from the screen edges or lie flat over the map, and Foundry's own canvas is never moved, so clicking, dragging and measuring work as normal.
- Drawn in code (CSS for Low HP, animated 2D canvases for the conditions): no images to download. With **Reduce motion** each effect shows as a still frame.

## Turning single effects off

Use **Choose effects** in [Settings](Settings) to turn single effects on or off and preview each one.
