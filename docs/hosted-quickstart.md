# Add Portfolio AI to your site

Run the assistant in your own Vercel project and add one script to your existing portfolio. Basic Setup uses keyword search to answer with excerpts from your published pages and links to the sources. It starts with model generation and question logging off and requires no model API key or database. Builds and chat use Vercel resources. [Vercel hosting notes](integration.md#vercel-hobby-setup)

## 1. Deploy the assistant

Your portfolio must have a public HTTPS domain and allow custom scripts and embedded frames. Indexable pages need to open at their own URLs and show their content in a `<main>` element. Discovery uses same-site links and sitemaps. [Source requirements and limits](integration.md#knowledge-sources)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvincentlow02%2Fportfolio-ai-source-kit%2Ftree%2Frelease-v1.2.3&project-name=portfolio-ai-assistant&repository-name=portfolio-ai-assistant&env=PORTFOLIO_SITE_ORIGIN&envDescription=Enter%20your%20final%20public%20HTTPS%20portfolio%20origin%2C%20with%20no%20page%20path.)

Choose your Vercel scope and create the repository when prompted. Set `PORTFOLIO_SITE_ORIGIN` to your portfolio’s final public HTTPS origin, for example `https://www.example.com`. Include `www` if the bare domain redirects there. Leave out the page path, port, query and fragment. The button uses [release v1.2.3](https://github.com/vincentlow02/portfolio-ai-source-kit/releases/tag/v1.2.3).

If your portfolio lives at `https://example.com/portfolio`, use `https://example.com` as the origin. Set `PORTFOLIO_SOURCE_PATHS` to the exact public pages you want, such as `/portfolio,/portfolio/work`. Use each page’s final path, including its trailing slash if applicable. Configure both variables on the assistant project before building the curated snapshot. If the first build ran with discovery, set the path list on the project and redeploy before embedding. [Vercel environment variables](https://vercel.com/docs/environment-variables/managing-environment-variables) · [Source selection](integration.md#knowledge-sources)

## 2. Test the first citation

1. Open `/setup` on the assistant’s public project domain. Check the connected site, indexed paths and snapshot date. Basic shows **Keyword** and **Model Off**.
2. Select **Test your assistant**. Ask about a specific detail on an indexed page using a phrase from that page, such as the name of a project or method.
3. Expand **Sources** and open the citation. Check that the linked page contains the detail returned by the assistant.

[View the setup screen from the fictional Orbit Garden example](https://raw.githubusercontent.com/vincentlow02/portfolio-ai-source-kit/8964f6b4be2a18164acbcdc28e2c429eb2ff1ade/hosted-setup.png).

Keyword search works best when the question shares words with the published source. If a page is missing, check that it opens without a login, is linked or listed in your sitemap, and allows indexing. Publish changes to your site first, then redeploy the assistant and check `/setup` again. [Hosted troubleshooting](integration.md#hosted-setup)

## 3. Add the widget to your portfolio

In the assistant project, [configure the per-IP Firewall rule](security.md#limit-public-chat-requests) for production `POST /api/preview` before sharing public chat. From `/setup`, select **Copy embed code** and add it to your site’s custom code or before the closing `</body>` tag.

Publish your site. In a private browser window, visit the final portfolio URL, open the widget, repeat your question and follow the citation. The portfolio needs to allow scripts and frames from the assistant’s domain, and visitors need access to that domain.

When portfolio content changes, rebuild the assistant after the publish to update its snapshot. [Automatic refresh](integration.md#automatic-knowledge-refresh) · [Hybrid retrieval and hosting limits](integration.md#hosting-limits-and-retrieval) · [Generated answers and optional logging](advanced-setup.md)
