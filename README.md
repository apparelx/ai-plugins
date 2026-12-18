# ApparelX plugins for AI apps

Official plugins that connect AI apps such as Claude, ChatGPT and Codex to [ApparelX](https://www.apparelx.jp/), the B2B marketplace for apparel materials: fabrics, linings, interlinings, buttons, zippers, tapes and other trims.

| Plugin | Store | MCP server | Skills written in |
| --- | --- | --- | --- |
| [`apparelx`](plugins/apparelx/) | ApparelX Japan (www.apparelx.jp, prices in Japanese yen) | `https://www.apparelx.jp/catalog_mcp.php` | Japanese |
| [`apparelx-global`](plugins/apparelx-global/) | ApparelX Global (www.apparel-x.com, about 50 countries) | `https://www.apparel-x.com/catalog_mcp.php` | English |

Choose the plugin of the store where your company's ApparelX account is. The two plugins have the same tools and skills; the stores differ in currency, checkout, terms and the range of items.

Each plugin contains:

- A connection to the ApparelX Materials Catalog, a remote MCP server on the ApparelX website. Anyone can search and compare materials. ApparelX members sign in on ApparelX (OAuth) to check their company's prices and stock, use a private AI bag and prepare orders. Orders are always confirmed by the member on the ApparelX website.
- Four skills: finding materials, from the bag to the order, reorders and order status, and sourcing materials from a spec sheet.

The plugins run no code on your computer and need no API keys.

## Install

Claude (claude.ai, Claude Desktop, Cowork and Claude Code): install from the Claude directory. In Claude Code you can also add this repository as a marketplace:

```
claude plugin marketplace add apparelx/ai-plugins
claude plugin install apparelx@apparelx
```

Use `apparelx-global@apparelx` for the Global store.

ChatGPT and Codex: install from the plugin directory. In Codex you can also add this repository as a marketplace:

```
codex plugin marketplace add apparelx/ai-plugins
```

Without a plugin, you can add the MCP server URL above as a custom connector. See [Use ApparelX from AI apps](https://www.apparel-x.com/ai_guide.php) ([日本語](https://www.apparelx.jp/ai_guide.php)).

## Privacy and security

- Your ApparelX password never goes to the AI app. You sign in on the ApparelX website.
- The AI reads only what you can see on ApparelX and writes only to your own AI bag. Nothing is ordered or paid until you confirm on ApparelX, and the AI cannot approve orders.
- ApparelX records tool calls. See the [privacy policy](https://www.apparel-x.com/guide/privacypolicy) ([日本語](https://www.apparelx.jp/guide/privacypolicy)).
- To report a security issue, see [SECURITY.md](SECURITY.md).

## Support

[ApparelX support](https://www.apparel-x.com/support.php) ([日本語](https://www.apparelx.jp/support.php)). Please do not post order or account details in public issues.

## License

[Apache License 2.0](LICENSE). The ApparelX name and logo are not licensed under it (see Section 6 of the License and [NOTICE](NOTICE)).

---

## 日本語

ApparelX(アパレル資材の B2B のサイト)の資材カタログを、Claude・ChatGPT・Codex などの AI のアプリから使うための公式のプラグインです。国内版(www.apparelx.jp・円)は [`apparelx`](plugins/apparelx/)、海外版(www.apparel-x.com)は [`apparelx-global`](plugins/apparelx-global/) をお使いください。御社の ApparelX のアカウントがあるサイトのほうを選びます。

探す・比べるのはログインなしでできます。価格・在庫・AI のバッグ・注文の下書きは、ApparelX の会員が ApparelX の画面でログインした後に使えます。注文は、いつも会員が ApparelX の画面で確定します。
