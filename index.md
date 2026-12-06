---
layout: default
title: The Wedding Bureau | Southwestern Ontario Wedding Guide
description: Wedding tips, crafts, ceremony guides, vow-writing resources and local wedding venues across Southwestern Ontario.
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;600;700&family=DM+Sans:wght@400;500;600;700&family=Caveat:wght@500;600;700&display=swap" rel="stylesheet">

<style>

/* ==========================================================
   THE WEDDING BUREAU
   Compact illustrated editorial homepage
   All illustrations are stored locally in the repository.
   ========================================================== */

.home-page {
  --cream: #fffaf1;
  --paper: #fffdf8;
  --green: #193c2e;
  --green-light: #365a40;
  --sage: #a6b18a;
  --sage-light: #e7ead8;
  --beige: #f2eadb;
  --yellow: #f5d58b;
  --coral: #e9c5b8;
  --ink: #252d27;
  --muted: #65675f;
  --border: #eadfce;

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

.home-page img {
  display: block;
  max-width: 100%;
}

.home-page a {
  color: inherit;
  text-decoration: none;
}

.home-page p {
  margin-top: 0;
}

.home-page h1,
.home-page h2,
.home-page h3 {
  font-family: 'Cormorant Garamond', Georgia, serif !important;
  color: var(--green);
  font-weight: 600;
  margin-top: 0;
}

.home-page .eyebrow {
  color: var(--green-light);
  font-family: 'DM Sans', sans-serif;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 10px;
}


/* ==========================================================
   BUTTONS
   ========================================================== */

.home-page .button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 19px;
  background: var(--green-light);
  color: white;
  border: 1px solid var(--green-light);
  border-radius: 5px;
  font-family: 'DM Sans', sans-serif;
  font-size: 11px;
  font-weight: 600;
  transition: background .2s ease, transform .2s ease;
}

.home-page .button:hover {
  background: var(--green);
  color: white;
  transform: translateY(-2px);
}

.home-page .button-outline {
  color: var(--green);
  background: transparent;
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
  grid-template-columns: 0.9fr 1.1fr;
  align-items: center;
  gap: 20px;
  min-height: 330px;
  padding: 20px 4.5%;
  background: var(--cream);
  position: relative;
}

.home-page .hero-copy {
  max-width: 470px;
  justify-self: center;
  text-align: center;
  position: relative;
  z-index: 2;
}

.home-page .hero-copy h1 {
  font-family: 'Caveat', cursive !important;
  font-size: clamp(58px, 6.3vw, 82px);
  line-height: .85;
  letter-spacing: -1px;
  font-weight: 600;
  margin: 12px 0 20px;
}

.home-page .hero-description {
  max-width: 390px;
  margin: 0 auto;
  font-size: 13px;
  line-height: 1.7;
  color: var(--ink);
}

.home-page .hero-actions {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 19px;
}

.home-page .hero-art {
  width: 100%;
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.home-page .hero-art img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: center;
}


/* ==========================================================
   RESOURCE CATEGORIES
   ========================================================== */

.home-page .resources-section {
  padding: 18px 4% 35px;
  background: var(--cream);
}

.home-page .section-heading {
  text-align: center;
  margin-bottom: 20px;
}

.home-page .section-heading h2 {
  font-size: clamp(30px, 3.2vw, 40px);
  line-height: 1;
  margin-bottom: 0;
}

.home-page .heading-decoration {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
}

.home-page .heading-decoration::before,
.home-page .heading-decoration::after {
  content: "✳";
  color: #e8b94e;
  font-family: Georgia, serif;
  font-size: 23px;
  font-weight: 400;
}

.home-page .resource-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 18px;
  max-width: 1450px;
  margin: 0 auto;
}

.home-page .resource-card {
  min-width: 0;
}

.home-page .resource-image {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 130px;
  margin-bottom: 7px;
  overflow: hidden;
}

.home-page .resource-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  transition: transform .25s ease;
}

.home-page .resource-card:hover .resource-image img {
  transform: translateY(-4px);
}

.home-page .resource-card h3 {
  font-size: 25px;
  line-height: 1;
  margin-bottom: 7px;
}

.home-page .resource-card p {
  font-size: 11px;
  line-height: 1.55;
  min-height: 53px;
  margin-bottom: 10px;
}

.home-page .resource-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 7px 14px;
  border-radius: 20px;
  font-size: 10px;
  font-weight: 600;
  transition: transform .2s ease;
}

.home-page .resource-button:hover {
  transform: translateY(-2px);
}

.home-page .resource-card:nth-child(1) .resource-button {
  background: #f5d4c1;
}

.home-page .resource-card:nth-child(2) .resource-button {
  background: #f8dc91;
}

.home-page .resource-card:nth-child(3) .resource-button {
  background: #dce2c8;
}

.home-page .resource-card:nth-child(4) .resource-button {
  background: #f0d0c5;
}

.home-page .resource-card:nth-child(5) .resource-button {
  background: #e0e5cd;
}


/* ==========================================================
   LOWER SECTION
   FEATURED RESOURCES + LOCAL GUIDE
   ========================================================== */

.home-page .lower-section {
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 25px;
  padding: 20px 3.5% 30px;
  background: var(--cream);
  align-items: stretch;
}

.home-page .featured-section {
  min-width: 0;
}

.home-page .featured-heading {
  margin-bottom: 15px;
}

.home-page .featured-heading h2 {
  font-size: 36px;
  line-height: 1;
  margin-bottom: 0;
}

.home-page .featured-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 13px;
}

.home-page .featured-card {
  min-width: 0;
  background: var(--paper);
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 4px rgba(55, 43, 24, .04);
  transition: transform .2s ease;
}

.home-page .featured-card:hover {
  transform: translateY(-3px);
}

.home-page .featured-card-image {
  display: block;
  height: 135px;
  overflow: hidden;
}

.home-page .featured-card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform .3s ease;
}

.home-page .featured-card:hover .featured-card-image img {
  transform: scale(1.04);
}

.home-page .featured-card-content {
  padding: 10px 11px 12px;
}

.home-page .featured-card h3 {
  font-size: 20px;
  line-height: 1.05;
  margin-bottom: 7px;
}

.home-page .featured-card p {
  font-size: 10px;
  line-height: 1.5;
  min-height: 30px;
  margin-bottom: 8px;
}

.home-page .featured-link {
  font-size: 10px;
  font-weight: 700;
  color: var(--green);
}


/* ==========================================================
   LOCAL AREA
   ========================================================== */

.home-page .local-focus {
  border-left: 1px solid #dfc5a9;
  padding: 10px 0 10px 24px;
  display: grid;
  grid-template-columns: 1fr .85fr;
  align-items: center;
  gap: 7px;
  min-width: 0;
}

.home-page .local-copy .eyebrow {
  display: flex;
  align-items: center;
  gap: 7px;
}

.home-page .local-copy h2 {
  font-size: clamp(30px, 3vw, 42px);
  line-height: .98;
  margin-bottom: 13px;
}

.home-page .local-copy p:not(.eyebrow) {
  font-size: 11px;
  line-height: 1.65;
  margin-bottom: 15px;
}

.home-page .local-art {
  display: flex;
  justify-content: center;
  align-items: center;
  min-width: 0;
}

.home-page .local-art img {
  width: 100%;
  max-height: 260px;
  object-fit: contain;
}


/* ==========================================================
   BOTANICAL FOOTER
   ========================================================== */

.home-page .flower-footer {
  width: 100%;
  height: auto;
  max-height: 120px;
  object-fit: cover;
  object-position: center;
  margin-top: 5px;
}


/* ==========================================================
   RESPONSIVE DESIGN
   ========================================================== */

@media (min-width: 1500px) {

  .home-page .home-hero {
    min-height: 355px;
  }

  .home-page .resource-image {
    height: 145px;
  }

  .home-page .featured-card-image {
    height: 155px;
  }

}


@media (max-width: 950px) {

  .home-page .home-hero {
    min-height: 300px;
  }

  .home-page .hero-copy h1 {
    font-size: 65px;
  }

  .home-page .resource-grid {
    gap: 12px;
  }

  .home-page .resource-card h3 {
    font-size: 21px;
  }

  .home-page .lower-section {
    grid-template-columns: 1fr;
  }

  .home-page .local-focus {
    border-left: 0;
    border-top: 1px solid #dfc5a9;
    padding: 22px 0 10px;
    grid-template-columns: 1fr .8fr;
  }

}


@media (max-width: 650px) {

  .home-page .home-hero {
    grid-template-columns: 1fr;
    padding: 30px 18px 12px;
    gap: 0;
  }

  .home-page .hero-copy h1 {
    font-size: 65px;
  }

  .home-page .hero-art {
    height: 210px;
  }

  .home-page .resources-section {
    padding: 20px 16px 28px;
  }

  .home-page .section-heading {
    margin-bottom: 22px;
  }

  .home-page .section-heading h2 {
    font-size: 32px;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 25px 15px;
  }

  .home-page .resource-image {
    height: 120px;
  }

  .home-page .resource-card h3 {
    font-size: 24px;
  }

  .home-page .resource-card p {
    min-height: 0;
  }

  .home-page .lower-section {
    padding: 22px 16px;
  }

  .home-page .featured-heading h2 {
    font-size: 32px;
  }

  .home-page .featured-grid {
    grid-template-columns: 1fr;
    gap: 14px;
  }

  .home-page .featured-card {
    display: grid;
    grid-template-columns: 38% 1fr;
  }

  .home-page .featured-card-image {
    height: 100%;
    min-height: 135px;
  }

  .home-page .featured-card-content {
    padding: 13px;
  }

  .home-page .local-focus {
    grid-template-columns: 1fr .75fr;
    gap: 8px;
  }

  .home-page .local-copy h2 {
    font-size: 31px;
  }

  .home-page .flower-footer {
    max-height: 75px;
  }

}


@media (max-width: 390px) {

  .home-page .hero-copy h1 {
    font-size: 57px;
  }

  .home-page .resource-grid {
    gap: 22px 10px;
  }

  .home-page .resource-card h3 {
    font-size: 21px;
  }

  .home-page .local-copy h2 {
    font-size: 27px;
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
        Explore the resources →
      </a>

      <a class="button button-outline"
         href="{{ '/locations/' | relative_url }}">
        Find local venues
      </a>

    </div>

  </div>


  <div class="hero-art">

    <img
      src="{{ '/assets/images/illustrations/01-vineyard-ceremony-hero.png' | relative_url }}"
      alt="Continuous line illustration of a vineyard wedding ceremony"
      fetchpriority="high" decoding="async">

  </div>

</section>



<!-- ========================================================
     EXPLORE BY TOPIC
     ======================================================== -->

<section class="resources-section" id="resources">

  <div class="section-heading">

    <h2 class="heading-decoration">Explore by topic</h2>

  </div>


  <div class="resource-grid">


    <!-- WEDDING TIPS -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/wedding-tips/' | relative_url }}"
         aria-label="Explore Wedding Tips">

        <img
          src="{{ '/assets/images/illustrations/02-wedding-tips-checklist.png' | relative_url }}"
          alt="Wedding planning checklist illustration"
          loading="lazy" decoding="async">

      </a>

      <h3>
        <a href="{{ '/wedding-tips/' | relative_url }}">Wedding Tips</a>
      </h3>

      <p>
        Planning advice, timelines and answers to common questions.
      </p>

      <a class="resource-button"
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
          src="{{ '/assets/images/illustrations/03-wedding-crafts-scissors-ribbon.png' | relative_url }}"
          alt="Scissors, ribbon and thread illustration"
          loading="lazy" decoding="async">

      </a>

      <h3>
        <a href="{{ '/wedding-crafts/' | relative_url }}">Wedding Crafts</a>
      </h3>

      <p>
        DIY projects, handmade decorations and personal touches.
      </p>

      <a class="resource-button"
         href="{{ '/wedding-crafts/' | relative_url }}">
        Get crafty →
      </a>

    </article>



    <!-- CEREMONY GUIDES -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/ceremony-guides/' | relative_url }}"
         aria-label="Explore Ceremony Guides">

        <img
          src="{{ '/assets/images/illustrations/04-ceremony-guides-floral-arch.png' | relative_url }}"
          alt="Floral wedding ceremony arch illustration"
          loading="lazy" decoding="async">

      </a>

      <h3>
        <a href="{{ '/ceremony-guides/' | relative_url }}">Ceremony Guides</a>
      </h3>

      <p>
        Ceremony structures, readings, rituals and ideas to make it personal.
      </p>

      <a class="resource-button"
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
          src="{{ '/assets/images/illustrations/05-vow-workshop-book.png' | relative_url }}"
          alt="Open wedding vows book illustration"
          loading="lazy" decoding="async">

      </a>

      <h3>
        <a href="{{ '/vow-workshop/' | relative_url }}">Vow Workshop</a>
      </h3>

      <p>
        Questions and exercises to help you write meaningful vows.
      </p>

      <a class="resource-button"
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
          src="{{ '/assets/images/illustrations/06-venues-area-map.png' | relative_url }}"
          alt="Illustrated map with location marker"
          loading="lazy" decoding="async">

      </a>

      <h3>
        <a href="{{ '/locations/' | relative_url }}">Venues per Area</a>
      </h3>

      <p>
        Discover venues and local information across Southwestern Ontario.
      </p>

      <a class="resource-button"
         href="{{ '/locations/' | relative_url }}">
        Find venues →
      </a>

    </article>


  </div>

</section>



<!-- ========================================================
     FEATURED RESOURCES AND LOCAL GUIDE
     ======================================================== -->

<section class="lower-section">


  <!-- FEATURED ARTICLES -->

  <div class="featured-section">

    <div class="featured-heading">

      <h2 class="heading-decoration">Featured resources</h2>

    </div>


    <div class="featured-grid">


      <!-- CEREMONY RITUALS -->

      <article class="featured-card">

        <a class="featured-card-image"
           href="{{ '/ceremony-guides/' | relative_url }}">

          <img
            src="https://images.pexels.com/photos/29600957/pexels-photo-29600957.jpeg?auto=compress&cs=tinysrgb&w=1000"
            alt="A couple holding hands during a wedding handfasting ritual"
            loading="lazy" decoding="async">

        </a>

        <div class="featured-card-content">

          <h3>20 Meaningful Ceremony Rituals</h3>

          <p>
            Symbolic ideas to make your ceremony uniquely yours.
          </p>

          <a class="featured-link"
             href="{{ '/ceremony-guides/' | relative_url }}">
            Read more →
          </a>

        </div>

      </article>



      <!-- WEDDING DECOR -->

      <article class="featured-card">

        <a class="featured-card-image"
           href="{{ '/wedding-crafts/' | relative_url }}">

          <img
            src="https://images.unsplash.com/photo-1775126964424-913480443772?auto=format&fit=crop&fm=jpg&q=85&w=1000"
            alt="A wedding reception table arranged with flowers and table settings"
            loading="lazy" decoding="async">

        </a>

        <div class="featured-card-content">

          <h3>DIY Decor Ideas That Actually Work</h3>

          <p>
            Creative, budget-friendly projects for your big day.
          </p>

          <a class="featured-link"
             href="{{ '/wedding-crafts/' | relative_url }}">
            Read more →
          </a>

        </div>

      </article>



      <!-- PERSONAL VOWS -->

      <article class="featured-card">

        <a class="featured-card-image"
           href="{{ '/vow-workshop/' | relative_url }}">

          <img
            src="https://images.pexels.com/photos/35870547/pexels-photo-35870547.jpeg?auto=compress&cs=tinysrgb&w=1000"
            alt="Handwritten wedding vows and wedding rings arranged together"
            loading="lazy" decoding="async">

        </a>

        <div class="featured-card-content">

          <h3>How to Write Personal Vows</h3>

          <p>
            A step-by-step guide with prompts and examples.
          </p>

          <a class="featured-link"
             href="{{ '/vow-workshop/' | relative_url }}">
            Read more →
          </a>

        </div>

      </article>


    </div>

  </div>



  <!-- LOCAL GUIDE -->

  <div class="local-focus">

    <div class="local-copy">

      <p class="eyebrow">📍 LOCAL FOCUS</p>

      <h2>Getting married in Guelph to London</h2>

      <p>
        Venue ideas, planning resources and local inspiration across
        Southwestern Ontario.
      </p>

      <a class="button"
         href="{{ '/locations/' | relative_url }}">
        Explore the area →
      </a>

    </div>


    <div class="local-art">

      <img
        src="{{ '/assets/images/illustrations/07-regional-signpost.png' | relative_url }}"
        alt="Illustrated regional signpost for Southwestern Ontario"
        loading="lazy" decoding="async">

    </div>

  </div>


</section>



<!-- ========================================================
     BOTANICAL FOOTER
     ======================================================== -->

<img
  class="flower-footer"
  src="{{ '/assets/images/illustrations/08-botanical-footer.png' | relative_url }}"
  alt=""
  loading="lazy"
  aria-hidden="true">


</div>
