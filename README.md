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

No install needed. The same calculation runs in the browser at SpotGoldValue: https://spotgoldvalue.com

## Related packages

| Language | Package | What it does |
|---|---|---|
| Python | [gold-melt-value on PyPI](https://pypi.org/project/gold-melt-value/) | Melt value from weight, karat and spot price |
| JavaScript | [gold-melt-value on npm](https://www.npmjs.com/package/gold-melt-value) | The same functions for Node |
| TypeScript, Deno | [@spotgoldvalue/gold-melt-value on JSR](https://jsr.io/@spotgoldvalue/gold-melt-value) | Typed version |
| Rust | [gold-hallmark on crates.io](https://crates.io/crates/gold-hallmark), [docs](https://docs.rs/crate/gold-hallmark/latest) | Reads stamps such as 585 or 14K GF |
| Elixir | [TroyWeight guide](https://troy-weight.hexdocs.pm/readme.html) | Troy ounce, gram and pennyweight conversion |
| Java | [karat-melt on Maven Central](https://central.sonatype.com/artifact/io.github.sharon-hollander-notes/karat-melt) | Karat of a mixed melt |
| VS Code | [Jewelry Notes](https://marketplace.visualstudio.com/items?itemName=spotgoldvalue-tools.jewelry-notes) | Shows melt value when you hover over `7.4g 14K` |

Project story: [Devpost](https://devpost.com/software/gold-melt-value)

## License

MIT
