
---
layout: default
title: The Wedding Bureau | Southwestern Ontario Wedding Guide
description: Wedding tips, creative projects, ceremony guides, vow-writing resources and local wedding venues across Southwestern Ontario.
---

<style>
/* =========================================================
   THE WEDDING BUREAU
   Homepage visual identity: elegant botanical line art
   ========================================================= */

.home-page {
  --wb-cream: #fbf9f3;
  --wb-paper: #f5f1e8;
  --wb-green: #183c2d;
  --wb-green-light: #617c65;
  --wb-sage: #e5e9da;
  --wb-blush: #f5e2d9;
  --wb-peach: #e8b6a4;
  --wb-gold: #d6b66f;
  --wb-ink: #252b25;
  --wb-muted: #696d64;
  --wb-border: #e7e1d5;

  background: var(--wb-cream);
  color: var(--wb-ink);
  font-family: Georgia, "Times New Roman", serif;
  overflow: hidden;
}

/* ---------- General typography ---------- */

.home-page h1,
.home-page h2,
.home-page h3,
.home-page p {
  margin-top: 0;
}

.home-page h1,
.home-page h2,
.home-page h3 {
  color: var(--wb-green);
  font-weight: 400;
}

.home-page a {
  color: inherit;
  text-decoration: none;
}

.home-page .eyebrow {
  font-family: Arial, sans-serif;
  font-size: 10px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--wb-green-light);
  margin-bottom: 18px;
}

.home-page .section-heading {
  text-align: center;
  max-width: 680px;
  margin: 0 auto 45px;
}

.home-page .section-heading h2 {
  font-size: clamp(30px, 4vw, 43px);
  line-height: 1.15;
  margin-bottom: 15px;
}

.home-page .section-heading > p:last-child {
  font-family: Arial, sans-serif;
  font-size: 14px;
  line-height: 1.8;
  color: var(--wb-muted);
}

/* ---------- Buttons ---------- */

.home-page .hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 30px;
}

.home-page .button {
  display: inline-block;
  background: var(--wb-green);
  color: white;
  border: 1px solid var(--wb-green);
  border-radius: 5px;
  padding: 13px 23px;
  font-family: Arial, sans-serif;
  font-size: 13px;
  transition: all 0.25s ease;
}

.home-page .button:hover {
  background: #2c5840;
  border-color: #2c5840;
  color: white;
  transform: translateY(-2px);
}

.home-page .button-outline {
  background: transparent;
  color: var(--wb-green);
}

.home-page .button-outline:hover {
  background: var(--wb-green);
  color: white;
}

/* ---------- Hero section ---------- */

.home-page .home-hero {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  align-items: center;
  min-height: 475px;
  padding: 65px max(7%, calc((100% - 1250px) / 2));
  gap: 35px;
  background: var(--wb-cream);
}

.home-page .hero-copy {
  position: relative;
  z-index: 2;
  max-width: 520px;
}

.home-page .hero-copy h1 {
  font-size: clamp(45px, 5.5vw, 70px);
  line-height: 1.05;
  letter-spacing: -2px;
  margin-bottom: 22px;
}

.home-page .hero-description {
  max-width: 420px;
  font-family: Arial, sans-serif;
  font-size: 15px;
  line-height: 1.8;
  color: var(--wb-muted);
}

.home-page .hero-illustration {
  width: 100%;
  max-width: 620px;
  margin: auto;
}

.home-page .hero-illustration svg {
  display: block;
  width: 100%;
  height: auto;
}

/* ---------- Resources section ---------- */

.home-page .resources-section {
  padding: 75px max(6%, calc((100% - 1300px) / 2)) 90px;
  background: #fffefa;
}

.home-page .resource-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 28px;
}

.home-page .resource-card {
  border: none;
  background: transparent;
  text-align: center;
  padding: 10px 8px 18px;
  transition: transform 0.25s ease;
}

.home-page .resource-card:hover {
  transform: translateY(-5px);
}

.home-page .resource-image {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 145px;
  margin-bottom: 20px;
  border-radius: 50%;
  background: var(--wb-paper);
}

.home-page .resource-card:nth-child(2) .resource-image,
.home-page .resource-card:nth-child(4) .resource-image {
  background: var(--wb-blush);
}

.home-page .resource-card:nth-child(3) .resource-image,
.home-page .resource-card:nth-child(5) .resource-image {
  background: var(--wb-sage);
}

.home-page .resource-image svg {
  width: 115px;
  height: 115px;
  stroke: var(--wb-green);
  fill: none;
  stroke-width: 1.35;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.home-page .resource-card h3 {
  font-size: 23px;
  margin-bottom: 12px;
}

.home-page .resource-card h3 a:hover {
  color: var(--wb-green-light);
}

.home-page .resource-card p {
  font-family: Arial, sans-serif;
  font-size: 13px;
  line-height: 1.7;
  color: var(--wb-muted);
  margin-bottom: 17px;
}

.home-page .text-link {
  display: inline-block;
  font-family: Arial, sans-serif;
  font-size: 12px;
  font-weight: 600;
  color: var(--wb-green);
  border-bottom: 1px solid var(--wb-peach);
  padding-bottom: 4px;
}

.home-page .text-link:hover {
  color: var(--wb-green-light);
  border-color: var(--wb-green);
}

/* ---------- Featured resources ---------- */

.home-page .featured-section {
  padding: 75px max(6%, calc((100% - 1250px) / 2)) 85px;
  background: var(--wb-cream);
}

.home-page .featured-header {
  text-align: center;
  margin-bottom: 35px;
}

.home-page .featured-header h2 {
  font-size: clamp(30px, 4vw, 40px);
  font-style: italic;
  margin-bottom: 10px;
}

.home-page .featured-header p {
  font-family: Arial, sans-serif;
  font-size: 14px;
  color: var(--wb-muted);
}

.home-page .featured-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
}

.home-page .featured-card {
  background: #fffefa;
  border: 1px solid var(--wb-border);
  border-radius: 7px;
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.home-page .featured-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(35, 52, 38, 0.08);
}

.home-page .featured-card > a:first-child {
  display: block;
  overflow: hidden;
  height: 210px;
}

.home-page .featured-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.home-page .featured-card:hover img {
  transform: scale(1.04);
}

.home-page .featured-card-content {
  padding: 22px;
}

.home-page .featured-card h3 {
  font-size: 22px;
  line-height: 1.25;
  margin-bottom: 12px;
}

.home-page .featured-card p {
  font-family: Arial, sans-serif;
  font-size: 13px;
  line-height: 1.7;
  color: var(--wb-muted);
  margin-bottom: 17px;
}

/* ---------- Local area section ---------- */

.home-page .local-focus {
  display: grid;
  grid-template-columns: 1fr 0.8fr;
  align-items: center;
  gap: 50px;
  padding: 70px max(8%, calc((100% - 1100px) / 2));
  background: var(--wb-sage);
}

.home-page .local-copy {
  max-width: 550px;
}

.home-page .local-copy h2 {
  font-size: clamp(34px, 4vw, 48px);
  line-height: 1.15;
  margin-bottom: 18px;
}

.home-page .local-copy p:not(.eyebrow) {
  font-family: Arial, sans-serif;
  font-size: 14px;
  line-height: 1.8;
  color: var(--wb-muted);
  max-width: 440px;
}

.home-page .local-signpost {
  width: 100%;
  max-width: 400px;
  margin: auto;
}

.home-page .local-signpost svg {
  display: block;
  width: 100%;
  height: auto;
}

/* ---------- Closing section ---------- */

.home-page .home-note {
  text-align: center;
  padding: 90px 25px 100px;
  background: var(--wb-cream);
}

.home-page .home-note h2 {
  font-size: clamp(32px, 4vw, 45px);
  margin-bottom: 18px;
}

.home-page .home-note > p:last-child {
  max-width: 650px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
  font-size: 14px;
  line-height: 1.9;
  color: var(--wb-muted);
}

/* ---------- Botanical decorative divider ---------- */

.home-page .botanical-divider {
  width: 100%;
  max-width: 1200px;
  height: auto;
  display: block;
  margin: 0 auto;
  padding: 0 25px;
  color: var(--wb-green-light);
}

/* ---------- Responsive design ---------- */

@media (max-width: 950px) {

  .home-page .home-hero {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 60px 8%;
  }

  .home-page .hero-copy {
    max-width: 650px;
    margin: auto;
  }

  .home-page .hero-description {
    margin-left: auto;
    margin-right: auto;
  }

  .home-page .hero-actions {
    justify-content: center;
  }

  .home-page .hero-illustration {
    max-width: 540px;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 25px;
  }

  .home-page .local-focus {
    gap: 25px;
  }
}

@media (max-width: 650px) {

  .home-page .home-hero {
    padding: 50px 22px 35px;
  }

  .home-page .hero-copy h1 {
    font-size: 45px;
  }

  .home-page .hero-illustration {
    margin-top: 10px;
  }

  .home-page .resources-section,
  .home-page .featured-section {
    padding: 55px 20px;
  }

  .home-page .section-heading {
    margin-bottom: 30px;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 25px 12px;
  }

  .home-page .resource-image {
    height: 125px;
  }

  .home-page .resource-image svg {
    width: 95px;
    height: 95px;
  }

  .home-page .resource-card h3 {
    font-size: 19px;
  }

  .home-page .resource-card p {
    font-size: 12px;
  }

  .home-page .featured-grid {
    grid-template-columns: 1fr;
    max-width: 450px;
    margin: auto;
  }

  .home-page .featured-card > a:first-child {
    height: 220px;
  }

  .home-page .local-focus {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 55px 25px;
  }

  .home-page .local-copy p:not(.eyebrow) {
    margin-left: auto;
    margin-right: auto;
  }

  .home-page .local-signpost {
    max-width: 280px;
  }

  .home-page .home-note {
    padding: 65px 25px;
  }
}
</style>


<div class="home-page">

  <!-- =====================================================
       HERO
       ===================================================== -->

  <section class="home-hero">

    <div class="hero-copy">

      <p class="eyebrow">YOUR SOUTHWESTERN ONTARIO WEDDING RESOURCE</p>

      <h1>Plan, create,<br>celebrate.</h1>

      <p class="hero-description">
        Ideas, guidance and local resources for weddings in Southwestern Ontario.
        Make decisions at your own pace and create a celebration that feels like you.
      </p>

      <div class="hero-actions">
        <a class="button" href="#resources">Explore the resources →</a>
        <a class="button button-outline" href="{{ '/locations/' | relative_url }}">Find local venues</a>
      </div>

    </div>


    <!-- Large botanical line-art illustration -->

    <div class="hero-illustration">

      <svg viewBox="0 0 600 420" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Delicate botanical line drawing of flowers">

        <g stroke="#244b38" stroke-width="1.6" fill="none" stroke-linecap="round" stroke-linejoin="round">

          <!-- Main flower stem -->
          <path d="M285 395 C260 320 300 260 270 190 C250 145 225 120 205 85"/>
          <path d="M285 395 C330 325 350 270 400 230 C440 200 465 150 485 100"/>

          <!-- Left flower -->
          <path d="M205 85 C190 60 190 35 205 20 C225 40 225 60 205 85Z"/>
          <path d="M205 85 C185 70 160 72 145 92 C165 110 190 105 205 85Z"/>
          <path d="M205 85 C215 55 240 48 255 65 C250 85 225 95 205 85Z"/>
          <path d="M205 85 C200 105 205 120 220 130 C235 112 225 90 205 85Z"/>

          <!-- Centre flower detail -->
          <circle cx="205" cy="85" r="8"/>
          <path d="M205 77 L205 93 M197 85 L213 85"/>

          <!-- Right flower -->
          <path d="M485 100 C475 65 485 35 510 25 C530 55 515 85 485 100Z"/>
          <path d="M485 100 C455 85 435 90 425 115 C450 130 470 120 485 100Z"/>
          <path d="M485 100 C495 70 525 65 545 85 C535 110 510 120 485 100Z"/>
          <path d="M485 100 C475 125 485 145 505 150 C520 130 505 105 485 100Z"/>
          <circle cx="485" cy="100" r="8"/>

          <!-- Smaller flower -->
          <path d="M335 270 C310 245 310 220 330 205 C350 225 350 250 335 270Z"/>
          <path d="M335 270 C355 245 380 245 390 265 C370 285 350 280 335 270Z"/>
          <path d="M335 270 C315 280 305 305 320 320 C340 305 345 285 335 270Z"/>
          <path d="M335 270 C355 285 365 310 350 325 C330 310 325 285 335 270Z"/>
          <circle cx="335" cy="270" r="7"/>

          <!-- Leaves on main stems -->
          <path d="M270 190 C235 175 220 150 225 125 C260 135 280 160 270 190Z"/>
          <path d="M270 190 C300 165 325 160 345 175 C330 205 295 210 270 190Z"/>

          <path d="M290 300 C255 280 235 280 220 295 C240 320 270 320 290 300Z"/>
          <path d="M290 300 C320 270 345 265 365 280 C350 310 320 315 290 300Z"/>

          <path d="M400 230 C370 205 365 185 375 165 C405 180 415 210 400 230Z"/>
          <path d="M400 230 C430 205 455 205 470 225 C445 250 420 250 400 230Z"/>

          <path d="M450 165 C425 145 420 125 430 110"/>
          <path d="M450 165 C470 145 490 145 505 155"/>

          <!-- Small buds -->
          <path d="M160 185 C140 165 140 145 155 135 C175 150 175 170 160 185Z"/>
          <path d="M160 185 C185 175 200 180 205 195 C185 210 170 200 160 185Z"/>
          <path d="M160 185 C145 195 135 215 145 230"/>

          <path d="M520 255 C500 230 505 210 525 200 C545 220 540 240 520 255Z"/>
          <path d="M520 255 C545 245 565 250 570 270 C550 285 530 275 520 255Z"/>

          <!-- Small decorative stems -->
          <path d="M120 350 C150 315 155 280 150 250"/>
          <path d="M150 300 C130 280 115 280 105 295"/>
          <path d="M150 325 C175 305 190 310 200 325"/>

          <path d="M465 350 C490 325 500 295 495 275"/>
          <path d="M490 320 C470 305 455 310 450 325"/>
          <path d="M490 300 C515 285 530 290 540 305"/>

        </g>

        <!-- Soft blush background accents -->
        <ellipse cx="285" cy="190" rx="65" ry="115" fill="#f5e2d9" opacity="0.35" transform="rotate(-25 285 190)"/>
        <ellipse cx="470" cy="180" rx="45" ry="85" fill="#e5e9da" opacity="0.4" transform="rotate(30 470 180)"/>

      </svg>

    </div>

  </section>


  <!-- =====================================================
       RESOURCE CATEGORIES
       ===================================================== -->

  <section class="resources-section" id="resources">

    <div class="section-heading">
      <p class="eyebrow">EXPLORE THE RESOURCES</p>
      <h2>Everything you need to plan your celebration.</h2>
      <p>
        From practical advice to creative inspiration, explore the resources
        that help make your wedding your own.
      </p>
    </div>


    <div class="resource-grid">


      <!-- WEDDING TIPS -->

      <article class="resource-card">

        <a class="resource-image" href="{{ '/wedding-tips/' | relative_url }}" aria-label="Explore Wedding Tips">

          <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">

            <g stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round">

              <rect x="28" y="22" width="62" height="78" rx="3"/>
              <path d="M45 22 V15 Q45 9 52 9 H65 Q72 9 72 15 V22"/>
              <path d="M40 42 L46 48 L56 36"/>
              <path d="M62 43 H79"/>
              <path d="M40 60 L46 66 L56 54"/>
              <path d="M62 61 H79"/>
              <path d="M40 78 L46 84 L56 72"/>
              <path d="M62 79 H79"/>

              <path d="M88 27 C102 20 110 25 112 38 C99 42 91 37 88 27Z"/>
              <path d="M91 43 C105 38 114 44 115 57 C101 61 94 54 91 43Z"/>
              <path d="M92 58 L103 90"/>

              <path d="M22 82 C10 70 8 58 15 51 C28 62 30 74 22 82Z"/>
              <path d="M22 82 L13 100"/>

              <path d="M72 91 C77 83 89 86 89 96 C89 103 81 108 77 112 C72 107 64 102 64 95 C64 89 69 86 72 91Z"/>

            </g>

          </svg>

        </a>

        <h3><a href="{{ '/wedding-tips/' | relative_url }}">Wedding Tips</a></h3>

        <p>
          Planning advice, timelines, checklists and answers to common wedding questions.
        </p>

        <a class="text-link" href="{{ '/wedding-tips/' | relative_url }}">Explore tips →</a>

      </article>


      <!-- WEDDING CRAFTS -->

      <article class="resource-card">

        <a class="resource-image" href="{{ '/wedding-crafts/' | relative_url }}" aria-label="Explore Wedding Crafts">

          <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">

            <g stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round">

              <!-- Scissors -->
              <circle cx="34" cy="83" r="12"/>
              <circle cx="56" cy="83" r="12"/>
              <path d="M42 74 L88 20"/>
              <path d="M49 74 L88 20"/>
              <path d="M42 74 L90 105"/>
              <path d="M49 74 L90 105"/>
              <path d="M88 20 Q95 10 102 17 Q108 25 97 30"/>

              <!-- Ribbon -->
              <path d="M10 55 C30 42 45 48 55 60 C70 77 85 74 105 58"/>
              <path d="M55 60 C42 78 38 91 45 102"/>
              <path d="M55 60 C68 42 82 37 94 43"/>

              <!-- Small heart -->
              <path d="M100 88 C94 80 82 83 84 93 C85 100 94 105 100 110 C106 104 115 98 115 91 C115 82 104 80 100 88Z"/>

            </g>

          </svg>

        </a>

        <h3><a href="{{ '/wedding-crafts/' | relative_url }}">Wedding Crafts</a></h3>

        <p>
          DIY projects, handmade decorations, printable ideas and personal touches.
        </p>

        <a class="text-link" href="{{ '/wedding-crafts/' | relative_url }}">Explore crafts →</a>

      </article>


      <!-- CEREMONY GUIDES -->

      <article class="resource-card">

        <a class="resource-image" href="{{ '/ceremony-guides/' | relative_url }}" aria-label="Explore Ceremony Guides">

          <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">

            <g stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round">

              <!-- Ceremony arch -->
              <path d="M20 105 V55 C20 25 42 10 60 10 C80 10 100 28 100 55 V105"/>
              <path d="M29 105 V56 C29 33 44 20 60 20 C77 20 91 35 91 56 V105"/>

              <!-- Draped fabric -->
              <path d="M20 48 C40 58 46 67 60 65 C77 62 86 49 100 48"/>
              <path d="M20 48 L28 83"/>
              <path d="M100 48 L92 83"/>

              <!-- Flowers -->
              <path d="M20 48 C10 36 14 23 25 20 C33 31 30 42 20 48Z"/>
              <path d="M32 34 C24 20 30 10 42 12 C46 25 41 34 32 34Z"/>
              <path d="M48 22 C43 8 52 0 62 5 C64 17 58 24 48 22Z"/>
              <path d="M76 24 C72 10 81 3 92 10 C92 21 85 28 76 24Z"/>

              <!-- Base -->
              <path d="M12 105 H108"/>
              <path d="M26 110 H94"/>

              <!-- Small leaves -->
              <path d="M22 55 C10 54 5 61 8 70 C19 69 24 62 22 55Z"/>
              <path d="M98 55 C110 54 115 61 112 70 C101 69 96 62 98 55Z"/>

            </g>

          </svg>

        </a>

        <h3><a href="{{ '/ceremony-guides/' | relative_url }}">Ceremony Guides</a></h3>

        <p>
          Ceremony structures, readings, rituals and ideas to make it personal.
        </p>

        <a class="text-link" href="{{ '/ceremony-guides/' | relative_url }}">Explore guides →</a>

      </article>


      <!-- VOW WORKSHOP -->

      <article class="resource-card">

        <a class="resource-image" href="{{ '/vow-workshop/' | relative_url }}" aria-label="Visit the Vow Workshop">

          <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">

            <g stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round">

              <!-- Open book -->
              <path d="M12 35 Q35 22 60 40 Q85 22 108 35 V91 Q85 79 60 96 Q35 79 12 91Z"/>
              <path d="M60 40 V96"/>
              <path d="M19 42 Q39 32 54 44"/>
              <path d="M19 53 Q39 43 54 55"/>
              <path d="M19 64 Q39 54 54 66"/>
              <path d="M66 44 Q83 32 101 42"/>
              <path d="M66 55 Q83 43 101 53"/>
              <path d="M66 66 Q83 54 101 64"/>

              <!-- Pencil -->
              <path d="M92 16 L106 5 L112 11 L98 24"/>
              <path d="M92 16 L98 24"/>
              <path d="M106 5 L112 11"/>

              <!-- Heart -->
              <path d="M57 67 C50 57 39 62 42 72 C44 79 52 84 57 88 C64 82 72 76 72 69 C72 60 62 58 57 67Z"/>

            </g>

          </svg>

        </a>

        <h3><a href="{{ '/vow-workshop/' | relative_url }}">Vow Workshop</a></h3>

        <p>
          Questions, prompts and exercises to help you write meaningful vows.
        </p>

        <a class="text-link" href="{{ '/vow-workshop/' | relative_url }}">Start writing →</a>

      </article>


      <!-- VENUES PER AREA -->

      <article class="resource-card">

        <a class="resource-image" href="{{ '/locations/' | relative_url }}" aria-label="Explore Venues by Area">

          <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">

            <g stroke="currentColor" fill="none" stroke-linecap="round" stroke-linejoin="round">

              <!-- Map -->
              <path d="M10 37 L42 23 L77 37 L110 20 V90 L77 105 L42 91 L10 105Z"/>
              <path d="M42 23 V91"/>
              <path d="M77 37 V105"/>

              <!-- Map roads -->
              <path d="M20 60 L100 50"/>
              <path d="M20 80 L95 70"/>
              <path d="M60 30 L60 97"/>

              <!-- Location pin -->
              <path d="M58 15 C58 3 75 0 82 10 C89 22 72 40 70 44 C67 40 58 25 58 15Z"/>
              <circle cx="73" cy="15" r="5"/>

              <!-- Small trees -->
              <path d="M18 45 L26 29 L34 45Z"/>
              <path d="M26 45 V53"/>
              <path d="M87 85 L95 69 L103 85Z"/>
              <path d="M95 85 V93"/>

            </g>

          </svg>

        </a>

        <h3><a href="{{ '/locations/' | relative_url }}">Venues per Area</a></h3>

        <p>
          Discover venues and local information across Guelph, Woodstock,
          Oxford County and London.
        </p>

        <a class="text-link" href="{{ '/locations/' | relative_url }}">Find venues →</a>

      </article>

    </div>

  </section>


  <!-- =====================================================
       FEATURED RESOURCES
       ===================================================== -->

  <section class="featured-section">

    <div class="featured-header">
      <p class="eyebrow">A LITTLE INSPIRATION</p>
      <h2>Ideas worth exploring.</h2>
      <p>Practical inspiration for making your celebration your own.</p>
    </div>


    <div class="featured-grid">


      <article class="featured-card">

        <a href="{{ '/ceremony-guides/' | relative_url }}">
          <img
            src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&w=900&q=85"
            alt="Wedding flowers arranged for a ceremony"
            loading="lazy">
        </a>

        <div class="featured-card-content">

          <p class="eyebrow">CEREMONY INSPIRATION</p>

          <h3>20 Meaningful Ceremony Rituals</h3>

          <p>
            Symbolic ideas to make your ceremony personal and memorable.
          </p>

          <a class="text-link" href="{{ '/ceremony-guides/' | relative_url }}">Explore rituals →</a>

        </div>

      </article>


      <article class="featured-card">

        <a href="{{ '/wedding-crafts/' | relative_url }}">
          <img
            src="https://images.unsplash.com/photo-1519225421980-888cbf7b4a13?auto=format&fit=crop&w=900&q=85"
            alt="Thoughtfully decorated wedding reception table"
            loading="lazy">
        </a>

        <div class="featured-card-content">

          <p class="eyebrow">CREATIVE IDEAS</p>

          <h3>DIY Decor Ideas That Actually Work</h3>

          <p>
            Creative, budget-friendly projects and personal touches for your wedding.
          </p>

          <a class="text-link" href="{{ '/wedding-crafts/' | relative_url }}">Explore crafts →</a>

        </div>

      </article>


      <article class="featured-card">

        <a href="{{ '/vow-workshop/' | relative_url }}">
          <img
            src="https://images.unsplash.com/photo-1511988617509-a57c8a288659?auto=format&fit=crop&w=900&q=85"
            alt="A couple sharing a meaningful moment"
            loading="lazy">
        </a>

        <div class="featured-card-content">

          <p class="eyebrow">VOW WORKSHOP</p>

          <h3>How to Write Personal Vows</h3>

          <p>
            A practical introduction to writing vows that sound like you.
          </p>

          <a class="text-link" href="{{ '/vow-workshop/' | relative_url }}">Start writing →</a>

        </div>

      </article>

    </div>

  </section>


  <!-- =====================================================
       LOCAL AREA
       ===================================================== -->

  <section class="local-focus">

    <div class="local-copy">

      <p class="eyebrow">ROOTED IN SOUTHWESTERN ONTARIO</p>

      <h2>Getting married in Guelph to London?</h2>

      <p>
        Discover wedding venues, local suppliers, planning advice and
        inspiration across Woodstock, Oxford County, Guelph and London.
      </p>

      <a class="button" href="{{ '/locations/' | relative_url }}">Explore the local guide →</a>

    </div>


    <!-- Hand-drawn regional signpost -->

    <div class="local-signpost">

      <svg viewBox="0 0 360 350" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Illustrated signpost pointing to Guelph, Woodstock and London">

        <g stroke="#244b38" fill="none" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

          <!-- Main post -->
          <path d="M180 75 V300"/>
          <path d="M172 75 V300"/>
          <path d="M180 75 L190 75 V300"/>

          <!-- Guelph sign -->
          <path d="M180 105 L305 105 L330 128 L305 151 L180 151Z" fill="#fbf9f3"/>
          <path d="M180 105 V151"/>
          <text x="245" y="136" font-size="18" fill="#183c2d" stroke="none" text-anchor="middle" font-family="Georgia, serif">Guelph</text>

          <!-- Woodstock sign -->
          <path d="M180 165 H60 L35 188 L60 211 H180Z" fill="#fbf9f3"/>
          <text x="108" y="195" font-size="17" fill="#183c2d" stroke="none" text-anchor="middle" font-family="Georgia, serif">Woodstock</text>

          <!-- London sign -->
          <path d="M180 225 L305 225 L330 248 L305 271 L180 271Z" fill="#fbf9f3"/>
          <text x="245" y="256" font-size="18" fill="#183c2d" stroke="none" text-anchor="middle" font-family="Georgia, serif">London</text>

          <!-- Small flowers -->
          <path d="M35 300 C45 270 55 255 65 240"/>
          <path d="M45 280 C25 267 18 270 12 280 C25 293 37 289 45 280Z"/>
          <path d="M55 265 C55 245 67 235 80 242 C79 258 69 266 55 265Z"/>
          <circle cx="45" cy="280" r="5" fill="#e8b6a4"/>

          <path d="M310 300 C300 280 285 260 280 245"/>
          <path d="M295 280 C310 264 325 265 330 277 C320 289 307 290 295 280Z"/>
          <path d="M285 260 C268 252 265 238 277 230 C291 240 294 250 285 260Z"/>
          <circle cx="295" cy="280" r="5" fill="#e8b6a4"/>

          <!-- Ground -->
          <path d="M20 305 Q90 290 150 305 Q225 320 340 300"/>
          <path d="M25 315 Q95 300 160 315"/>

        </g>

      </svg>

    </div>

  </section>


  <!-- =====================================================
       CLOSING MESSAGE
       ===================================================== -->

  <section class="home-note">

    <p class="eyebrow">A RESOURCE FOR EVERY COUPLE</p>

    <h2>Your wedding. Your values. Your way.</h2>

    <p>
      You don't need to have every detail figured out.
      Explore ideas, discover local options and create a celebration
      that reflects your relationship, your priorities and your story.
    </p>

  </section>


  <!-- Botanical decorative footer -->

  <svg class="botanical-divider" viewBox="0 0 1000 100" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">

    <g stroke="#617c65" fill="none" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round">

      <path d="M0 80 C150 20 250 110 400 65 S700 15 1000 75"/>

      <path d="M100 58 C80 25 60 20 45 30 C55 52 80 60 100 58Z"/>
      <path d="M100 58 C120 28 145 25 160 42 C145 63 120 68 100 58Z"/>

      <path d="M250 76 C230 45 215 42 195 50 C205 70 225 80 250 76Z"/>
      <path d="M250 76 C270 45 295 45 305 60 C290 82 270 85 250 76Z"/>

      <path d="M500 50 C480 20 465 15 450 25 C465 47 480 55 500 50Z"/>
      <path d="M500 50 C520 20 545 20 555 35 C540 55 520 60 500 50Z"/>

      <path d="M750 60 C730 30 715 25 700 35 C715 57 730 65 750 60Z"/>
      <path d="M750 60 C770 30 795 30 805 45 C790 65 770 70 750 60Z"/>

      <path d="M900 70 C880 35 865 30 850 40 C865 62 880 75 900 70Z"/>
      <path d="M900 70 C920 40 945 40 955 55 C940 75 920 80 900 70Z"/>

    </g>

  </svg>

</div>
