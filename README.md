# CreativeSite Margin & Markup Calculator

A standalone, client-side calculator for small businesses and service providers. The interface is in Polish; amounts are in PLN.

**[Live calculator PRO](https://creativesite.pl/kalkulator-marzy-i-narzutu.html)** · **[Embeddable widget configurator](https://creativesite.pl/kalkulator-marzy-na-strone.html)** · [Polska dokumentacja](README.pl.md)

## Features

- Calculate profit, margin and markup from a selling price.
- Calculate the price needed for a target margin, markup or unit profit.
- Include additional unit costs, discounts, VAT, percentage commissions (net or gross basis) and fixed fees.
- Calculate total profit for a quantity of identical items or services.
- View break-even price and revenue breakdown; copy the results.
- Light and dark themes, three accent colors and optional CreativeSite credit.

## Getting started

Download `index.html` and open it in a modern browser, or serve it on any static HTTPS host. No build step, external libraries, account or server-side code is required. Clipboard functionality may require HTTPS and browser permission.

## Configuration

Optional URL parameters:

| Parameter | Values |
| --- | --- |
| `theme` | `light`, `dark` |
| `accent` | `green`, `blue`, `slate` |
| `mode` | `price`, `margin`, `markup`, `profit` |
| `advanced` | `0`, `1` |
| `credit` | `0`, `1` |

Example: `index.html?theme=dark&accent=blue&advanced=1&mode=margin`

To embed the calculator, use the [widget configurator](https://creativesite.pl/kalkulator-marzy-na-strone.html), or host your own copy and place it in an iframe. When embedding a copy on your own host, use its own URL and adjust the frame height to fit the content. The widget can report its height using `postMessage`; parent pages should validate the source and origin before acting on messages.

## Calculation notes

Margin = profit / net revenue. Markup = profit / full cost, including applicable fees. VAT affects the gross selling price and gross-based commissions. Results are indicative and exclude income tax and omitted costs. A selling price for a target is rounded up to the next cent where needed.

Example: cost PLN 100, selling price PLN 150, no discount or fees → profit PLN 50, margin 33.33%, markup 50%.

For multiple distinct products and PDF/CSV export, use the separate [PRO calculator](https://creativesite.pl/kalkulator-marzy-i-narzutu.html).

## Privacy

The standalone calculator runs locally in the browser. It contains no analytics, external libraries or network calls to transmit the amounts entered. If embedded, it can send its frame height (not calculation inputs) to the parent window. A hosting provider may record ordinary access logs.

## Feedback

Use GitHub Issues to report bugs or suggest features. Please do not include confidential business data.

Developed by [CreativeSite.pl](https://creativesite.pl/).
