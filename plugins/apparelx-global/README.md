# ApparelX Global

![ApparelX](assets/logo.png)

This plugin connects AI apps such as Claude, ChatGPT and Codex to the ApparelX Materials Catalog for the ApparelX Global store (www.apparel-x.com). ApparelX is a B2B marketplace for apparel materials that ships from Japan to about 50 countries. Search and compare about 25,000 fabrics, linings, interlinings, buttons, zippers, tapes and other trims in 12 languages. ApparelX members sign in on the ApparelX website to check their company's prices, stock and estimated shipping dates, add materials to a private AI bag and continue to the ApparelX checkout, where they confirm and pay.

Companies in Japan should use the [ApparelX (Japan)](../apparelx/) plugin (www.apparelx.jp, prices in Japanese yen).

## What is inside

- A connection to the ApparelX Materials Catalog (remote MCP server over HTTPS): `https://www.apparel-x.com/catalog_mcp.php`
  - Tools that work without signing in: search, item details, compare, similar items, catalog vocabulary, and links that add materials to a bag
  - Tools for signed-in members: your company's prices, stock and estimated shipping, member search, favorites and purchased items, buying options, sample request drafts, your AI bag (read, add, change quantities, remove, add from a past order), subtotal, order drafts, and your order history and status
- Four skills
  - `find-materials`: narrow down by category, composition, weight, width, hand feel and color, relax filters when nothing matches, compare and find alternatives
  - `bag-to-order`: buying options, prices and stock, the AI bag, the subtotal and the ApparelX checkout
  - `reorder-and-status`: shipments, tracking and documents, and reorders from past orders
  - `source-from-spec`: candidates for each part of a garment from a spec sheet, quantities, and one bag for everything

## Install

- Claude (claude.ai, Claude Desktop, Cowork and Claude Code): install from the Claude directory. In Claude Code you can also run:

```
/plugin install apparelx-global --marketplace apparelx/ai-plugins
```

- ChatGPT and Codex: install from the plugin directory.

## Requirements

- Searching and comparing need no account.
- Prices, stock, the AI bag and orders need an ApparelX business account. You sign in on the ApparelX website (password, Google, Apple, Microsoft or passkey), confirm a second verification step and allow the connection.
- In Claude Code, open `/mcp`, choose `apparelx-global` and sign in.

## How your data is handled

- The plugin runs no code on your computer. Your AI app sends tool calls (search conditions, item numbers, quantities and so on) to the ApparelX MCP server and receives the results. Your conversation is not sent to ApparelX.
- Your password never goes to the AI app. The AI can read only what you can see on ApparelX.
- The AI can write only to your own AI bag, which only you can see. Nothing is ordered or paid until you confirm on ApparelX, and the AI cannot approve orders.
- ApparelX records tool calls (tool name, result and time; the call arguments are deleted after 90 days). Your company administrator can see and stop your company's connections under My Account, AI Connections.
- See the [Privacy Policy](https://www.apparel-x.com/guide/privacypolicy), the [Terms and Conditions](https://www.apparel-x.com/guide/termsandconditions) and [Use ApparelX from AI apps](https://www.apparel-x.com/ai_guide.php).

## Support

Contact [ApparelX support](https://www.apparel-x.com/support.php). Please do not post order or account details in public places.

## License

[Apache License 2.0](LICENSE). The ApparelX name and logo are not licensed under it ([NOTICE](NOTICE)).
