---
title: 'FAQs: API Keys for Building With Sefaria’s Data'
excerpt: >-
  Developers can now create a free API key to use when building with Sefaria’s
  data. Here’s what you need to know.
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
Dec 13, 2026 — Sefaria’s API powers dozens of apps, websites, classroom tools, and research projects. Now, with the introduction of API keys, our team can understand how you’re using our data so we can support you and keep the Sefaria Library running smoothly.

<br />Below are answers to some common questions about API keys and how to use them.

### Basic Information

**What is an API key?** An API key is a unique identifier for your project. Your app will need to include it with each request it sends to the Sefaria API so we know which project the request comes from.

**Why is Sefaria introducing API keys?** API keys help us to understand how Sefaria's data is used, support the people building with it, and keep the Sefaria Library reliable for everyone. When we know who's building what, we can reach you with updates that matter to your project.

**Does it cost anything?** No. Sefaria's data remains free, as it always has been. API keys are free access tokens, not paywalls.

**When and where can I get one?** Starting December 14, 2026, you can get a free API key by accessing the new Developer Settings page on Sefaria.org. Find more details about how to set up your API key in the ‘How to Get and Use a Key’ section below.

### What Changes and When

**Do I need a key right now?&#x20;**&#x4E;ot yet. As of December 2026, the only API endpoint that requires a key for use is the [Semantic Search endpoint](https://developers.sefaria.org/reference/post-knn-search). All other requests without a key are still accepted, and your existing projects will continue to run. Therefore, you don't need to change anything today.

That said, all requests will eventually require a key, with limits increasing over the coming months. We will send you an email update before major restrictions are imposed, so keep an eye on your inbox. The best way to stay in the know is to [subscribe to our Developers’ Digest](https://sefaria.activehosted.com/f/46).

**Will I need a key eventually?** Yes. In2027, we will begin requiring a free API key to use Sefaria's API. We recommend creating one well before then to ensure your project continues to work as expected.

**Will there be usage limits?&#x20;**&#x49;n 2027, we'll gradually introduce usage limits for requests made without a key. We'll let you know before anything changes, so watch your inbox and our [Sefaria Developer Discord Community.](https://sefaria.formstack.com/forms/sefaria_developer_discord_community)

**Does this affect the Sefaria MCP server?** No. The Sefaria MCP server stays open, and you don't need a key to use it.

### How to Get and Use a Key

**How do I get a key?** Sign in to [Sefaria.org](https://www.sefaria.org/), go to Settings, and open the Developer Settings tab. Set up your profile, add your project, and create your key. It takes a few minutes. Once you’ve created a key, locate the place where the project calls Sefaria and add the key to every request in a header named `x-api-key`.&#x20;

Nothing else in the request changes. The address, the parameters, and the responses all stay the same. For more details, see our step-by-step guide: [How to Get and Use a Sefaria API key](https://developers.sefaria.org/docs/how-to-get-and-use-a-sefaria-api-key).<br /><br />**Do I need a Sefaria account?** Yes. If you don't have one, [create a free account](https://www.sefaria.org/register) first; it only takes a few minutes. If you sign in with an email and password, we'll ask you to confirm your email address. If you sign in with Google or Apple, you can skip that step.

**How do I use my key?** Add it to every request your project sends to the Sefaria API, in the `x-api-key` header. Full details are in [this how-to article](https://developers.sefaria.org/docs/how-to-get-and-use-a-sefaria-api-key).

**Can I have more than one key?** Yes. You can create up to 10 projects and up to 5 keys per project. Need more? Email us at [developers@sefaria.org](mailto:developers@sefaria.org).

**What constitutes a project?&#x20;**&#x41; project is defined as an app, website, or tool built on Sefaria’s data. Each key belongs to one project, so we can tell your projects apart. Projects can't be moved to another Sefaria account, so create them in the account you plan to keep.

**My colleague and I work on the same project. Can we share it?&#x20;**&#x4E;ot yet. Each project has one owner.

### How to Keep Your Key Safe

**My project runs in the browser. Can people see my key?** Yes. If your key is in your web page's code, anyone can find it. To add a layer of protection, add your website to your project and turn on "Limit to website" for that specific key. A limited key works only on your website and its subdomains, which makes it more difficult for others to take. For the highest level of security, we recommend you add a proxy server to your project to fully obfuscate the key.

**When should I leave "Limit to website" off?** Leave "Limit to website" off when your key runs on a server, a script, a mobile app, or an AI tool. A limited key only works from your specific website, so it would stop those requests.

**What if my key is lost or leaked?&#x20;**&#x44;elete it in Developer Settings and create a new one. A deleted key stops working immediately, so replace any requests associated with your project with the new key. You can do this in the same way you added the initial key.

### How to Share Your Project With Sefaria

**Can I tell Sefaria about my project?&#x20;**&#x50;lease do! In Developer Settings (in your Sefaria account profile), choose Publish project. Our team reviews every submission, and approved projects appear on the Powered by Sefaria site. You don't need an API key to publish a project.

**What are the benefits of telling Sefaria about my project?** We love learning how our data supports Torah innovation. When you tell us about your project, we can share qualifying projects with others on our [Powered by Sefaria site](https://powered-by.sefaria.org/) and better understand how to support your work. Sometimes, we also highlight certain projects in our [Developers’ Digest](https://sefaria.activehosted.com/f/46).

**Can I tell Sefaria about my project even if it doesn’t rely on the API?&#x20;**&#x59;es! We’re proud to share qualifying projects using any of Sefaria’s tools, data, or digital assets. Our team reviews every submission, and approved projects appear on the [Powered by Sefaria site](https://powered-by.sefaria.org/).

**I need the full Library, not individual requests. What should I use?&#x20;**&#x49;f you need bulk texts, use our [free data export ](https://github.com/Sefaria/Sefaria-Export)instead of downloading via the API.

### <br />Need help?

Visit [developers.sefaria.org](https://developers.sefaria.org), email us at [developers@sefaria.org](mailto:developers@sefaria.org), or j[oin the Sefaria Developer Discord Community](https://sefaria.formstack.com/forms/sefaria_developer_discord_community). We'd love to hear what you're building.

Happy building! The Developers on Sefaria Team

<br />

<br />
