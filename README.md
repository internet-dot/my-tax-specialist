# Malaysia Tax Specialist

Filing tax is daunting, and the rules keep changing.

Malaysia tax specialist helps you prepare your personal tax return. This repo has a collection of skills for AI agents to assist in filing tax return in Malaysia. The skills rely on the latest tax guidance and work through personal tax filing in a practical, step-by-step way.

Use it like you are speaking with a tax guy, not like a one-shot form filler.

> ⚠️ Malaysia Tax Specialist is not a professional tax agent. Like any AI agent, it can make mistakes, miss context, or be outdated. Question the output, validate important details, and use it at your own risk.

## Quick start

Read the [Security](#security) section, especially if you are new to AI agent.

1. Get an AI agent: [Codex](https://openai.com/codex/), [Claude Code](https://claude.com/product/claude-code), [OpenCode](https://opencode.ai/), OpenClaw.
2. Create a folder as your tax filing workspace.
3. [Install](#installation) the skills into global/workspace.
4. Put all your receipts, tax documents, supporting documents into the workspace.
5. Start your AI agent.
6. Chat away like you would talk to a human tax specialist! For more details, see [Usage](#usage).

## Installation

### Option 1: Agent Skills CLI

For most tools that support Agent Skills via `skills.sh`:

```bash
npx skills add exglade/my-tax-specialist
```

### Option 2: Claude Plugin

This repo includes a Claude Code marketplace manifest at `.claude-plugin/marketplace.json`.

Add the marketplace:

```bash
claude plugin marketplace add exglade/my-tax-specialist
```

Install the plugin:

```bash
claude plugin install my-tax-specialist@my-tax-specialist
```

Verify the marketplace is available:

```bash
claude plugin marketplace list
```

### Option 3: Codex Plugin

Codex marketplace metadata for this repo lives at `.agents/plugins/marketplace.json`. This is the Codex-specific marketplace convention used in this repo.

1. Clone the repository:

```bash
git clone https://github.com/exglade/my-tax-specialist.git
```

2. Use the repo-local Codex marketplace from that checkout.
3. Install `my-tax-specialist` from the marketplace.

### Option 4: Manual Set Up

Clone the repo and copy the contents of `skills/` into the appropriate location for your AI tool:

```bash
git clone https://github.com/exglade/my-tax-specialist.git
```

## Usage

### Mindset

- Use it like you are working with a human tax specialist, not a magic one-shot filing bot.
- Expect a guided, back-and-forth process. Good results usually come from answering follow-up questions clearly.
- Provide information progressively. Start with what you have, then fill gaps as the workflow asks for them.
- Do not assume the first output is final. Review the results carefully before using them for an actual filing.
- Treat privacy seriously. Share only what is needed, and avoid exposing unnecessary personal or tax-sensitive information.

### Examples

- `Organize my Malaysia tax filing workspace.`
- `Help me prepare my personal tax return step by step.`
- `Review my tax information like a human tax specialist and tell me what is missing.`
- `Turn my tax workpaper into a filing guide.`
- `Help me from organizing my tax documents all the way to a filing guide.`

## Security

AI agents may send your messages, files, or folder contents to online services depending on the tool you use and how it is set up. Before using Malaysia Tax Specialist with real tax data, make sure you understand where your data goes and who can access it.

### Privacy tips

- Check the tool's privacy policy and data settings. Look for whether your chats or files are stored, kept for a long time, or used to improve the product.
- Check what the agent can access before you start. Some tools can read folders, files, browser tabs, connected apps, or cloud storage.
- Share only what is needed for the current step. You do not need to give the agent everything at once.
- Hide or remove extra personal details when you can, especially IC numbers, tax numbers, bank details, home addresses, and documents that are not needed.
- Use a separate folder for tax work so you do not accidentally expose unrelated personal files.
- Be careful with screenshots. They often show more information than you expect.
- Review outputs before saving, exporting, or submitting anything. Sensitive information can appear in places you did not intend.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

See [LICENSE](./LICENSE).
