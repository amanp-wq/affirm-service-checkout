# Affirm Service Checkout (No existing cart)

This tiny project gives you a **single page** with a **Pay with Affirm** button for a services business. It uses **Netlify serverless functions** and Affirm's **Direct API**.

## What you need

1. An **Affirm merchant account** with **sandbox API keys** (from the Merchant Portal).
2. A **Netlify** account (free).
3. No code changes required beyond pasting your keys and site URL.

> ⚠️ While this works well for services, some Affirm accounts enforce a `shipping` object. In this demo we include **billing only**. If your Affirm account requires shipping, add a `shipping` object in `create-checkout.js` similar to the billing one, or contact your Affirm rep to allow non-shipping services.

## One-time setup (10–20 minutes)

1. **Download** this folder as a ZIP and unzip it.
2. Create a **new GitHub repo** and push these files (or drag & drop this folder into GitHub's web UI).
3. In **Netlify** → *Add new site* → *Import from Git*, connect your repo.
4. After Netlify creates the site, open **Site settings → Environment variables** and add:

   - `AFFIRM_PUBLIC_KEY` = your sandbox public key  
   - `AFFIRM_PRIVATE_KEY` = your sandbox private key  
   - `AFFIRM_MODE` = `sandbox`  
   - `PUBLIC_BASE_URL` = the full URL of your Netlify site (copy from the site overview page, e.g. `https://yourname.netlify.app`)  
   - (Optional) `AUTO_CAPTURE` = `true` to capture immediately after authorization

5. **Deploy** (Netlify builds automatically). If needed, click **Trigger deploy → Clear cache and deploy site**.

6. In the Affirm **Merchant Portal**, whitelist your domain (if required) and ensure your account is enabled for **Direct API / Transactions API**.

## Try it

1. Visit your site’s `/` page.
2. Fill in the service and amount.
3. Click **Pay with Affirm**. You’ll be redirected to the **Affirm sandbox**.
4. Complete checkout (Affirm shows test instructions, e.g., a test PIN).
5. You’ll be redirected back to `/confirm?checkout_token=...`. The function will **authorize** (and optionally **capture**) the transaction and show the transaction ID.

## Go live

1. Change the env var `AFFIRM_MODE` to `live`.
2. Replace your sandbox keys with **live** keys in Netlify’s env vars.
3. Re-deploy the site.
4. Run one required **test transaction** as Affirm requests, then ask your Affirm rep to switch you to production if needed.

## Where is the code that talks to Affirm?

- `netlify/functions/create-checkout.js`: builds the **Checkout Object** and calls **Affirm Direct** endpoint. Returns a redirect URL.
- `netlify/functions/confirm.js`: receives `checkout_token` and calls **Transactions API** to **authorize** (and optionally **capture**) the transaction.

## Customizing

- Update the form fields and styling in `index.html`.
- Add your logo and service descriptions.
- Save successful orders to your own system by extending `confirm.js` (e.g., write to Airtable or another API).

## Troubleshooting

- **Missing redirect URL from Affirm** – check your API keys and that `public_api_key` is present in the checkout object.
- **400/401 from Affirm** – most often incorrect keys or not using the sandbox domain.
- **Affirm requires shipping** – add a `shipping` object mirroring `billing` or ask your Affirm contact to allow non-shipping services.
- **Not seeing the confirm page** – ensure `PUBLIC_BASE_URL` exactly matches your Netlify site URL.
