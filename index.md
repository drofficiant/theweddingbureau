
---
layout: default
title: The Wedding Bureau | Southwestern Ontario Wedding Guide
description: Wedding tips, crafts, ceremony guides, vow-writing resources and local wedding venues across Southwestern Ontario.
---

<!-- GOOGLE FONTS -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>

/* ==========================================================
   THE WEDDING BUREAU
   Complete homepage stylesheet
   ========================================================== */

/* COLOUR PALETTE */

.home-page {
  --cream: #faf8f2;
  --paper: #f3f0e8;
  --white: #fffefa;
  --green: #193c2e;
  --sage: #788b77;
  --sage-light: #e9ece3;
  --blush: #f3e5df;
  --terracotta: #bd8874;
  --ink: #292d28;
  --muted: #74766e;
  --border: #e5dfd4;

  background: var(--cream);
  color: var(--ink);
  font-family: 'DM Sans', sans-serif;
  width: 100%;
  overflow: hidden;
}

.home-page *,
.home-page *::before,
.home-page *::after {
  box-sizing: border-box;
}

.home-page h1,
.home-page h2,
.home-page h3,
.home-page h4 {
  font-family: 'Cormorant Garamond', Georgia, serif !important;
  color: var(--green);
  font-weight: 500;
  margin-top: 0;
  letter-spacing: -0.5px;
}

.home-page p,
.home-page a,
.home-page span {
  font-family: 'DM Sans', Arial, sans-serif;
}

.home-page p {
  margin-top: 0;
}

.home-page a {
  text-decoration: none;
  color: inherit;
}

.home-page img {
  max-width: 100%;
}


/* EYEBROWS */

.home-page .eyebrow {
  font-family: 'DM Sans', sans-serif;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 2.5px;
  text-transform: uppercase;
  color: var(--sage);
  margin-bottom: 18px;
}


/* ==========================================================
   BUTTONS
   ========================================================== */

.home-page .button {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  padding: 14px 23px;
  background: var(--green);
  color: white;
  border: 1px solid var(--green);
  border-radius: 2px;
  font-size: 12px;
  font-weight: 500;
  transition: all 0.25s ease;
}

.home-page .button:hover {
  background: #315943;
  color: white;
  transform: translateY(-2px);
}

.home-page .button-outline {
  background: transparent;
  color: var(--green);
}

.home-page .button-outline:hover {
  background: var(--green);
  color: white;
}


/* ==========================================================
   HERO
   ========================================================== */

.home-page .home-hero {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  align-items: center;
  gap: 50px;
  min-height: 570px;
  padding: 75px max(7%, calc((100% - 1250px) / 2));
  background: var(--cream);
}

.home-page .hero-copy {
  max-width: 530px;
  position: relative;
  z-index: 2;
}

.home-page .hero-copy h1 {
  font-size: clamp(64px, 7vw, 92px) !important;
  line-height: 0.94;
  letter-spacing: -2px;
  font-weight: 500;
  margin-bottom: 28px;
}

.home-page .hero-description {
  max-width: 430px;
  font-size: 14px;
  line-height: 1.9;
  color: var(--muted);
  margin-bottom: 0;
}

.home-page .hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 30px;
}


/* HERO BOTANICAL STOCK ART */

.home-page .hero-art {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  min-height: 400px;
}

.home-page .hero-art img {
  display: block;
  width: 100%;
  max-width: 490px;
  max-height: 450px;
  object-fit: contain;

  /* Converts the original black artwork to a muted forest green. */
  filter: invert(20%) sepia(18%) saturate(900%)
          hue-rotate(100deg) brightness(85%) contrast(90%);

  opacity: 0.85;
}


/* ==========================================================
   SECTION HEADINGS
   ========================================================== */

.home-page .section-heading {
  max-width: 760px;
  margin: 0 auto 55px;
  text-align: center;
}

.home-page .section-heading h2 {
  font-size: clamp(42px, 5vw, 58px) !important;
  line-height: 1;
  margin-bottom: 18px;
}

.home-page .section-heading p:last-child {
  max-width: 600px;
  margin: auto;
  font-size: 13px;
  line-height: 1.9;
  color: var(--muted);
}


/* ==========================================================
   RESOURCE CATEGORIES
   ========================================================== */

.home-page .resources-section {
  background: var(--white);
  padding: 95px max(6%, calc((100% - 1300px) / 2)) 105px;
}

.home-page .resource-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 35px;
}

.home-page .resource-card {
  text-align: center;
  padding: 12px 8px 15px;
  transition: transform 0.25s ease;
}

.home-page .resource-card:hover {
  transform: translateY(-5px);
}


/* Professional line icons */

.home-page .resource-image {
  height: 120px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 27px;
  background: transparent;
}

.home-page .resource-image img {
  display: block;
  width: 78px;
  height: 78px;
  object-fit: contain;

  /* Recolour black Lucide icons to forest green. */
  filter: invert(20%) sepia(18%) saturate(900%)
          hue-rotate(100deg) brightness(85%) contrast(90%);

  transition: transform 0.3s ease;
}

.home-page .resource-card:hover .resource-image img {
  transform: translateY(-4px);
}

.home-page .resource-card h3 {
  font-size: 29px !important;
  line-height: 1.05;
  margin-bottom: 13px;
}

.home-page .resource-card p {
  min-height: 80px;
  font-size: 12px;
  line-height: 1.8;
  color: var(--muted);
  margin-bottom: 18px;
}

.home-page .text-link {
  display: inline-block;
  color: var(--green);
  font-size: 11px;
  font-weight: 600;
  padding-bottom: 5px;
  border-bottom: 1px solid var(--terracotta);
  transition: border-color 0.2s ease;
}

.home-page .text-link:hover {
  border-color: var(--green);
}


/* ==========================================================
   EDITORIAL DIVIDER
   ========================================================== */

.home-page .editorial-divider {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 18px;
  padding: 0 20px;
  color: var(--sage);
}

.home-page .editorial-divider::before,
.home-page .editorial-divider::after {
  content: "";
  width: 65px;
  height: 1px;
  background: var(--border);
}

.home-page .editorial-divider span {
  font-family: 'Cormorant Garamond', Georgia, serif;
  font-size: 25px;
  font-style: italic;
}


/* ==========================================================
   FEATURED ARTICLES
   ========================================================== */

.home-page .featured-section {
  background: var(--cream);
  padding: 95px max(6%, calc((100% - 1250px) / 2)) 105px;
}

.home-page .featured-header {
  text-align: center;
  margin-bottom: 48px;
}

.home-page .featured-header h2 {
  font-size: clamp(42px, 5vw, 57px) !important;
  line-height: 1;
  font-style: italic;
  margin-bottom: 15px;
}

.home-page .featured-header p:not(.eyebrow) {
  font-size: 13px;
  color: var(--muted);
}

.home-page .featured-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 27px;
}

.home-page .featured-card {
  background: var(--white);
  border: 1px solid var(--border);
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.home-page .featured-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 30px rgba(25, 60, 46, 0.09);
}

.home-page .featured-card-image {
  display: block;
  height: 245px;
  overflow: hidden;
}

.home-page .featured-card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

.home-page .featured-card:hover .featured-card-image img {
  transform: scale(1.04);
}

.home-page .featured-card-content {
  padding: 25px;
}

.home-page .featured-card-content .eyebrow {
  font-size: 9px;
  margin-bottom: 13px;
}

.home-page .featured-card h3 {
  font-size: 30px !important;
  line-height: 1.05;
  margin-bottom: 14px;
}

.home-page .featured-card-content > p:not(.eyebrow) {
  font-size: 12px;
  line-height: 1.8;
  color: var(--muted);
  min-height: 65px;
  margin-bottom: 20px;
}


/* ==========================================================
   LOCAL GUIDE
   ========================================================== */

.home-page .local-focus {
  display: grid;
  grid-template-columns: 1fr 0.85fr;
  align-items: center;
  gap: 70px;
  padding: 85px max(9%, calc((100% - 1150px) / 2));
  background: var(--sage-light);
}

.home-page .local-copy {
  max-width: 570px;
}

.home-page .local-copy h2 {
  font-size: clamp(48px, 5.5vw, 68px) !important;
  line-height: 0.98;
  margin-bottom: 23px;
}

.home-page .local-copy > p:not(.eyebrow) {
  font-size: 13px;
  line-height: 1.9;
  color: var(--muted);
  max-width: 450px;
  margin-bottom: 27px;
}


/* Simple regional list, no homemade map */

.home-page .local-areas {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 13px;
  max-width: 450px;
}

.home-page .local-area {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 15px;
  background: rgba(255,255,255,0.55);
  border-bottom: 1px solid #d7ded0;
}

.home-page .local-area img {
  width: 20px;
  height: 20px;
  opacity: 0.75;
}

.home-page .local-area span {
  font-family: 'Cormorant Garamond', Georgia, serif;
  font-size: 22px;
  color: var(--green);
}


/* Regional botanical image */

.home-page .local-art {
  display: flex;
  align-items: center;
  justify-content: center;
}

.home-page .local-art img {
  display: block;
  width: 100%;
  max-width: 340px;
  max-height: 330px;
  object-fit: contain;

  filter: invert(20%) sepia(18%) saturate(900%)
          hue-rotate(100deg) brightness(85%) contrast(90%);

  opacity: 0.75;
}


/* ==========================================================
   CLOSING SECTION
   ========================================================== */

.home-page .home-note {
  padding: 105px 25px 110px;
  text-align: center;
  background: var(--cream);
}

.home-page .home-note h2 {
  font-size: clamp(42px, 5vw, 58px) !important;
  line-height: 1;
  margin-bottom: 20px;
}

.home-page .home-note > p:last-child {
  max-width: 650px;
  margin: auto;
  font-size: 13px;
  line-height: 1.9;
  color: var(--muted);
}


/* ==========================================================
   RESPONSIVE DESIGN
   ========================================================== */

@media (max-width: 1050px) {

  .home-page .home-hero {
    grid-template-columns: 1fr 1fr;
    gap: 25px;
    padding-left: 5%;
    padding-right: 5%;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    row-gap: 45px;
  }

  .home-page .local-focus {
    gap: 30px;
    padding-left: 6%;
    padding-right: 6%;
  }

}


@media (max-width: 700px) {

  .home-page .home-hero {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 55px 25px 40px;
  }

  .home-page .hero-copy {
    margin: auto;
  }

  .home-page .hero-copy h1 {
    font-size: 65px !important;
  }

  .home-page .hero-description {
    margin-left: auto;
    margin-right: auto;
  }

  .home-page .hero-actions {
    justify-content: center;
  }

  .home-page .hero-art {
    min-height: 0;
    max-height: 330px;
  }

  .home-page .hero-art img {
    max-height: 320px;
  }

  .home-page .resources-section,
  .home-page .featured-section {
    padding: 65px 22px;
  }

  .home-page .section-heading {
    margin-bottom: 35px;
  }

  .home-page .section-heading h2 {
    font-size: 43px !important;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 38px 16px;
  }

  .home-page .resource-image {
    height: 90px;
    margin-bottom: 18px;
  }

  .home-page .resource-image img {
    width: 65px;
    height: 65px;
  }

  .home-page .resource-card h3 {
    font-size: 25px !important;
  }

  .home-page .resource-card p {
    min-height: 85px;
    font-size: 11px;
  }

  .home-page .featured-grid {
    grid-template-columns: 1fr;
    max-width: 480px;
    margin: auto;
    gap: 25px;
  }

  .home-page .featured-card-image {
    height: 230px;
  }

  .home-page .featured-card h3 {
    font-size: 29px !important;
  }

  .home-page .local-focus {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 65px 25px;
    gap: 35px;
  }

  .home-page .local-copy > p:not(.eyebrow) {
    margin-left: auto;
    margin-right: auto;
  }

  .home-page .local-areas {
    margin: auto;
    text-align: left;
  }

  .home-page .local-art img {
    max-height: 230px;
  }

  .home-page .home-note {
    padding: 70px 25px;
  }

}


@media (max-width: 400px) {

  .home-page .hero-copy h1 {
    font-size: 55px !important;
  }

  .home-page .resource-grid {
    gap: 30px 8px;
  }

  .home-page .resource-card h3 {
    font-size: 23px !important;
  }

  .home-page .local-area span {
    font-size: 19px;
  }

}

</style>


<div class="home-page">


<!-- ========================================================
     HERO
     ======================================================== -->

<section class="home-hero">

  <div class="hero-copy">

    <p class="eyebrow">YOUR SOUTHWESTERN ONTARIO WEDDING RESOURCE</p>

    <h1>Plan, create,<br>celebrate.</h1>

    <p class="hero-description">
      Ideas, guidance and local resources for weddings in Southwestern
      Ontario. Make decisions at your own pace and create a celebration
      that feels like you.
    </p>

    <div class="hero-actions">

      <a class="button" href="#resources">
        Explore the resources <span>→</span>
      </a>

      <a class="button button-outline"
         href="{{ '/locations/' | relative_url }}">
        Find local venues
      </a>

    </div>

  </div>


  <!-- Stock botanical line art from FreeSVG -->

  <div class="hero-art">

    <img
      src="https://freesvg.org/img/1546458039.png"
      alt="Vintage botanical line illustration of flowering branches"
      loading="eager">

  </div>

</section>



<!-- ========================================================
     RESOURCE CATEGORIES
     ======================================================== -->

<section class="resources-section" id="resources">

  <div class="section-heading">

    <p class="eyebrow">EXPLORE THE RESOURCES</p>

    <h2>Everything you need to plan your celebration.</h2>

    <p>
      From practical advice to creative inspiration, explore resources
      that help make your wedding your own.
    </p>

  </div>


  <div class="resource-grid">


    <!-- WEDDING TIPS -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/wedding-tips/' | relative_url }}"
         aria-label="Explore Wedding Tips">

        <img
          src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/clipboard-check.svg"
          alt=""
          loading="lazy">

      </a>

      <h3>
        <a href="{{ '/wedding-tips/' | relative_url }}">Wedding Tips</a>
      </h3>

      <p>
        Planning advice, timelines, checklists and answers to common
        wedding questions.
      </p>

      <a class="text-link"
         href="{{ '/wedding-tips/' | relative_url }}">
        Explore tips →
      </a>

    </article>



    <!-- WEDDING CRAFTS -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/wedding-crafts/' | relative_url }}"
         aria-label="Explore Wedding Crafts">

        <img
          src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/scissors.svg"
          alt=""
          loading="lazy">

      </a>

      <h3>
        <a href="{{ '/wedding-crafts/' | relative_url }}">Wedding Crafts</a>
      </h3>

      <p>
        DIY projects, handmade decorations, printable ideas and personal
        touches.
      </p>

      <a class="text-link"
         href="{{ '/wedding-crafts/' | relative_url }}">
        Explore crafts →
      </a>

    </article>



    <!-- CEREMONY GUIDES -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/ceremony-guides/' | relative_url }}"
         aria-label="Explore Ceremony Guides">

        <img
          src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/heart-handshake.svg"
          alt=""
          loading="lazy">

      </a>

      <h3>
        <a href="{{ '/ceremony-guides/' | relative_url }}">Ceremony Guides</a>
      </h3>

      <p>
        Ceremony structures, readings, rituals and ideas to make it
        personal.
      </p>

      <a class="text-link"
         href="{{ '/ceremony-guides/' | relative_url }}">
        Explore guides →
      </a>

    </article>



    <!-- VOW WORKSHOP -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/vow-workshop/' | relative_url }}"
         aria-label="Visit the Vow Workshop">

        <img
          src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/book-open.svg"
          alt=""
          loading="lazy">

      </a>

      <h3>
        <a href="{{ '/vow-workshop/' | relative_url }}">Vow Workshop</a>
      </h3>

      <p>
        Questions, prompts and exercises to help you write meaningful
        vows.
      </p>

      <a class="text-link"
         href="{{ '/vow-workshop/' | relative_url }}">
        Start writing →
      </a>

    </article>



    <!-- VENUES PER AREA -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/locations/' | relative_url }}"
         aria-label="Explore Venues per Area">

        <img
          src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/map-pinned.svg"
          alt=""
          loading="lazy">

      </a>

      <h3>
        <a href="{{ '/locations/' | relative_url }}">Venues per Area</a>
      </h3>

      <p>
        Discover venues and local information across Guelph, Woodstock,
        Oxford County and London.
      </p>

      <a class="text-link"
         href="{{ '/locations/' | relative_url }}">
        Find venues →
      </a>

    </article>


  </div>

</section>



<!-- ========================================================
     EDITORIAL DIVIDER
     ======================================================== -->

<div class="editorial-divider" aria-hidden="true">
  <span>✳</span>
</div>



<!-- ========================================================
     FEATURED RESOURCES
     ======================================================== -->

<section class="featured-section">

  <div class="featured-header">

    <p class="eyebrow">A LITTLE INSPIRATION</p>

    <h2>Ideas worth exploring.</h2>

    <p>
      Practical inspiration for making your celebration your own.
    </p>

  </div>


  <div class="featured-grid">


    <!-- FEATURED CEREMONY ARTICLE -->

    <article class="featured-card">

      <a class="featured-card-image"
         href="{{ '/ceremony-guides/' | relative_url }}">

        <img
          src="https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=1000&q=85"
          alt="Wedding couple celebrating their ceremony"
          loading="lazy">

      </a>

      <div class="featured-card-content">

        <p class="eyebrow">CEREMONY INSPIRATION</p>

        <h3>20 Meaningful Ceremony Rituals</h3>

        <p>
          Symbolic ideas to make your ceremony personal and memorable.
        </p>

        <a class="text-link"
           href="{{ '/ceremony-guides/' | relative_url }}">
          Explore rituals →
        </a>

      </div>

    </article>



    <!-- FEATURED CRAFT ARTICLE -->

    <article class="featured-card">

      <a class="featured-card-image"
         href="{{ '/wedding-crafts/' | relative_url }}">

        <img
          src="https://images.unsplash.com/photo-1519225421980-888cbf7b4a13?auto=format&fit=crop&w=1000&q=85"
          alt="Wedding reception details and decorations"
          loading="lazy">

      </a>

      <div class="featured-card-content">

        <p class="eyebrow">CREATIVE IDEAS</p>

        <h3>DIY Decor Ideas That Actually Work</h3>

        <p>
          Creative, budget-friendly projects and personal touches
          for your wedding.
        </p>

        <a class="text-link"
           href="{{ '/wedding-crafts/' | relative_url }}">
          Explore crafts →
        </a>

      </div>

    </article>



    <!-- FEATURED VOW ARTICLE -->

    <article class="featured-card">

      <a class="featured-card-image"
         href="{{ '/vow-workshop/' | relative_url }}">

        <img
          src="https://images.unsplash.com/photo-1532712938310-34cb3982ef74?auto=format&fit=crop&w=1000&q=85"
          alt="Romantic wedding celebration"
          loading="lazy">

      </a>

      <div class="featured-card-content">

        <p class="eyebrow">VOW WORKSHOP</p>

        <h3>How to Write Personal Vows</h3>

        <p>
          A practical introduction to writing vows that sound like you.
        </p>

        <a class="text-link"
           href="{{ '/vow-workshop/' | relative_url }}">
          Start writing →
        </a>

      </div>

    </article>


  </div>

</section>



<!-- ========================================================
     SOUTHWESTERN ONTARIO LOCAL GUIDE
     ======================================================== -->

<section class="local-focus">

  <div class="local-copy">

    <p class="eyebrow">ROOTED IN SOUTHWESTERN ONTARIO</p>

    <h2>Beautiful weddings, close to home.</h2>

    <p>
      Discover wedding venues, local suppliers, planning advice and
      inspiration across the region. Explore the areas we cover and
      find places that make your celebration special.
    </p>

    <div class="local-areas">

      <a class="local-area"
         href="{{ '/locations/' | relative_url }}">
        <img src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/map-pin.svg" alt="">
        <span>Guelph</span>
      </a>

      <a class="local-area"
         href="{{ '/locations/' | relative_url }}">
        <img src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/map-pin.svg" alt="">
        <span>Woodstock</span>
      </a>

      <a class="local-area"
         href="{{ '/locations/' | relative_url }}">
        <img src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/map-pin.svg" alt="">
        <span>Oxford County</span>
      </a>

      <a class="local-area"
         href="{{ '/locations/' | relative_url }}">
        <img src="https://cdn.jsdelivr.net/npm/lucide-static@0.468.0/icons/map-pin.svg" alt="">
        <span>London</span>
      </a>

    </div>

    <br>

    <a class="button"
       href="{{ '/locations/' | relative_url }}">
      Explore the local guide →
    </a>

  </div>


  <!-- Second use of botanical stock art -->

  <div class="local-art">

    <img
      src="https://freesvg.org/img/1539641420.png"
      alt="Decorative botanical flower line illustration"
      loading="lazy">

  </div>

</section>



<!-- ========================================================
     CLOSING MESSAGE
     ======================================================== -->

<section class="home-note">

  <p class="eyebrow">A RESOURCE FOR EVERY COUPLE</p>

  <h2>Your wedding. Your values. Your way.</h2>

  <p>
    You don't need to have every detail figured out.
    Explore ideas, discover local options and create a celebration
    that reflects your relationship, your priorities and your story.
  </p>

</section>


</div>

