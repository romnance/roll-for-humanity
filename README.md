# Roll for Humanity

A one-page dice game about AI risk. Roll a twenty-sided die and draw one of 20 scenario cards on how advanced AI could go wrong. Each card has a short story, its source, rough odds and the safety work that could prevent it.

Live site: https://romnance.github.io/roll-for-humanity/

## How it works

- `index.html` is the whole site: markup, styles, script and card data in one file. There is no build step.
- `og.png` is the preview image shown when the link is shared.
- The 20 cards live in the `C` array in the script. Card order sets the odds: within a bucket the first card gets 30% of that bucket's risk and the last gets 10%.
- The headlines that load the die live in the `H` array. Each row is date, bucket (0 to 3), effect (+1 raises, -1 eases), summary, source name and link. Update the "Gathered" date in the page text when you change them.

## Run it locally

Open `index.html` in a browser.

## Sources

Every card links its own source. The odds are a rough split of published expert estimates, explained at the bottom of the page.
