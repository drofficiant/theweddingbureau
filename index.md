
---
layout: default
title: The Wedding Bureau | Southwestern Ontario Wedding Guide
description: Wedding tips, crafts, ceremony guides, vow-writing resources and local wedding venues across Southwestern Ontario.
---

<style>

/* ==========================================================
   THE WEDDING BUREAU
   HOMEPAGE DESIGN
   Elegant editorial style with botanical line illustrations
   ========================================================== */

/* GOOGLE FONTS */

@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=DM+Sans:wght@400;500;600;700&display=swap');


/* ==========================================================
   1. COLOUR PALETTE AND BASE STYLES
   ========================================================== */

.home-page {
  --cream: #fbf9f4;
  --white: #fffefa;
  --green: #193c2e;
  --green-light: #617965;
  --sage: #e8ebdf;
  --blush: #f4e5df;
  --peach: #d9a895;
  --gold: #c9ae72;
  --ink: #30332d;
  --muted: #74766e;
  --border: #e7e1d7;

  background: var(--cream);
  color: var(--ink);
  font-family: 'DM Sans', sans-serif;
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
  font-family: 'Cormorant Garamond', Georgia, serif;
  color: var(--green);
  font-weight: 500;
  margin-top: 0;
}

.home-page p {
  font-family: 'DM Sans', sans-serif;
}

.home-page a {
  text-decoration: none;
  color: inherit;
}

.home-page img {
  max-width: 100%;
}

.home-page .eyebrow {
  font-family: 'DM Sans', sans-serif;
  font-size: 10px;
  letter-spacing: 2.8px;
  text-transform: uppercase;
  color: var(--green-light);
  font-weight: 600;
  margin-bottom: 18px;
}


/* ==========================================================
   2. BUTTONS
   ========================================================== */

.home-page .button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  padding: 13px 23px;
  background: var(--green);
  color: white;
  border: 1px solid var(--green);
  border-radius: 3px;
  font-family: 'DM Sans', sans-serif;
  font-size: 12px;
  font-weight: 500;
  transition: all 0.25s ease;
}

.home-page .button:hover {
  background: #315843;
  border-color: #315843;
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
   3. HERO SECTION
   ========================================================== */

.home-page .home-hero {
  background: var(--cream);
  min-height: 540px;
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  align-items: center;
  gap: 45px;
  padding: 65px max(7%, calc((100% - 1250px) / 2));
}

.home-page .hero-copy {
  max-width: 520px;
  position: relative;
  z-index: 2;
}

.home-page .hero-copy h1 {
  font-size: clamp(55px, 6vw, 78px);
  line-height: 0.98;
  letter-spacing: -1.5px;
  margin-bottom: 25px;
}

.home-page .hero-description {
  max-width: 430px;
  font-size: 14px;
  line-height: 1.9;
  color: var(--muted);
}

.home-page .hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 30px;
}


/* Hero botanical illustration */

.home-page .hero-art {
  width: 100%;
  max-width: 610px;
  margin: auto;
}

.home-page .hero-art svg {
  width: 100%;
  height: auto;
  display: block;
}


/* ==========================================================
   4. SECTION HEADINGS
   ========================================================== */

.home-page .section-heading {
  text-align: center;
  max-width: 680px;
  margin: 0 auto 55px;
}

.home-page .section-heading h2 {
  font-size: clamp(35px, 4vw, 48px);
  line-height: 1.05;
  margin-bottom: 15px;
}

.home-page .section-heading > p:last-child {
  font-size: 13px;
  line-height: 1.9;
  color: var(--muted);
}


/* ==========================================================
   5. RESOURCE CATEGORIES
   ========================================================== */

.home-page .resources-section {
  background: var(--white);
  padding: 85px max(6%, calc((100% - 1280px) / 2)) 100px;
}

.home-page .resource-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 30px;
}

.home-page .resource-card {
  text-align: center;
  padding: 5px 8px 15px;
  transition: transform 0.3s ease;
}

.home-page .resource-card:hover {
  transform: translateY(-5px);
}

/* Illustration containers */

.home-page .resource-image {
  height: 155px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  margin-bottom: 24px;
  background: var(--cream);
  position: relative;
}

.home-page .resource-card:nth-child(2) .resource-image,
.home-page .resource-card:nth-child(4) .resource-image {
  background: var(--blush);
}

.home-page .resource-card:nth-child(3) .resource-image,
.home-page .resource-card:nth-child(5) .resource-image {
  background: var(--sage);
}

.home-page .resource-image svg {
  width: 115px;
  height: 115px;
  display: block;
  stroke: var(--green);
  fill: none;
  stroke-width: 1.25;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.home-page .resource-card h3 {
  font-size: 25px;
  line-height: 1.1;
  margin-bottom: 12px;
}

.home-page .resource-card p {
  font-size: 12px;
  line-height: 1.8;
  color: var(--muted);
  min-height: 65px;
  margin-bottom: 17px;
}

.home-page .text-link {
  display: inline-block;
  font-size: 11px;
  font-weight: 600;
  color: var(--green);
  border-bottom: 1px solid var(--peach);
  padding-bottom: 4px;
  transition: border-color 0.2s ease;
}

.home-page .text-link:hover {
  border-color: var(--green);
}


/* ==========================================================
   6. FEATURED RESOURCES
   ========================================================== */

.home-page .featured-section {
  padding: 85px max(6%, calc((100% - 1250px) / 2)) 95px;
  background: var(--cream);
}

.home-page .featured-header {
  text-align: center;
  margin-bottom: 40px;
}

.home-page .featured-header h2 {
  font-size: clamp(36px, 4vw, 48px);
  font-style: italic;
  margin-bottom: 12px;
}

.home-page .featured-header p {
  color: var(--muted);
  font-size: 13px;
}

.home-page .featured-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 25px;
}

.home-page .featured-card {
  background: var(--white);
  border: 1px solid var(--border);
  border-radius: 4px;
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.home-page .featured-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 30px rgba(25, 60, 46, 0.08);
}

.home-page .featured-card-image {
  display: block;
  height: 225px;
  overflow: hidden;
}

.home-page .featured-card-image img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.home-page .featured-card:hover img {
  transform: scale(1.04);
}

.home-page .featured-card-content {
  padding: 24px;
}

.home-page .featured-card-content .eyebrow {
  font-size: 9px;
  margin-bottom: 12px;
}

.home-page .featured-card h3 {
  font-size: 25px;
  line-height: 1.1;
  margin-bottom: 12px;
}

.home-page .featured-card p:not(.eyebrow) {
  font-size: 12px;
  line-height: 1.8;
  color: var(--muted);
  margin-bottom: 18px;
}


/* ==========================================================
   7. LOCAL AREA
   ========================================================== */

.home-page .local-focus {
  display: grid;
  grid-template-columns: 1fr 0.8fr;
  align-items: center;
  gap: 50px;
  padding: 75px max(9%, calc((100% - 1100px) / 2));
  background: var(--sage);
}

.home-page .local-copy {
  max-width: 540px;
}

.home-page .local-copy h2 {
  font-size: clamp(42px, 5vw, 57px);
  line-height: 1.05;
  margin-bottom: 20px;
}

.home-page .local-copy p:not(.eyebrow) {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.9;
  max-width: 430px;
  margin-bottom: 25px;
}

.home-page .local-art {
  max-width: 360px;
  width: 100%;
  margin: auto;
}

.home-page .local-art svg {
  display: block;
  width: 100%;
  height: auto;
}


/* ==========================================================
   8. CLOSING SECTION
   ========================================================== */

.home-page .home-note {
  padding: 90px 25px;
  text-align: center;
  background: var(--cream);
}

.home-page .home-note h2 {
  font-size: clamp(37px, 4vw, 48px);
  margin-bottom: 18px;
}

.home-page .home-note > p:last-child {
  max-width: 650px;
  margin: auto;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.9;
}


/* ==========================================================
   9. BOTANICAL FOOTER DIVIDER
   ========================================================== */

.home-page .botanical-footer {
  display: block;
  width: 100%;
  max-width: 1300px;
  height: auto;
  margin: auto;
  padding: 0 25px 20px;
}


/* ==========================================================
   10. RESPONSIVE DESIGN
   ========================================================== */

@media (max-width: 1000px) {

  .home-page .home-hero {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 65px 7% 45px;
  }

  .home-page .hero-copy {
    margin: auto;
  }

  .home-page .hero-description {
    margin-left: auto;
    margin-right: auto;
  }

  .home-page .hero-actions {
    justify-content: center;
  }

  .home-page .hero-art {
    max-width: 520px;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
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
    font-size: 54px;
  }

  .home-page .hero-art {
    margin-top: 15px;
  }

  .home-page .resources-section,
  .home-page .featured-section {
    padding: 60px 20px;
  }

  .home-page .section-heading {
    margin-bottom: 35px;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 28px 12px;
  }

  .home-page .resource-image {
    height: 125px;
  }

  .home-page .resource-image svg {
    width: 95px;
    height: 95px;
  }

  .home-page .resource-card h3 {
    font-size: 21px;
  }

  .home-page .resource-card p {
    font-size: 11px;
    min-height: 75px;
  }

  .home-page .featured-grid {
    grid-template-columns: 1fr;
    max-width: 450px;
    margin: auto;
  }

  .home-page .featured-card-image {
    height: 210px;
  }

  .home-page .local-focus {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 60px 25px;
  }

  .home-page .local-copy p:not(.eyebrow) {
    margin-left: auto;
    margin-right: auto;
  }

  .home-page .local-art {
    max-width: 280px;
  }

  .home-page .home-note {
    padding: 65px 25px;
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
      <a class="button" href="#resources">Explore the resources <span>→</span></a>
      <a class="button button-outline" href="{{ '/locations/' | relative_url }}">Find local venues</a>
    </div>

  </div>


  <!-- Elegant botanical illustration -->

  <div class="hero-art">

    <svg viewBox="0 0 600 430" xmlns="http://www.w3.org/2000/svg"
         role="img" aria-label="Elegant botanical flower illustration">

      <!-- Subtle background shapes -->
      <ellipse cx="260" cy="205" rx="90" ry="145"
               fill="#f4e5df" opacity="0.35"
               transform="rotate(-25 260 205)"/>

      <ellipse cx="435" cy="205" rx="65" ry="110"
               fill="#e8ebdf" opacity="0.5"
               transform="rotate(25 435 205)"/>

      <g stroke="#244b38" fill="none" stroke-width="1.45"
         stroke-linecap="round" stroke-linejoin="round">

        <!-- Main stem -->
        <path d="M250 395 C245 330 255 270 230 215 C205 165 190 115 205 65"/>

        <!-- Second stem -->
        <path d="M250 395 C310 325 345 260 405 220 C445 190 465 135 475 85"/>

        <!-- Main flower, upper left -->
        <g transform="translate(205 65)">
          <path d="M0 0 C-28 -35 -20 -65 0 -78 C22 -54 23 -25 0 0Z"/>
          <path d="M0 0 C-42 -18 -65 -5 -65 18 C-35 38 -12 24 0 0Z"/>
          <path d="M0 0 C20 -40 48 -42 62 -22 C55 10 25 22 0 0Z"/>
          <path d="M0 0 C-5 35 12 55 35 52 C45 23 25 5 0 0Z"/>
          <path d="M0 0 C-20 25 -42 35 -55 20"/>
          <circle cx="0" cy="0" r="6"/>
        </g>

        <!-- Main flower, upper right -->
        <g transform="translate(475 85)">
          <path d="M0 0 C-25 -34 -18 -65 0 -78 C22 -54 23 -25 0 0Z"/>
          <path d="M0 0 C-40 -20 -65 -5 -65 18 C-35 38 -12 24 0 0Z"/>
          <path d="M0 0 C20 -40 48 -42 62 -22 C55 10 25 22 0 0Z"/>
          <path d="M0 0 C-5 35 12 55 35 52 C45 23 25 5 0 0Z"/>
          <circle cx="0" cy="0" r="6"/>
        </g>

        <!-- Lower flower -->
        <g transform="translate(325 285)">
          <path d="M0 0 C-25 -32 -20 -60 0 -70 C22 -50 22 -20 0 0Z"/>
          <path d="M0 0 C-40 -15 -58 0 -55 20 C-30 37 -10 20 0 0Z"/>
          <path d="M0 0 C25 -30 50 -32 60 -10 C52 15 25 20 0 0Z"/>
          <path d="M0 0 C-5 30 10 48 30 45 C40 20 22 5 0 0Z"/>
          <circle cx="0" cy="0" r="5"/>
        </g>

        <!-- Leaves on left stem -->
        <path d="M230 215 C190 195 165 198 150 220 C178 248 210 240 230 215Z"/>
        <path d="M230 215 C255 180 285 170 308 185 C290 217 260 230 230 215Z"/>

        <path d="M245 300 C205 280 180 285 165 307 C192 328 220 325 245 300Z"/>
        <path d="M245 300 C270 265 298 258 320 275 C302 303 270 315 245 300Z"/>

        <!-- Leaves on right stem -->
        <path d="M405 220 C370 190 350 185 330 202 C350 230 380 238 405 220Z"/>
        <path d="M405 220 C435 185 465 180 485 200 C462 228 432 238 405 220Z"/>

        <path d="M360 285 C335 255 310 250 292 265 C310 292 340 300 360 285Z"/>
        <path d="M360 285 C390 255 418 253 438 270 C418 298 385 303 360 285Z"/>

        <!-- Small side stems -->
        <path d="M175 275 C135 250 110 258 98 280"/>
        <path d="M175 275 C150 295 145 315 155 335"/>

        <path d="M500 255 C530 230 555 235 565 255"/>
        <path d="M500 255 C520 280 518 300 505 315"/>

        <!-- Small buds -->
        <path d="M205 150 C185 128 190 108 205 100 C223 118 220 137 205 150Z"/>
        <path d="M205 150 C228 135 247 140 250 157 C232 175 215 165 205 150Z"/>

        <path d="M435 150 C420 130 425 110 440 103 C455 120 452 138 435 150Z"/>

        <!-- Small leaves -->
        <path d="M110 350 C90 335 75 340 70 355 C85 370 102 365 110 350Z"/>
        <path d="M520 345 C540 328 558 335 563 350 C548 365 530 360 520 345Z"/>

        <!-- Fine ground stems -->
        <path d="M75 400 C95 365 110 350 125 340"/>
        <path d="M520 405 C505 375 490 360 480 350"/>

      </g>

    </svg>

  </div>

</section>



<!-- ========================================================
     EXPLORE THE RESOURCES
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

        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">

          <g>

            <rect x="28" y="22" width="63" height="79" rx="2"/>
            <path d="M43 22 V15 Q43 10 50 10 H68 Q75 10 75 15 V22"/>

            <path d="M40 43 L46 49 L55 37"/>
            <path d="M63 44 H80"/>

            <path d="M40 62 L46 68 L55 56"/>
            <path d="M63 63 H80"/>

            <path d="M40 81 L46 87 L55 75"/>
            <path d="M63 82 H80"/>

            <path d="M91 28 C104 20 113 26 114 38 C103 44 94 39 91 28Z"/>
            <path d="M94 45 C108 39 116 47 116 59 C104 65 96 57 94 45Z"/>
            <path d="M99 59 L106 91"/>

            <path d="M19 83 C7 70 8 58 17 51 C30 62 29 75 19 83Z"/>

          </g>

        </svg>

      </a>

      <h3><a href="{{ '/wedding-tips/' | relative_url }}">Wedding Tips</a></h3>

      <p>
        Planning advice, timelines, checklists and answers to common
        wedding questions.
      </p>

      <a class="text-link" href="{{ '/wedding-tips/' | relative_url }}">Explore tips →</a>

    </article>



    <!-- WEDDING CRAFTS -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/wedding-crafts/' | relative_url }}"
         aria-label="Explore Wedding Crafts">

        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">

          <g>

            <!-- Scissors -->
            <circle cx="31" cy="84" r="11"/>
            <circle cx="54" cy="84" r="11"/>
            <path d="M39 75 L91 18"/>
            <path d="M47 75 L91 18"/>
            <path d="M39 75 L91 106"/>
            <path d="M47 75 L91 106"/>

            <!-- Ribbon -->
            <path d="M10 54 C30 42 44 46 56 59 C70 75 88 74 108 57"/>
            <path d="M56 59 C42 78 38 91 44 101"/>
            <path d="M56 59 C72 42 84 38 96 44"/>

            <!-- Thread -->
            <path d="M88 105 Q98 96 108 105"/>
            <path d="M94 100 L94 90"/>
            <path d="M102 102 L102 92"/>

          </g>

        </svg>

      </a>

      <h3><a href="{{ '/wedding-crafts/' | relative_url }}">Wedding Crafts</a></h3>

      <p>
        DIY projects, handmade decorations, printable ideas and personal
        touches.
      </p>

      <a class="text-link" href="{{ '/wedding-crafts/' | relative_url }}">Explore crafts →</a>

    </article>



    <!-- CEREMONY GUIDES -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/ceremony-guides/' | relative_url }}"
         aria-label="Explore Ceremony Guides">

        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">

          <g>

            <!-- Arch -->
            <path d="M17 105 V55 C17 25 37 10 60 10 C83 10 103 25 103 55 V105"/>
            <path d="M26 105 V56 C26 31 42 19 60 19 C78 19 94 31 94 56 V105"/>

            <!-- Fabric -->
            <path d="M17 47 C36 57 45 68 60 65 C76 62 88 50 103 47"/>
            <path d="M17 47 L25 82"/>
            <path d="M103 47 L95 82"/>

            <!-- Flowers -->
            <path d="M20 47 C8 34 14 21 25 20 C35 31 31 42 20 47Z"/>
            <path d="M34 31 C25 17 31 8 43 10 C48 22 43 32 34 31Z"/>
            <path d="M51 19 C46 6 56 0 66 5 C67 16 61 23 51 19Z"/>
            <path d="M76 23 C71 10 82 4 92 11 C92 23 85 28 76 23Z"/>

            <!-- Base -->
            <path d="M12 105 H108"/>
            <path d="M23 111 H97"/>

          </g>

        </svg>

      </a>

      <h3><a href="{{ '/ceremony-guides/' | relative_url }}">Ceremony Guides</a></h3>

      <p>
        Ceremony structures, readings, rituals and ideas to make it
        personal.
      </p>

      <a class="text-link" href="{{ '/ceremony-guides/' | relative_url }}">Explore guides →</a>

    </article>



    <!-- VOW WORKSHOP -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/vow-workshop/' | relative_url }}"
         aria-label="Visit the Vow Workshop">

        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">

          <g>

            <!-- Open book -->
            <path d="M12 35 Q36 23 60 40 Q84 23 108 35 V92 Q84 80 60 96 Q36 80 12 92Z"/>
            <path d="M60 40 V96"/>

            <!-- Text lines -->
            <path d="M20 44 Q40 34 53 47"/>
            <path d="M20 56 Q40 46 53 59"/>
            <path d="M20 68 Q40 58 53 71"/>

            <path d="M67 47 Q84 34 100 44"/>
            <path d="M67 59 Q84 46 100 56"/>
            <path d="M67 71 Q84 58 100 68"/>

            <!-- Pencil -->
            <path d="M91 16 L105 5 L113 12 L99 25"/>
            <path d="M91 16 L99 25"/>

            <!-- Heart -->
            <path d="M60 84 C53 76 43 80 46 90 C48 97 55 101 60 105 C67 100 74 94 74 87 C74 78 64 76 60 84Z"/>

          </g>

        </svg>

      </a>

      <h3><a href="{{ '/vow-workshop/' | relative_url }}">Vow Workshop</a></h3>

      <p>
        Questions, prompts and exercises to help you write meaningful
        vows.
      </p>

      <a class="text-link" href="{{ '/vow-workshop/' | relative_url }}">Start writing →</a>

    </article>



    <!-- VENUES -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/locations/' | relative_url }}"
         aria-label="Explore Venues per Area">

        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">

          <g>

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

            <!-- Trees -->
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



<!-- ========================================================
     FEATURED RESOURCES
     ======================================================== -->

<section class="featured-section">

  <div class="featured-header">

    <p class="eyebrow">A LITTLE INSPIRATION</p>

    <h2>Ideas worth exploring.</h2>

    <p>Practical inspiration for making your celebration your own.</p>

  </div>


  <div class="featured-grid">


    <article class="featured-card">

      <a class="featured-card-image"
         href="{{ '/ceremony-guides/' | relative_url }}">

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

      <a class="featured-card-image"
         href="{{ '/wedding-crafts/' | relative_url }}">

        <img
          src="https://images.unsplash.com/photo-1519225421980-888cbf7b4a13?auto=format&fit=crop&w=900&q=85"
          alt="Thoughtfully decorated wedding reception table"
          loading="lazy">

      </a>

      <div class="featured-card-content">

        <p class="eyebrow">CREATIVE IDEAS</p>

        <h3>DIY Decor Ideas That Actually Work</h3>

        <p>
          Creative, budget-friendly projects and personal touches for
          your wedding.
        </p>

        <a class="text-link" href="{{ '/wedding-crafts/' | relative_url }}">Explore crafts →</a>

      </div>

    </article>



    <article class="featured-card">

      <a class="featured-card-image"
         href="{{ '/vow-workshop/' | relative_url }}">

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



<!-- ========================================================
     SOUTHWESTERN ONTARIO LOCAL GUIDE
     ======================================================== -->

<section class="local-focus">

  <div class="local-copy">

    <p class="eyebrow">ROOTED IN SOUTHWESTERN ONTARIO</p>

    <h2>Getting married in Guelph to London?</h2>

    <p>
      Discover wedding venues, local suppliers, planning advice and
      inspiration across Woodstock, Oxford County, Guelph and London.
    </p>

    <a class="button" href="{{ '/locations/' | relative_url }}">
      Explore the local guide →
    </a>

  </div>


  <!-- Illustrated local signpost -->

  <div class="local-art">

    <svg viewBox="0 0 360 350"
         xmlns="http://www.w3.org/2000/svg"
         role="img"
         aria-label="Signpost showing Guelph, Woodstock and London">

      <g stroke="#244b38" fill="none"
         stroke-width="1.5"
         stroke-linecap="round"
         stroke-linejoin="round">

        <!-- Signpost -->
        <path d="M180 55 V300"/>
        <path d="M174 55 V300"/>

        <!-- Guelph -->
        <path d="M180 100 H305 L330 123 L305 146 H180Z"
              fill="#fbf9f4"/>
        <text x="248" y="130"
              text-anchor="middle"
              font-family="Cormorant Garamond, Georgia, serif"
              font-size="21"
              fill="#193c2e"
              stroke="none">Guelph</text>

        <!-- Woodstock -->
        <path d="M180 165 H60 L35 188 L60 211 H180Z"
              fill="#fbf9f4"/>
        <text x="108" y="195"
              text-anchor="middle"
              font-family="Cormorant Garamond, Georgia, serif"
              font-size="20"
              fill="#193c2e"
              stroke="none">Woodstock</text>

        <!-- London -->
        <path d="M180 230 H305 L330 253 L305 276 H180Z"
              fill="#fbf9f4"/>
        <text x="248" y="260"
              text-anchor="middle"
              font-family="Cormorant Garamond, Georgia, serif"
              font-size="21"
              fill="#193c2e"
              stroke="none">London</text>

        <!-- Decorative flowers -->
        <path d="M35 305 C45 270 55 250 65 235"/>
        <path d="M65 270 C45 252 30 257 25 270 C40 282 55 280 65 270Z"/>
        <path d="M65 270 C65 245 80 235 92 245 C90 262 80 272 65 270Z"/>
        <circle cx="65" cy="270" r="4" fill="#d9a895"/>

        <path d="M300 305 C290 275 280 260 270 245"/>
        <path d="M285 275 C305 255 320 260 325 275 C310 288 295 285 285 275Z"/>
        <path d="M275 255 C260 245 258 232 270 225 C283 237 285 247 275 255Z"/>
        <circle cx="285" cy="275" r="4" fill="#d9a895"/>

        <!-- Ground -->
        <path d="M20 310 Q90 295 155 310 Q230 320 340 305"/>

      </g>

    </svg>

  </div>

</section>



<!-- ========================================================
     CLOSING MESSAGE
     ======================================================== -->

<section class="home-note">

  <p class="eyebrow">A RESOURCE FOR EVERY COUPLE</p>

  <h2>Your wedding. Your values. Your way.</h2>

  <p>
    You don't need to have every detail figured out. Explore ideas,
    discover local options and create a celebration that reflects
    your relationship, your priorities and your story.
  </p>

</section>



<!-- ========================================================
     BOTANICAL FOOTER DECORATION
     ======================================================== -->

<svg class="botanical-footer"
     viewBox="0 0 1100 100"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true">

  <g stroke="#617965" fill="none"
     stroke-width="1.3"
     stroke-linecap="round"
     stroke-linejoin="round">

    <path d="M0 70 C150 20 240 100 380 60 S700 20 1100 70"/>

    <path d="M100 55 C80 25 60 20 45 30 C55 50 80 60 100 55Z"/>
    <path d="M100 55 C120 25 145 25 160 40 C145 60 120 65 100 55Z"/>

    <path d="M300 72 C280 45 260 40 245 50 C260 70 280 78 300 72Z"/>
    <path d="M300 72 C320 45 340 45 355 60 C340 80 320 82 300 72Z"/>

    <path d="M550 50 C530 20 510 15 495 25 C510 47 530 55 550 50Z"/>
    <path d="M550 50 C570 20 595 20 610 35 C595 55 570 60 550 50Z"/>

    <path d="M800 60 C780 30 760 25 745 35 C760 55 780 65 800 60Z"/>
    <path d="M800 60 C820 30 845 30 860 45 C845 65 820 70 800 60Z"/>

    <path d="M1000 70 C980 40 960 35 945 45 C960 65 980 75 1000 70Z"/>
    <path d="M1000 70 C1020 40 1045 40 1060 55 C1045 75 1020 80 1000 70Z"/>

  </g>

</svg>


</div>
