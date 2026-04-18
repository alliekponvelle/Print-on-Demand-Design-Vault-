<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 21 - Print on Demand + Design Vault | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero { background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92)); color: #fff; border-radius: 8px; padding: 34px; box-shadow: var(--shadow); position: relative; overflow: hidden; }
    .hero:after { content: ""; position: absolute; right: -78px; top: -82px; width: 260px; height: 260px; border: 2px solid rgba(217, 164, 65, 0.36); transform: rotate(20deg); }
    .eyebrow { display: inline-flex; background: rgba(217, 164, 65, 0.18); border: 1px solid rgba(217, 164, 65, 0.45); color: #ffe3a0; border-radius: 8px; padding: 7px 11px; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 900px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 880px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .button-link, .copy-button { appearance: none; border: 0; border-radius: 8px; background: var(--gold); color: #241332; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-family: inherit; font-size: 14px; font-weight: 900; line-height: 1; min-height: 42px; padding: 12px 14px; text-decoration: none; }
    .quick-links a:hover, .button-link:hover, .copy-button:hover { background: #f1c761; }
    .button-link.secondary { background: #ffffff; border: 1px solid var(--line); color: var(--violet); }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card { background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.18); border-radius: 8px; padding: 18px; min-height: 126px; }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section { margin-top: 24px; background: rgba(255, 255, 255, 0.88); border: 1px solid var(--line); border-radius: 8px; padding: 28px; box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08); }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 900px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number { width: 64px; height: 64px; border-radius: 8px; background: linear-gradient(135deg, var(--violet), var(--rose)); color: #fff; display: grid; place-items: center; font-size: 24px; font-weight: 900; box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22); }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    .warning { border-left-color: var(--rose); background: #fff0f5; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
      td { border-bottom: 0; padding: 12px 14px; }
      tr { border-bottom: 1px solid var(--line); padding: 8px 0; }
    }
  </style>
</head>
<body>
  <main class="page" id="top">
    <section class="hero">
      <span class="eyebrow">The Creator Plug Academy - Module 21</span>
      <h1>Print on Demand + Design Vault</h1>
      <p class="subtitle">
        Build a print-on-demand business without holding inventory, then create a Design Vault so you always have ready-to-use fonts, graphics, quotes, mockups, and product ideas.
      </p>
      <nav class="quick-links" aria-label="Module quick links">
        <a href="#overview">Overview</a>
        <a href="#lessons">Lessons</a>
        <a href="#platforms">Platforms</a>
        <a href="#vault">Design Vault</a>
        <a href="#listings">Listings</a>
        <a href="#marketing">Marketing</a>
        <a href="#challenge">Challenge</a>
        <a href="#sources">Sources</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>Best For</strong>Creators who want to sell physical products like shirts, mugs, totes, hoodies, stickers, journals, and wall art without inventory.</div>
        <div class="hero-card"><strong>Core Skill</strong>Choosing profitable niches, creating designs, uploading listings, optimizing SEO, and building a reusable asset vault.</div>
        <div class="hero-card"><strong>Final Outcome</strong>A POD starter stack, niche plan, Design Vault folder system, listing workflow, 30-day challenge, and launch checklist.</div>
      </div>
    </section>

    <section class="section" id="overview">
      <h2>Module Overview</h2>
      <p class="section-intro">
        Print on Demand is a business model where a creator uploads designs to physical products and only pays production costs after a customer orders. The POD company handles printing and shipping, while the creator focuses on niche research, design creation, listing optimization, and traffic.
      </p>
      <div class="two-col">
        <div class="card">
          <span class="tag">How POD Works</span>
          <ol>
            <li>Create a design.</li>
            <li>Upload it to a POD platform.</li>
            <li>Place it on products like shirts, mugs, totes, hoodies, or stickers.</li>
            <li>Publish the listing to a marketplace or connected store.</li>
            <li>Customer buys.</li>
            <li>POD platform prints and ships.</li>
            <li>You keep the difference between selling price and costs.</li>
          </ol>
        </div>
        <div class="card">
          <span class="tag">Why It Works for Creators</span>
          <ul>
            <li>No upfront inventory.</li>
            <li>No warehouse or shipping setup.</li>
            <li>Works with niche audiences and theme pages.</li>
            <li>Designs can sell repeatedly after setup.</li>
            <li>Great add-on to digital products, content pages, and email lists.</li>
          </ul>
        </div>
      </div>
      <div class="callout warning">
        <strong>Reality check:</strong> POD is not automatic money. Listings need good niche research, strong designs, keywords, mockups, and traffic.
      </div>
    </section>

    <section class="section" id="lessons">
      <h2>Full Lesson Plan</h2>
      <p class="section-intro">This curriculum teaches the full POD business model plus how to build a reusable Design Vault.</p>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. What Is Print on Demand?</a>
        <a class="lesson-link" href="#lesson-2">2. Best POD Platforms</a>
        <a class="lesson-link" href="#lesson-3">3. Choose Your Niche</a>
        <a class="lesson-link" href="#lesson-4">4. Product Types</a>
        <a class="lesson-link" href="#lesson-5">5. Design Basics</a>
        <a class="lesson-link" href="#lesson-6">6. Design Tools</a>
        <a class="lesson-link" href="#lesson-7">7. Build Your Design Vault</a>
        <a class="lesson-link" href="#lesson-8">8. Create Listings</a>
        <a class="lesson-link" href="#lesson-9">9. POD SEO</a>
        <a class="lesson-link" href="#lesson-10">10. Pricing Strategy</a>
        <a class="lesson-link" href="#lesson-11">11. Marketing</a>
        <a class="lesson-link" href="#lesson-12">12. Scaling</a>
      </div>

      <div class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lessons">1</a></div>
        <div>
          <h3>What Is Print on Demand?</h3>
          <p>
            Print on Demand lets students sell physical products without ordering inventory first. The student creates the design and listing; the POD provider prints and ships after a sale. Profit comes from the difference between the customer price and the product, printing, shipping, tax, marketplace, and processing costs.
          </p>
          <div class="script-box">Profit example:
Selling price: $28.00
Base product/print cost: $10.00
Estimated fees/shipping/taxes: varies by platform and order
Potential gross margin before all fees: $18.00

Always calculate real profit inside the platform before publishing.</div>
        </div>
      </div>

      <div class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lessons">2</a></div>
        <div>
          <h3>Best POD Platforms</h3>
          <p>Different platforms fit different goals. Students should choose based on whether they want a marketplace, their own store, or both.</p>
          <table>
            <thead><tr><th>Platform</th><th>Best For</th><th>Notes</th></tr></thead>
            <tbody>
              <tr><td>Printify</td><td>Etsy, Shopify, WooCommerce, and store-connected fulfillment.</td><td>Free plan available. Premium is listed from $39/month or $24.99/month billed annually, with product discounts and added benefits.</td></tr>
              <tr><td>Printful</td><td>Quality-focused brands and integrations with many stores.</td><td>Free to start; you pay after orders. Growth plan is available for sellers who want product discounts and extra perks.</td></tr>
              <tr><td>Redbubble</td><td>Passive marketplace uploading without managing a separate store.</td><td>Artist earnings use base price, artist margin, retail price, and may be affected by account fees.</td></tr>
              <tr><td>Amazon Merch on Demand</td><td>Amazon buyer traffic after approval.</td><td>Application-based. Royalties depend on product, selling price, taxes, and Amazon costs.</td></tr>
              <tr><td>TeePublic</td><td>Beginner-friendly marketplace testing.</td><td>Useful as a secondary marketplace for designs.</td></tr>
              <tr><td>Gelato</td><td>Global production and local fulfillment options.</td><td>Good to research for international shipping and local production needs.</td></tr>
            </tbody>
          </table>
          <div class="callout">
            <strong>Starter stack:</strong> Printify + Etsy for control and SEO, plus Redbubble or TeePublic for passive marketplace testing. Apply for Amazon Merch early if the student wants that long-term path.
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lessons">3</a></div>
        <div>
          <h3>Choose Your POD Niche</h3>
          <p>The fastest way to fail is to design for everybody. The fastest way to learn is to design for one specific type of buyer.</p>
          <div class="script-box">Niche formula:
Who is the person?
___

What do they care deeply about?
___

What would they wear, gift, display, or use proudly?
___</div>
          <table>
            <thead><tr><th>Niche</th><th>Examples</th></tr></thead>
            <tbody>
              <tr><td>Professions</td><td>nurse life, teacher humor, construction worker pride</td></tr>
              <tr><td>Hobbies</td><td>fishing, hiking, gaming, knitting, gardening</td></tr>
              <tr><td>Lifestyle identity</td><td>plant mom, dog mom, girl boss, introvert humor</td></tr>
              <tr><td>Faith</td><td>scripture tees, Christian apparel, prayer mugs</td></tr>
              <tr><td>Motivation</td><td>discipline, self-love, mindset, sobriety, confidence</td></tr>
              <tr><td>Family roles</td><td>girl dad, bonus mom, grandma gifts, auntie life</td></tr>
              <tr><td>Pets</td><td>dog breeds, cat life, pet parent humor</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lessons">4</a></div>
        <div>
          <h3>Product Types</h3>
          <p>Students should not list everything at first. Start with high-converting products, then expand once a design shows traction.</p>
          <div class="three-col">
            <div class="card"><h3>T-Shirts</h3><p>The POD backbone. Great for identity, humor, faith, hobbies, and professions.</p></div>
            <div class="card"><h3>Mugs</h3><p>Great for gifts, coffee culture, quotes, teachers, nurses, moms, and funny niches.</p></div>
            <div class="card"><h3>Tote Bags</h3><p>Strong for lifestyle, books, teachers, grocery, faith, fashion, and creators.</p></div>
            <div class="card"><h3>Hoodies</h3><p>Higher price point and strong seasonal potential.</p></div>
            <div class="card"><h3>Wall Art</h3><p>Good for home decor, motivation, faith, nursery, office, and quote niches.</p></div>
            <div class="card"><h3>Stickers</h3><p>Low-cost entry product with high shareability and gift potential.</p></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lessons">5</a></div>
        <div>
          <h3>Design Basics</h3>
          <p>Students do not need to be expert designers, but the design needs to be readable, clear, and emotionally connected to the buyer.</p>
          <ul>
            <li><strong>Readability first:</strong> if someone cannot read it quickly, simplify.</li>
            <li><strong>High contrast:</strong> test designs on light and dark mockups.</li>
            <li><strong>Simple sells:</strong> many bestsellers are phrase-first designs.</li>
            <li><strong>Emotion over information:</strong> pride, humor, belonging, faith, and identity sell.</li>
            <li><strong>Transparent backgrounds:</strong> export PNG files when required by the product.</li>
            <li><strong>Check trademarks:</strong> do not use protected names, logos, slogans, or copyrighted characters.</li>
          </ul>
        </div>
      </div>

      <div class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lessons">6</a></div>
        <div>
          <h3>Design Tools</h3>
          <table>
            <thead><tr><th>Tool</th><th>Best For</th><th>Watch Out For</th></tr></thead>
            <tbody>
              <tr><td>Canva</td><td>Text designs, mockups, simple graphics, templates.</td><td>Check Canva licensing before selling products made with Canva assets.</td></tr>
              <tr><td>Kittl</td><td>Retro, vintage, badge, and apparel-style typography.</td><td>Check commercial-use terms for assets and exports.</td></tr>
              <tr><td>Adobe Express</td><td>Clean, professional designs and quick edits.</td><td>Check license terms for included assets.</td></tr>
              <tr><td>Creative Fabrica</td><td>Fonts, SVGs, clipart, sublimation files, design packs.</td><td>Read each license and confirm POD/commercial use is allowed.</td></tr>
              <tr><td>AI Design Tools</td><td>Illustrations, patterns, concept art, ideation.</td><td>Check commercial rights, platform rules, and avoid trademark/copyright issues.</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lessons">7</a></div>
        <div>
          <h3>Build Your Design Vault</h3>
          <p>A Design Vault is a reusable library of fonts, graphics, quotes, templates, mockups, color palettes, and completed designs. It speeds up production and keeps students from starting from zero.</p>
          <div class="script-box">Design Vault/
  Fonts/
  Graphics/
    Florals/
    Animals/
    Abstract/
    Icons/
  Backgrounds/
  Quote Banks/
    Motivation/
    Faith/
    Funny/
    Business/
  Color Palettes/
  Completed Designs/
    T-Shirts/
    Mugs/
    Wall Art/
  Mockup Templates/
  PLR and Commercial-Use Assets/
    Licenses/</div>
          <div class="callout"><strong>Important:</strong> Save licenses inside the vault. A pretty asset is not useful if the student cannot prove they had commercial-use rights.</div>
        </div>
      </div>

      <div class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lessons">8</a></div>
        <div>
          <h3>Create Listings</h3>
          <p>A great design with a weak listing will struggle. Students need a clear title, strong mockups, searchable tags, accurate product details, and pricing that leaves profit.</p>
          <ol>
            <li>Upload design in the required size and file format.</li>
            <li>Choose products and color options.</li>
            <li>Create mockups that show the product clearly.</li>
            <li>Write a searchable title.</li>
            <li>Write a description with buyer, use case, product details, and gift angle.</li>
            <li>Add all available tags and keywords.</li>
            <li>Calculate price and real profit before publishing.</li>
          </ol>
        </div>
      </div>

      <div class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lessons">9</a></div>
        <div>
          <h3>POD SEO</h3>
          <p>SEO helps buyers find products on Etsy, Redbubble, and other marketplaces. Students should think like buyers, not designers.</p>
          <div class="two-col">
            <div class="card"><h3>Keyword Sources</h3><ul><li>Etsy search autocomplete</li><li>Redbubble search</li><li>competitor listing titles</li><li>eRank</li><li>Marmalead</li><li>Sale Samurai</li></ul></div>
            <div class="card"><h3>Keyword Types</h3><ul><li>niche: nurse, teacher, dog mom</li><li>product: graphic tee, mug, tote</li><li>occasion: birthday gift, graduation gift</li><li>style: vintage, funny, minimalist</li><li>audience: for moms, for runners</li></ul></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lessons">10</a></div>
        <div>
          <h3>Pricing Strategy</h3>
          <p>Price for profit, not just volume. Students need to include product cost, print cost, shipping handling, marketplace fees, transaction fees, ads, and discounts.</p>
          <table>
            <thead><tr><th>Product</th><th>Common Profit Goal</th><th>Pricing Note</th></tr></thead>
            <tbody>
              <tr><td>T-shirts</td><td>$12-$20 profit target</td><td>Depends heavily on base cost, fees, and shipping setup.</td></tr>
              <tr><td>Mugs</td><td>$8-$15 profit target</td><td>Great for gifts and impulse purchases.</td></tr>
              <tr><td>Hoodies</td><td>$20-$30 profit target</td><td>Higher ticket, stronger in colder seasons.</td></tr>
              <tr><td>Tote bags</td><td>$8-$14 profit target</td><td>Works well for lifestyle and identity niches.</td></tr>
              <tr><td>Wall art</td><td>$15-$25 profit target</td><td>Can perform well with home decor and quote niches.</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="lesson" id="lesson-11">
        <div class="lesson-number"><a href="#lessons">11</a></div>
        <div>
          <h3>Marketing Your POD Store</h3>
          <p>Products need traffic. The best traffic sources connect directly to the niche buyer.</p>
          <div class="three-col">
            <div class="card"><h3>Theme Pages</h3><p>Post mockups, design stories, and product drops to a matching niche audience.</p></div>
            <div class="card"><h3>Pinterest</h3><p>Pin every mockup with keyword-rich descriptions for evergreen search traffic.</p></div>
            <div class="card"><h3>TikTok / Reels</h3><p>Show design process, mockups, niche callouts, and product stories.</p></div>
            <div class="card"><h3>Email List</h3><p>Send new drops, seasonal designs, bundles, and discounts.</p></div>
            <div class="card"><h3>Etsy Ads</h3><p>Test small budgets only after the listing has signs of demand.</p></div>
            <div class="card"><h3>Facebook Groups</h3><p>Participate genuinely and follow group rules before sharing products.</p></div>
          </div>
        </div>
      </div>

      <div class="lesson" id="lesson-12">
        <div class="lesson-number"><a href="#lessons">12</a></div>
        <div>
          <h3>Scaling Your POD Business</h3>
          <p>Scaling comes from consistent uploading, deeper niche research, seasonal planning, platform expansion, and delegation.</p>
          <ul>
            <li>Create a weekly design upload goal.</li>
            <li>Make variations of designs that get views, clicks, or sales.</li>
            <li>Prepare seasonal designs 6-8 weeks ahead.</li>
            <li>Duplicate winners to additional platforms when allowed.</li>
            <li>Hire help for uploads, mockups, descriptions, and scheduling when the process becomes repetitive.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="platforms">
      <h2>Platform Starter Stack</h2>
      <p class="section-intro">Students should not try to master every POD platform at once. Start with one main store path and one passive marketplace path.</p>
      <div class="two-col">
        <div class="card">
          <h3>Recommended Beginner Stack</h3>
          <ul>
            <li><strong>Main path:</strong> Printify + Etsy for search traffic and pricing control.</li>
            <li><strong>Passive path:</strong> Redbubble or TeePublic for marketplace discovery.</li>
            <li><strong>Long-term path:</strong> Apply for Amazon Merch on Demand early.</li>
            <li><strong>Brand path:</strong> Shopify later when there is product proof and audience traffic.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Before Connecting Stores</h3>
          <ul class="checklist">
            <li>Business email created.</li>
            <li>Payment method ready.</li>
            <li>Return/refund policy understood.</li>
            <li>Shipping times reviewed.</li>
            <li>Product samples considered.</li>
            <li>Profit calculator checked.</li>
            <li>Brand name and niche selected.</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="section" id="vault">
      <h2>30-Day Design Vault Action Plan</h2>
      <table>
        <thead><tr><th>Week</th><th>Focus</th><th>Deliverable</th></tr></thead>
        <tbody>
          <tr><td>Week 1</td><td>Foundations: Canva/Kittl setup, 10 licensed fonts, 3 palettes, 50 quote or phrase ideas.</td><td>Starter vault folders and first phrase bank.</td></tr>
          <tr><td>Week 2</td><td>Assets: 20 commercial-use graphics/icons, 5 backgrounds, 3 design templates, 10 finished designs.</td><td>First asset library and template set.</td></tr>
          <tr><td>Week 3</td><td>Products: connect Printify/Etsy, upload first 5 designs to 3 products each, create mockups, publish listings.</td><td>First live listings.</td></tr>
          <tr><td>Week 4</td><td>Expand: create 10 more designs, upload to second platform, apply for Amazon Merch, pin products on Pinterest.</td><td>Multi-platform launch base.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="listings">
      <h2>Listing Templates</h2>
      <div class="two-col">
        <div class="card">
          <div class="copy-row"><h3>POD Listing Description</h3><button class="copy-button" type="button" data-copy-target="listing-description">Copy Template</button></div>
          <div class="script-box" id="listing-description">This ___ is made for ___ who love ___.

Product details:
- Product type: ___
- Fit/style: ___
- Material/details: ___
- Available colors/sizes: ___

Great for:
- ___
- ___
- ___

Gift idea for:
___

Please review the size chart, processing time, and shop policies before ordering.</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Title Formula</h3><button class="copy-button" type="button" data-copy-target="title-formula">Copy Formula</button></div>
          <div class="script-box" id="title-formula">[Main keyword] | [Niche phrase] | [Gift angle] | [Product type]

Example:
Funny Nurse Shirt | Nurse Life Tee | Gift for Nurses | Healthcare Worker Humor T-Shirt</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Tag Bank Worksheet</h3><button class="copy-button" type="button" data-copy-target="tag-bank">Copy Worksheet</button></div>
          <div class="script-box" id="tag-bank">Niche tags:
___

Product tags:
___

Audience tags:
___

Gift tags:
___

Style tags:
___

Occasion tags:
___</div>
        </div>
        <div class="card">
          <div class="copy-row"><h3>Design Variation Plan</h3><button class="copy-button" type="button" data-copy-target="variation-plan">Copy Plan</button></div>
          <div class="script-box" id="variation-plan">Winning design concept:
___

Variation 1: same phrase, different product:
___

Variation 2: same niche, new phrase:
___

Variation 3: same design, seasonal version:
___

Variation 4: sub-niche version:
___

Variation 5: different color/style:
___</div>
        </div>
      </div>
    </section>

    <section class="section" id="marketing">
      <h2>POD + Creator Business Connection</h2>
      <p class="section-intro">Print on Demand becomes stronger when connected to the rest of the creator ecosystem.</p>
      <table>
        <thead><tr><th>Asset</th><th>How POD Connects</th><th>Example</th></tr></thead>
        <tbody>
          <tr><td>Theme Pages</td><td>Post mockups and drops to a matching niche audience.</td><td>Faith page sells prayer mugs and scripture totes.</td></tr>
          <tr><td>Email List</td><td>Announce new drops and seasonal offers directly.</td><td>"New teacher shirts just dropped."</td></tr>
          <tr><td>Beacons / Stan Store</td><td>Add store link so every follower has a buying path.</td><td>Link in bio routes to Etsy, Shopify, or product collection.</td></tr>
          <tr><td>Digital Products</td><td>Bundle physical and digital offers.</td><td>Motivation journal PDF + matching mug.</td></tr>
          <tr><td>TikTok / Reels</td><td>Show design process and product stories.</td><td>"I designed this for introverted plant moms."</td></tr>
          <tr><td>Pinterest</td><td>Pin every mockup with keyword-rich descriptions.</td><td>Evergreen traffic to Etsy listings.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="challenge">
      <h2>30-Day POD Challenge</h2>
      <table>
        <thead><tr><th>Day</th><th>Action</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Choose your POD niche.</td></tr>
          <tr><td>2</td><td>Set up Printify and Etsy accounts, or choose your starter platform path.</td></tr>
          <tr><td>3</td><td>Research top sellers in your niche.</td></tr>
          <tr><td>4</td><td>Build your Design Vault folder structure.</td></tr>
          <tr><td>5</td><td>Download or save 10 commercial-use fonts and license notes.</td></tr>
          <tr><td>6</td><td>Build 3 Canva or Kittl design templates.</td></tr>
          <tr><td>7</td><td>Write 25 phrase or quote ideas.</td></tr>
          <tr><td>8</td><td>Create 5 finished designs.</td></tr>
          <tr><td>9</td><td>Generate mockups for all 5 designs.</td></tr>
          <tr><td>10</td><td>Publish your first 5 listings.</td></tr>
          <tr><td>11</td><td>Do keyword research for your listings.</td></tr>
          <tr><td>12</td><td>Optimize listing titles and tags.</td></tr>
          <tr><td>13</td><td>Create 5 more designs.</td></tr>
          <tr><td>14</td><td>Pin all 10 designs on Pinterest.</td></tr>
          <tr><td>15</td><td>Open a second marketplace account and upload designs.</td></tr>
          <tr><td>16</td><td>Apply for Amazon Merch on Demand if it fits your goal.</td></tr>
          <tr><td>17</td><td>Post your first product on social media.</td></tr>
          <tr><td>18</td><td>Create 5 more designs.</td></tr>
          <tr><td>19</td><td>Research the next seasonal selling window.</td></tr>
          <tr><td>20</td><td>Create 3 seasonal designs.</td></tr>
          <tr><td>21</td><td>Send a new drop email to your list.</td></tr>
          <tr><td>22</td><td>Create 5 more designs.</td></tr>
          <tr><td>23</td><td>Review listing views and clicks.</td></tr>
          <tr><td>24</td><td>Optimize listings with views but no sales.</td></tr>
          <tr><td>25</td><td>Create a TikTok or Reel featuring one product.</td></tr>
          <tr><td>26</td><td>Research a sub-niche and create 3 designs.</td></tr>
          <tr><td>27</td><td>Create 5 variations of your strongest concept.</td></tr>
          <tr><td>28</td><td>Test a small ad budget only if a listing has promising data.</td></tr>
          <tr><td>29</td><td>Add store link to Beacons or link in bio.</td></tr>
          <tr><td>30</td><td>Review designs created, listings live, views, clicks, sales, and next steps.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="mistakes">
      <h2>Beginner Mistakes to Avoid</h2>
      <div class="two-col">
        <div class="card"><h3>Using Trademarked Phrases</h3><p>Do not use brand names, logos, celebrities, team names, movie quotes, or protected phrases without rights.</p></div>
        <div class="card"><h3>No Profit Math</h3><p>A sale is not a win if fees, shipping, discounts, and ads erase the profit.</p></div>
        <div class="card"><h3>Uploading Random Designs</h3><p>Go deeper in one niche before scattering across too many audiences.</p></div>
        <div class="card"><h3>No Design Vault</h3><p>Without an organized vault, students waste time hunting for assets and licenses.</p></div>
        <div class="card"><h3>Weak Mockups</h3><p>Mockups sell the product visually. Flat, unclear, or misleading mockups reduce clicks.</p></div>
        <div class="card"><h3>Quitting Too Early</h3><p>POD rewards consistent uploading and optimization over time.</p></div>
      </div>
    </section>

    <section class="section" id="completion">
      <h2>POD Starter Checklist</h2>
      <ul class="checklist">
        <li>Niche chosen and validated.</li>
        <li>Printify or primary POD account created.</li>
        <li>Etsy or primary store path opened.</li>
        <li>Second marketplace selected.</li>
        <li>Amazon Merch application submitted if desired.</li>
        <li>Design Vault folder structure built.</li>
        <li>10+ commercial-use fonts saved with license notes.</li>
        <li>3 design templates created.</li>
        <li>10 finished designs created.</li>
        <li>10 listings published with optimized titles and tags.</li>
        <li>Mockups created for all listings.</li>
        <li>Pinterest pins created.</li>
        <li>Store link added to Beacons or bio.</li>
        <li>Weekly design upload goal set.</li>
      </ul>
      <div class="callout">
        <strong>POD truth:</strong> The sellers who win are usually consistent uploaders and optimizers. A vault, a schedule, and niche focus beat random bursts of inspiration.
      </div>
    </section>

    <section class="section" id="sources">
      <h2>Official Reference Links</h2>
      <p class="section-intro">These sources were used to keep platform details, pricing language, royalties, and licensing cautions current.</p>
      <ul>
        <li><a href="https://printify.com/pricing/" target="_blank" rel="noopener">Printify Pricing</a></li>
        <li><a href="https://www.printful.com/pricing" target="_blank" rel="noopener">Printful Pricing</a></li>
        <li><a href="https://help.redbubble.com/hc/en-us/articles/202270799-How-Is-My-Payment-Calculated" target="_blank" rel="noopener">Redbubble: How Artist Payment Is Calculated</a></li>
        <li><a href="https://sell.amazon.com/programs/merch-on-demand" target="_blank" rel="noopener">Amazon Merch on Demand</a></li>
        <li><a href="https://merch.amazon.com/resource/201858630" target="_blank" rel="noopener">Amazon Merch on Demand Royalties</a></li>
        <li><a href="https://www.canva.com/policies/content-license-agreement/" target="_blank" rel="noopener">Canva Content License Agreement</a></li>
        <li><a href="https://www.uspto.gov/trademarks/search" target="_blank" rel="noopener">USPTO Trademark Search</a></li>
      </ul>
    </section>

    <p class="footer">
      <a class="button-link secondary" href="#top">Back to top</a>
      <br /><br />
      The Creator Plug Academy - Print on Demand + Design Vault - April 2026
    </p>
  </main>
  <script>
    document.querySelectorAll("[data-copy-target]").forEach(function(button) {
      button.addEventListener("click", function() {
        var target = document.getElementById(button.getAttribute("data-copy-target"));
        if (!target) return;
        var text = target.innerText;
        var copyText = function() {
          var textArea = document.createElement("textarea");
          textArea.value = text;
          textArea.setAttribute("readonly", "");
          textArea.style.position = "fixed";
          textArea.style.left = "-9999px";
          document.body.appendChild(textArea);
          textArea.select();
          document.execCommand("copy");
          document.body.removeChild(textArea);
        };
        var copied = navigator.clipboard && window.isSecureContext
          ? navigator.clipboard.writeText(text)
          : new Promise(function(resolve) {
              copyText();
              resolve();
            });
        copied.then(function() {
          var original = button.innerText;
          button.innerText = "Copied";
          setTimeout(function() { button.innerText = original; }, 1600);
        });
      });
    });
  </script>
</body>
</html>
