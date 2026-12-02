# Portfolio AI Source Kit

**Add source-linked Q&A to your existing portfolio.**

Give visitors a way to ask about your work and open the pages behind the answers. The kit indexes public pages from your site and adds a chat widget through one script. Basic Setup starts with keyword search and cited excerpts, with no model API key or database required.

[See it in action](#see-it-in-action) · [Deploy your own](#basic-setup) · [Install in Next.js](#nextjs-installation)

## See it in action

![Portfolio AI chat showing the Orbit Garden seating question, its answer about twelve visitors, and the expanded source](https://raw.githubusercontent.com/vincentlow02/portfolio-ai-source-kit/8964f6b4be2a18164acbcdc28e2c429eb2ff1ade/keyword-chat.png)

In this capture from the fictional Orbit Garden test portfolio, Keyword mode finds an excerpt and links to the project notes.

[Watch the interaction](https://raw.githubusercontent.com/vincentlow02/portfolio-ai-source-kit/8964f6b4be2a18164acbcdc28e2c429eb2ff1ade/keyword-interaction.gif) · [View the example source](tests/fixtures/mock-hosted-sources.cjs) · [Try the fictional Atlas example locally](docs/integration.md#example-and-tests)


## Get started

### Basic setup

Use this path if you already have a **public HTTPS portfolio** that lets you add custom scripts and embed an iframe. The assistant runs in a separate project in your Vercel account.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvincentlow02%2Fportfolio-ai-source-kit%2Ftree%2Frelease-v1.2.3&project-name=portfolio-ai-assistant&repository-name=portfolio-ai-assistant&env=PORTFOLIO_SITE_ORIGIN&envDescription=Enter%20your%20final%20public%20HTTPS%20portfolio%20origin%2C%20with%20no%20page%20path.)

1. **Deploy.** Create the assistant project and set `PORTFOLIO_SITE_ORIGIN` to your final public origin, such as `https://www.example.com`. Match the browser address, including `www`, and omit the page path.
2. **Verify.** Open `/setup` on the assistant domain, check the indexed pages, select **Test your assistant**, and ask about a fact on an indexed page. Open the citation to check its source.
3. **Embed.** [Set the public chat rate limit](docs/security.md#limit-public-chat-requests), then copy the script from `/setup` into your portfolio’s custom code or before `</body>`. Publish and repeat the test in a private browser window on your actual portfolio.

The button deploys [v1.2.3](https://github.com/vincentlow02/portfolio-ai-source-kit/releases/tag/v1.2.3). For portfolios in a subdirectory, source selection, or a widget that fails to load, follow the [Hosted quickstart](docs/hosted-quickstart.md).

### Next.js installation

Use the native React panel and server routes in a Next.js App Router portfolio when you want to own the integration in your app. The tested baseline is Node 24, Next.js 16, and React 19.

From your app root, review the [registry file targets](registry.json) and run the pinned installer.

```sh
npx -y shadcn@4.23.0 add 'vincentlow02/portfolio-ai-source-kit/portfolio-ai#v1.2.3'
```

Then follow the installed `.portfolio-ai/SETUP.md` to connect the panel, approve sources, and run local checks. See [manual installation and upgrades](docs/integration.md#install-into-an-existing-host) and [UI customization](components/portfolio-chat/UI_CUSTOMIZATION.md).

## Choose how it answers

- **Keyword excerpts** are the Basic default. The assistant finds matching passages and links to their original pages.
- **Hybrid excerpts** combine keywords with local embeddings for semantic matching. They require a rebuild and can increase artifact size and cold-start time. [Retrieval settings and limits](docs/integration.md#hosting-limits-and-retrieval)
- **Generated answers** optionally use a compatible provider to synthesize selected public passages. The Advanced Hosted workflow requires a model API key and uses Supabase for shared quota. When generation is unavailable and usable evidence exists, Hosted can return a cited excerpt. [Advanced Hosted setup](docs/advanced-setup.md)

Basic and Hybrid excerpt modes make no model API calls. Your hosting and build usage is subject to your hosting plan. Hosted question logging is off by default and can be enabled separately. [Cost controls and logging](docs/security.md)

## Documentation

- [Hosted quickstart](docs/hosted-quickstart.md) for deployment, the first cited reply, and embedding.
- [Integration and operations](docs/integration.md) for source selection, knowledge refresh, native installation, and local development.
- [Advanced Hosted setup](docs/advanced-setup.md) for generated answers, optional logging, and staged deployment.
- [Architecture](docs/architecture.md) · [Evaluation and troubleshooting](docs/evaluation.md) · [Security and deployment](docs/security.md)

## Project links

[Releases and source downloads](https://github.com/vincentlow02/portfolio-ai-source-kit/releases) · [Issues and contributions](CONTRIBUTING.md) · [Private vulnerability reporting](SECURITY.md)

The kit and fictional example are available under the [MIT License](LICENSE). [Third-party notices](THIRD_PARTY_NOTICES.md)
