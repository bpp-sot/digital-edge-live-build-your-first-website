# Going Further with Cloudflare

You've built and deployed a website on GitHub Pages. This guide takes you further using Cloudflare's free tier — deploying your site to a global network, adding a dynamic visitor counter, and connecting your own domain name.


## What is Cloudflare?

Cloudflare is a web infrastructure company. Among many other things, they offer:

- **Cloudflare Pages** — website hosting, similar to GitHub Pages but with more features
- **Workers** — serverless functions that run your code without needing a server
- **KV Storage** — a simple key-value database
- **Domain Registration** — buy and manage your own domain names

All of these have generous free tiers. You won't need to pay anything to complete these exercises.


## Getting Started

1. Sign up at [dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up)
2. Verify your email address


---


## Exercise 1: Deploy Your Site to Cloudflare Pages

Cloudflare Pages connects directly to your GitHub repository. Whenever you push changes, your site is automatically rebuilt and deployed to Cloudflare's global network.

1. In the Cloudflare dashboard, go to **Workers & Pages**
2. Click **Create** then **Pages** then **Connect to Git**
3. Authorise Cloudflare to access your GitHub account
4. Select your website repository
5. Configure the build settings:
   - **Framework preset**: Jekyll
   - **Build command**: `jekyll build`
   - **Build output directory**: `_site`
6. Click **Save and Deploy**

Your site will be available at `https://YOUR-PROJECT.pages.dev` within a few minutes.

**Why bother when GitHub Pages already works?** Cloudflare Pages gives you faster global delivery (your site is cached on servers around the world), preview deployments (test changes before they go live), and a foundation for adding the dynamic features below.


---


## Exercise 2: Add a Visitor Counter

This exercise introduces **serverless functions** — small pieces of code that run on Cloudflare's servers on demand, without you needing to set up or manage anything.

You'll build a simple API that counts visits to your site using **Workers** (for the code) and **KV Storage** (to remember the count between visits).


### Step 1: Create a KV Namespace

KV (Key-Value) storage is a simple database. You give it a key (like `"count"`) and it stores a value (like `"42"`).

1. In the Cloudflare dashboard, go to **Workers & Pages** then **KV**
2. Click **Create a namespace**
3. Name it `VISITS`
4. Click **Add**


### Step 2: Create a Worker

1. Go to **Workers & Pages** then **Create** then **Worker**
2. Name it `visitor-counter`
3. Click **Deploy** (we'll edit the code next)
4. Click **Edit code** and replace everything with:

```javascript
export default {
  async fetch(request, env) {
    // Handle CORS preflight requests so browsers
    // allow your site to call this worker
    if (request.method === "OPTIONS") {
      return new Response(null, {
        headers: {
          "Access-Control-Allow-Origin": "*",
          "Access-Control-Allow-Methods": "GET",
        },
      });
    }

    // Get the current count from KV storage (or start at 0)
    const current = await env.VISITS.get("count");
    const count = (parseInt(current) || 0) + 1;

    // Save the updated count back to KV storage
    await env.VISITS.put("count", count.toString());

    // Send the count back as JSON
    return new Response(JSON.stringify({ visits: count }), {
      headers: {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*",
      },
    });
  },
};
```

5. Click **Save and Deploy**

Take a moment to read through the code. Every line has a comment explaining what it does. This is a complete serverless function — it reads from a database, updates it, and returns a response. No server setup, no hosting configuration, no maintenance.


### Step 3: Connect KV Storage to Your Worker

The Worker needs permission to access your KV namespace.

1. Go to your Worker's **Settings** then **Bindings**
2. Click **Add** then **KV Namespace**
3. Set the **Variable name** to `VISITS` (this must match `env.VISITS` in the code)
4. Select the `VISITS` namespace you created earlier
5. Click **Save**


### Step 4: Test Your Worker

Visit your Worker's URL in a browser:

```
https://visitor-counter.YOUR-SUBDOMAIN.workers.dev
```

You should see something like `{"visits": 1}`. Refresh the page and the number should increase.


### Step 5: Add the Counter to Your Website

Edit your `index.md` and add this HTML snippet wherever you'd like the count to appear:

```html
<p id="visitor-count"></p>

<script>
  fetch("https://visitor-counter.YOUR-SUBDOMAIN.workers.dev")
    .then(function(response) { return response.json(); })
    .then(function(data) {
      document.getElementById("visitor-count").textContent =
        "This site has been visited " + data.visits + " times.";
    });
</script>
```

Replace `YOUR-SUBDOMAIN` with your Cloudflare Workers subdomain (you'll find this in your Workers dashboard).

**What you've just built:**

- A **serverless function** (the Worker) that runs code on demand
- A **database** (KV Storage) that persists data between requests
- An **API endpoint** that your website calls to fetch and display data

These are the same building blocks used by professional web applications at companies of all sizes.


---


## Exercise 3: Connect Your Own Domain Name

A custom domain name like `www.yourname.co.uk` makes your site feel truly yours. This is the one step that costs money — but domain names are relatively inexpensive.


### Buying a Domain

You can buy a domain directly through Cloudflare:

1. In the Cloudflare dashboard, go to **Domain Registration** then **Register Domains**
2. Search for a domain name you'd like
3. Prices vary — `.co.uk` domains are typically around £5–8 per year, `.com` around £8–10 per year
4. Complete the purchase

You can also buy domains from other registrars (like Namecheap) and point them to Cloudflare.


### Connecting to Cloudflare Pages

If you deployed your site to Cloudflare Pages in Exercise 1:

1. Go to your Cloudflare Pages project
2. Click **Custom domains** then **Set up a custom domain**
3. Enter your domain name
4. Cloudflare handles the DNS configuration automatically

Your site is now live at your own domain.


### Connecting to GitHub Pages

If you'd prefer to keep using GitHub Pages as your host:

1. In your GitHub repository, create a file called `CNAME` containing just your domain name:
   ```
   www.yourname.co.uk
   ```
2. In the Cloudflare dashboard, go to **DNS** and add a CNAME record pointing to `YOUR-USERNAME.github.io`
3. In GitHub, go to your repository's **Settings** then **Pages** and enter your custom domain

Either approach works. Using Cloudflare Pages gives you the additional benefit of serverless functions (like the visitor counter) running on the same platform.


---


## What You've Covered

Through these extension exercises, you've worked with:

- **Web hosting** — deploying a site to a global content delivery network
- **Serverless computing** — running backend code without managing servers
- **Key-value storage** — persisting data between requests
- **APIs** — building and consuming web services
- **DNS and domains** — how domain names connect to websites

These are real, in-demand skills used across the technology industry. Everything you've built here uses the same tools and platforms that professional developers work with daily.


---


## Useful Links

- [Cloudflare Pages Documentation](https://developers.cloudflare.com/pages/)
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Cloudflare KV Documentation](https://developers.cloudflare.com/kv/)
- [Cloudflare Domain Registration](https://developers.cloudflare.com/registrar/)
