---
title: How to Get and Use a Sefaria API key
excerpt: Create a free API key in Developer Settings on Sefaria.org.
deprecated: false
hidden: false
metadata:
  robots: index
---
An API key identifies your project when it sends requests to the Sefaria API. Keys are free. You'll need a Sefaria account; if you don't have one, [create a free account](https://www.sefaria.org/register) first.

[>> Learn more about creating a free Sefaria account](https://help.sefaria.org/hc/en-us/articles/20234119662236-How-to-Create-a-Sefaria-Account)

### <br />Step 1: Opening Developer Settings

1. Sign in to [Sefaria.org](https://www.sefaria.org).
2. Open the menu in the top bar and select **Settings**.
3. Select the **Developer Settings** tab.
4. Select **Get started**.

You can also go straight to [sefaria.org/settings/developer.](https://www.sefaria.org/settings/developer)

### <br />Step 2: Confirming Your Email (email and password accounts only)

If you signed in with Google or Apple, skip to Step 3.

1. Select **Send confirmation link**. We'll email a link to the address on your account.
2. Open the email and click the link. The link works for 3 days.
3. Developer Settings proceeds to the next step on its own.

Didn't get the email? Check your spam folder, or select **Resend link**. To use a different address, change it in **Account Settings** first.

### <br />Step 3: Adding Personal Information

1. Select the option that best describes you: **Very technical**, **Somewhat technical**, or **Not technical**. This is the only required question.
2. Optional: Add a few words about yourself.
3. Optional: Add another email address. This is the address that will receive emails about your keys and projects, so it helps if your Sefaria account is linked to a personal address.
4. Optional: Sign up for the developer newsletter or join our Discord community.
5. Select **Continue**.

### <br />Step 4: Adding Your Project

A project is the app, website, or tool you're building. Each key belongs to a single project.

1. **Enter a Project name** \*required
2. Optional: add your **Organization**.
3. Required: Select **What are you building?**
4. Required: **Write a Short description**, up to 150 characters \*required
5. Optional: add your project's **Website**. You need it to limit a key to your site (see Step 5).
6. Select **Continue**.

_Please note: projects can't be moved to another Sefaria account later._

### <br />Step 5: Creating Your Key

1. Give your key a name, such as "Production" or "My website".
2. Decide whether to turn on **Limit this key to \[your website]**
   1. **On** if the key goes in your web page's code, where anyone can see it. The key will then work only on your website and its subdomains.
   2. **Off** if the key goes in a server, a script, a mobile app or an AI tool.
3. Select **Create key.**

You'll return to Developer Settings, with your new key highlighted. You can change the website limit at any time.

### <br />Step 6: Copying and Using Your Key

1. In your project's key list, select **Copy** next to the key or select **Show** to see the whole key.
2. Add the key to every request your project sends, in the x-api-key header:

`curl -H "x-api-key: YOUR_API_KEY" "`[`https://www.sefaria.org/api/v3/texts/Genesis.1.1`](https://www.sefaria.org/api/v3/texts/Genesis.1.1)`"`

<br />Sefaria keys start with `sfr_`.

## <br />Managing Your Projects & Keys

The following are some of the most common ways to manage or otherwise work with your API keys:

- **To add a project**: Select **New project**. You can have up to 10 projects.

* **To add a key**: Select **Add key** on a project. Each project can have up to five keys.
* **To edit a project**: Select **Edit project details**.
* **To delete a key**: Select the delete icon next to the key in question. Anything using that key stops working right away, and this can't be undone.
* **To delete a project**: Open **Edit project details&#x20;**&#x61;nd select **Delete this project**. All its keys stop working right away.
* **To replace a lost or leaked key**: Delete the key in question, create a new one, then update your project.<br />

## Share your project with us!

Built something with Sefaria? Select **Publish project** on your project. Our team reviews each submission, and approved projects appear on the Powered by Sefaria site.

## Need help?

Read the [API key FAQ](https://developers.sefaria.org/docs/faqs-api-keys-for-building-with-sefarias-data), visit developers.sefaria.org, or email [developers@sefaria.org](mailto:developers@sefaria.org).

<br />