# 3Chat Customer Growth

[中文](README.md) · [English](README.en.md) · [3Chat.ai Website](https://www.3chat.ai/?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin) · [Start Free Trial](https://app.3chat.ai/chat/login?utm_source=github&utm_medium=channel_link&utm_campaign=freetrial_entry) · [Open API Docs](https://threechatai.redocly.app/guides/getting-started?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin)

3Chat Customer Growth is an open-source plugin for DeepSeek Harness. Run customer outreach across Instagram, Facebook Messenger, and WhatsApp from DeepSeek Harness. Review customer context, prepare personalized messages, and send through connected 3Chat channels after your confirmation. When customers reply, your configured 3Chat Agent can continue the conversation 24/7, answer questions, handle objections, and guide the next step or hand off to a person. Access and actions follow your organization’s 3Chat permissions.

## From customer insight to the next conversation

Suppose you want to reconnect with customers who recently made an inquiry:

1. **Find the audience:** describe the period and filters, then review customers and their recent conversation context.
2. **Prepare outreach:** ask DeepSeek Harness to summarize concerns and draft messages using the product information and campaign materials you supply.
3. **Confirm and send:** review recipients, sender account, channel, content, and attachments. For a batch, follow its progress and individual results.
4. **Continue the conversation:** when customers reply through a connected channel, its configured 3Chat Agent responds using your knowledge and business rules, with human handoff where needed.

You receive customer analysis you can act on, message drafts, and execution results. Assess purchases and bookings against your actual business records.

## How the parts work together

| Role | Responsibility |
|---|---|
| DeepSeek Harness | Interpret your goal, review context, analyze concerns, draft content, and orchestrate plugin tools. |
| This plugin | Connect DSH to 3Chat customer, conversation, group, attachment, and messaging capabilities, including authorization and tool calls. |
| 3Chat platform and Agent | Supply customer data and channel execution; an Agent configured in 3Chat handles incoming replies. |

**Prepare your 3Chat organization/workspace, channels, and Agent reply capabilities before connecting the plugin.** Plugin authorization and reply reception are separate setup steps. See the [usage guide](docs/usage.en.md).

## Try it in chat

> What new clients did I get yesterday?

> Draft a follow-up message for Ms. Lin.

> Send this event photo and introduction to Mr. Zhang.

These demonstrate discovery, drafting, and sending. Revise a draft before sending and confirm the recipient and final content. Choose between customers with the same name, and continue tracking a batch in the same conversation.

## Get started

Use the official 0.2.1-rc.2 or newer version of [**DeepSeek Harness**](https://www.deepseek.com/harness/) and a **3Chat organization account** with customer access and channel sending permissions.

1. Prepare your workspace and connect channels at [3Chat Global](https://www.3chat.ai/?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin). For autonomous reception, configure the channel’s Agent, knowledge, and human handoff rules.
2. Open DSH **Plugins → Add plugin**, paste the [full repository URL](https://github.com/3ChatAI-NCT/3chatai-deepseek-harness-plugin), then install and enable it:

   ```text
   https://github.com/3ChatAI-NCT/3chatai-deepseek-harness-plugin
   ```
3. Open “3Chat Customer Growth,” select “Connect 3Chat,” and authorize the intended organization account in your browser.
4. Return to chat. Start by finding a known customer and preparing a follow-up draft.

Install the 3Chat plugin by entering the repository URL above in **Plugins → Add plugin**. Enable it and authorize your 3Chat account to access customer operations directly in DeepSeek Harness conversations. To upgrade, uninstall and reinstall using the same URL. The [Release archive](https://github.com/3ChatAI-NCT/3chatai-deepseek-harness-plugin/releases/latest/download/3chat-customer-growth.tgz) remains an alternative. See the [development guide](docs/development.en.md) to build locally.

The DSH interface language selects the service: Chinese uses the domestic service; other languages use the global service. Each service requires its own authorization. Uploads and sends also require DSH approval for that execution. Customer and channel access follow your organization’s grant.

## Learn more

- [Usage guide](docs/usage.en.md): workspace and reply setup, a complete outreach example, and common connection or sending questions.
- [Development guide](docs/development.en.md): source builds, host compatibility, tool interfaces, and community listing preparation.

The plugin currently supports customer, conversation, and group discovery; context retrieval; attachments; individual and batch messaging; and batch status. Brand libraries, scheduled campaigns, ongoing follow-up task controls, and revenue attribution belong to the broader product roadmap. See the development guide for the current tool scope.

## Feedback and license

Report issues or suggestions through [Issues](https://github.com/3ChatAI-NCT/3chatai-deepseek-harness-plugin/issues), with reproduction steps, your DSH environment, and error messages stripped of customer information. Read the development guide before contributing code.

[Apache-2.0 license](LICENSE). Bundled dependency notices are included in the installation package.

---

## About 3Chat.ai

3Chat Customer Growth is maintained by [**3Chat.ai**](https://www.3chat.ai/?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin) (`NEW CORE TECH CO., PTE. LTD.`, Singapore) — a revenue-first **AI Sales Agent** built to close across 20+ social, messaging, and e-commerce channels (WhatsApp, Instagram, Facebook, TikTok, Shopify, WeCom, WeChat, Website & Open API).

- **Core Features:** **3Chat Agent** (24/7 multilingual closing, 5-layer customer memory via `3Chat AgentRuntime`, proactive follow-up & precision handoff), **3Chat Builder** (natural-language SOP configuration & sandbox testing), and **Customer Growth MCP** (WorkBuddy, Doubao, ChatGPT, Claude, Gemini).
- **Verified Customer Proof:** Trusted by **XPeng** (-50% operating cost, ~+50% store-visit conversion on WhatsApp in France), **Estée Lauder** (WeCom + MCP beauty retail), **SHOPLINE** (3x core productivity), **Scholff Wardrobe** (+20% unprompted store visits), **ByteDance**, **XTransfer**, **Xiaomi EV**, **Insta360**, **Gaotu**, and **iHerb**.

[Global Website (EN)](https://www.3chat.ai/?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin) · [中国官网 (中文)](https://www.3chatai.cn/?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin_cn) · [Start Free Trial](https://app.3chat.ai/chat/login?utm_source=github&utm_medium=channel_link&utm_campaign=freetrial_entry) · [Open API Docs](https://threechatai.redocly.app/guides/getting-started?utm_source=github&utm_medium=referral&utm_campaign=open_source_tools&utm_content=dsh_plugin) · [Hugging Face](https://huggingface.co/3chat) · Contact: `contact@3chat.ai`
