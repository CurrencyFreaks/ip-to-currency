# Show prices in the visitor's currency

One HTML page that finds the visitor's currency from their IP address and converts the product prices from US dollars. If the lookup fails, it shows the prices in US dollars.

## Run it

Replace `YOUR_API_KEY` in `index.html` with your [CurrencyFreaks](https://currencyfreaks.com/signup) API key and open the file in a browser. The [IP to Currency API](https://currencyfreaks.com/ip-to-currency-api) needs the Growth plan or above.

This demo keeps the key in the page, where anyone who opens it can read the key. On a public site, send the request through your own server. The guide includes a Node.js version.

Step-by-step guide: [Currency localization: detect a user's currency from IP](https://currencyfreaks.com/blog/Dynamic-Currency-Conversion)

More runnable examples, in more languages: [currencyfreaks-examples](https://github.com/CurrencyFreaks/currencyfreaks-examples)
