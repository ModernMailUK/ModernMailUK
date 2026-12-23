# ModernMail

**Send a real letter in the UK without a printer, an envelope or a stamp.**

Upload a PDF or Word document, add the address and choose the postage. We print it, envelope it and post it, and Royal Mail delivers it. Printed, enveloped and posted by our own team in Manchester. Your letter is never passed to another printer.

[modernmail.co.uk](https://modernmail.co.uk) · [Prices](https://modernmail.co.uk/pricing) · [How it works](https://modernmail.co.uk/how-it-works)

## Post letters from your software or your AI agent

| | What it is | Where |
| --- | --- | --- |
| **REST API** | Upload, quote, order and track letters with a JSON API and webhooks. OpenAPI 3.1 spec. | [modernmail.co.uk/api](https://modernmail.co.uk/api) |
| **MCP server** | Lets an AI assistant quote, upload and post letters. Works with Claude Code, Cursor, VS Code and any MCP client. | [modernmail.co.uk/mcp](https://modernmail.co.uk/mcp) |
| **Agent skill** | `modernmail-letters`: teaches an agent to quote first, wait for your yes, then post. Open Agent Skills format. | [ModernMailUK/skills](https://github.com/ModernMailUK/skills) |
| **Zapier** | Print and post a document from a Zap, check an address, find or cancel an order. | [modernmail.co.uk/zapier](https://modernmail.co.uk/zapier) |

The MCP server is at `https://modernmail.co.uk/api/mcp` and is listed in the MCP Registry as `uk.co.modernmail/letters`.

### Install the agent skill in Claude Code

```
claude plugin marketplace add modernmailuk/skills
claude plugin install modernmail-letters@modernmail
```

### Good to know

- **Sandbox keys.** A key starting `mm_test_` runs the whole flow without printing, posting or charging anything.
- **A quote before every order.** The agent tells you the price and waits for a clear yes.
- **Your key stays yours.** Keys are read from the `MODERNMAIL_API_KEY` environment variable. The skill never asks for one in chat.
- **Delivered by Royal Mail.** 1st and 2nd Class, Signed For, Tracked 24 and 48, Special Delivery and international.

## Get in touch

Questions about the API, the MCP server or the skill: [info@modernmail.co.uk](mailto:info@modernmail.co.uk) or the [contact page](https://modernmail.co.uk/contact).

[LinkedIn](https://www.linkedin.com/company/modernmailuk) · [X](https://x.com/modernmail_uk) · [Instagram](https://www.instagram.com/modernmailuk/) · [Facebook](https://www.facebook.com/modernmailuk) · [YouTube](https://www.youtube.com/@modernmailuk)

---

ModernMail is a trading name of MODERNMAIL LIMITED, a company registered in England and Wales, based in Manchester. Our only website is modernmail.co.uk. We are not connected to other companies with a similar name.
