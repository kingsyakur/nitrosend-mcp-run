# Customising a Nitrosend gallery email and sending it over MCP

- **Accounts:** v0: none. I opened the public v0 gallery page without signing in, and v0 was used only to browse and pick the design. Nitrosend: new free account, created during this run.
- **Design:** "The Big Reveal" (editor URL `https://app.nitrosend.com/try/templates/launch_announcement`, ID `launch_announcement`). Saved to the account as template 32198.
- **What I changed:**
  - Eyebrow text: "Kopi Syakur".
  - Body copy: "Our new house blend is here: Gayo arabica from Aceh, roasted fresh in small batches every week. Order before Friday and we ship it free anywhere in Java."
  - Button label: "Order the blend".
  - Button link: https://github.com/kingsyakur.
  - Button colour: coffee brown `#6f4e37`.
- **MCP client:** Glama MCP Inspector (web, glama.ai/mcp/inspector, proxy mode, OAuth 2.0 with dynamic client registration), connected to `https://api.nitrosend.com/mcp`. Version: the hosted build current on 2026-12-03. Model: none. The Inspector calls tools directly, and the calls were scripted by an AI agent (Devin).
- **MCP calls:**
  - `nitro_manage_domains` with `prepare_brand_subdomain` (`kopisyakur`), which gave the sender `hello@kopisyakur.nitrosend.net`.
  - `nitro_query` with `templates`, which returned template 32198.
  - `nitro_send_message` (email, to proof@dogfood.nitrosend.net, subject "Our new Gayo house blend is here", template_id 32198, idempotency key `kopisyakur-bigreveal-001`). Sent 11:03 UTC, message 7152620.
- **Timeline (UTC, 2026-12-03):** gallery opened about 10:30. Design edited 10:35-10:45. Account signup finished and template saved 10:59. MCP connected 11:01. Sent 11:03. Receipt 11:03 (runx.ai notarised 11:03:09; email arrived a few minutes later). About 33 minutes in total.
- **Slowest step:** account signup. Saving the edited design needs an account, and the verification link goes to the owner's inbox, so the run waited about 25 minutes for it.
- **Suggestion:** let the editor save a design and send one proof email before the email address is verified, then ask for verification before any send to real recipients. That would take out the longest wait. Also, the saved template is flagged "physical address required" with no link to the brand setting from the editor.
