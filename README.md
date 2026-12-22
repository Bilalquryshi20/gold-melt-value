# gold-melt-value

Calculate the melt value of gold from its karat, weight, and the current spot price. It handles karat purity for 10K, 14K, 18K, 22K, 24K and custom values, weight units in grams, troy ounces and pennyweights, and returns both the pure-metal melt value and a realistic scrap payout.

The formula is simple and transparent: melt value = grams times karat divided by 24, times the spot price per troy ounce divided by 31.1035.

## Why

When you sell old jewelry, pawn shops and buyers quote a number without showing the math. This small library reproduces the calculation so you can check a quote before you sell.

## Install

Python: pip install gold-melt-value
JavaScript: npm install gold-melt-value

## Usage

Python exposes melt_value and scrap_payout. JavaScript exposes meltValue and scrapPayout. Pass the weight in grams, the karat, and the current spot price per troy ounce. Scrap payout also takes a payout percentage.

## Live web version

No install needed. The same calculation runs in the browser at SpotGoldValue:

Scrap gold calculator: https://spotgoldvalue.com/scrap-gold-calculator/

Gold jewelry calculator: https://spotgoldvalue.com/gold-jewelry-calculator/

Gold price per gram: https://spotgoldvalue.com/how-much-is-14k-gold-worth-per-gram/

## License

MIT
