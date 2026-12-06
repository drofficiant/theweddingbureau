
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
   ========================================================== */

.home-page {
  --cream: #fffaf1;
  --paper: #fffdf8;
  --green: #193c2e;
  --green2: #365a40;
  --sage: #a6b18a;
  --sage-light: #e7ead8;
  --yellow: #f5c75d;
  --orange: #e99a48;
  --coral: #df846d;
  --pink: #f2d4c9;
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

.home-page a {
  color: inherit;
  text-decoration: none;
}

.home-page img {
  max-width: 100%;
  display: block;
}

.home-page h1,
.home-page h2,
.home-page h3 {
  font-family: 'Cormorant Garamond', Georgia, serif;
  color: var(--green);
  font-weight: 600;
  margin: 0;
}

.home-page p {
  margin-top: 0;
}

.home-page .eyebrow {
  color: var(--green2);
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
  background: var(--green2);
  color: white;
  border: 1px solid var(--green2);
  border-radius: 20px;
  font-size: 11px;
  font-weight: 600;
  transition: transform .2s ease, background .2s ease;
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
  min-height: 330px;
  padding: 22px 4.5%;
  background: var(--cream);
  gap: 15px;
  position: relative;
}

.home-page .hero-copy {
  max-width: 480px;
  text-align: center;
  justify-self: center;
  position: relative;
  z-index: 2;
}

.home-page .hero-copy h1 {
  font-family: 'Caveat', cursive;
  font-size: clamp(58px, 6.5vw, 86px);
  font-weight: 600;
  line-height: .83;
  letter-spacing: -1px;
  margin: 12px 0 20px;
}

.home-page .hero-description {
  max-width: 380px;
  margin: 0 auto;
  font-size: 14px;
  line-height: 1.65;
}

.home-page .hero-actions {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 20px;
}

.home-page .hero-art {
  width: 100%;
  height: 300px;
}

.home-page .hero-art svg {
  display: block;
  width: 100%;
  height: 100%;
}


/* ==========================================================
   HERO DECORATIVE FLOWERS
   ========================================================== */

.home-page .hero-flower {
  position: absolute;
  width: 85px;
  height: 190px;
  bottom: 8px;
  left: 0;
  opacity: .95;
  pointer-events: none;
}

.home-page .hero-flower svg {
  width: 100%;
  height: 100%;
}


/* ==========================================================
   TOPIC SECTION
   ========================================================== */

.home-page .resources-section {
  padding: 18px 4.5% 35px;
  background: var(--cream);
}

.home-page .section-heading {
  text-align: center;
  margin-bottom: 20px;
}

.home-page .section-heading h2 {
  font-size: clamp(30px, 3.3vw, 42px);
  line-height: 1;
}

.home-page .heading-decoration {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 13px;
}

.home-page .heading-decoration::before,
.home-page .heading-decoration::after {
  content: "";
  width: 19px;
  height: 19px;
  background: var(--yellow);
  clip-path: polygon(
    45% 0, 55% 0, 55% 38%, 100% 15%,
    100% 28%, 59% 49%, 100% 70%,
    100% 83%, 55% 61%, 55% 100%, 45% 100%,
    45% 61%, 0 83%, 0 70%, 41% 49%,
    0 28%, 0 15%, 45% 38%
  );
}

.home-page .resource-grid {
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 18px;
  max-width: 1450px;
  margin: auto;
}

.home-page .resource-card {
  min-width: 0;
}

.home-page .resource-image {
  height: 135px;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 8px;
}

.home-page .resource-image svg {
  width: 100%;
  max-width: 195px;
  height: 135px;
  overflow: visible;
  transition: transform .25s ease;
}

.home-page .resource-card:hover .resource-image svg {
  transform: translateY(-4px);
}

.home-page .resource-card h3 {
  font-size: 25px;
  line-height: 1;
  margin-bottom: 7px;
}

.home-page .resource-card p {
  font-size: 12px;
  line-height: 1.55;
  min-height: 55px;
  margin-bottom: 10px;
}

.home-page .resource-button {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 15px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 600;
  transition: transform .2s ease;
}

.home-page .resource-button:hover {
  transform: translateX(3px);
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
   FEATURED RESOURCES AND LOCAL AREA
   ========================================================== */

.home-page .lower-section {
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 28px;
  padding: 25px 3.5% 35px;
  background: var(--cream);
  align-items: stretch;
}

.home-page .featured-section {
  min-width: 0;
}

.home-page .featured-heading {
  margin-bottom: 17px;
}

.home-page .featured-heading h2 {
  font-size: 37px;
  line-height: 1;
}

.home-page .featured-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 13px;
}

.home-page .featured-card {
  background: var(--paper);
  border: 1px solid var(--border);
  border-radius: 9px;
  overflow: hidden;
  box-shadow: 0 2px 4px rgba(55, 43, 24, .05);
  transition: transform .2s ease;
}

.home-page .featured-card:hover {
  transform: translateY(-3px);
}

.home-page .featured-card-image {
  display: block;
  height: 140px;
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
  padding: 11px 12px 13px;
}

.home-page .featured-card h3 {
  font-size: 20px;
  line-height: 1.05;
  margin-bottom: 7px;
}

.home-page .featured-card p {
  font-size: 11px;
  line-height: 1.5;
  margin-bottom: 8px;
}

.home-page .featured-link {
  font-size: 11px;
  font-weight: 700;
  color: var(--green);
}


/* ==========================================================
   LOCAL AREA
   ========================================================== */

.home-page .local-focus {
  border-left: 1px solid #dfc5a9;
  padding: 12px 0 12px 28px;
  display: grid;
  grid-template-columns: 1fr .85fr;
  align-items: center;
  gap: 8px;
  min-width: 0;
}

.home-page .local-copy .eyebrow {
  display: flex;
  align-items: center;
  gap: 8px;
}

.home-page .local-copy h2 {
  font-size: clamp(30px, 3.2vw, 43px);
  line-height: .98;
  margin-bottom: 15px;
}

.home-page .local-copy p:not(.eyebrow) {
  font-size: 12px;
  line-height: 1.65;
  margin-bottom: 16px;
}

.home-page .local-art svg {
  width: 100%;
  height: auto;
  display: block;
}


/* ==========================================================
   BOTANICAL FOOTER BORDER
   ========================================================== */

.home-page .flower-footer {
  width: 100%;
  height: 100px;
  display: block;
  background: var(--cream);
}


/* ==========================================================
   RESPONSIVE
   ========================================================== */

@media (min-width: 1500px) {
  .home-page .home-hero {
    min-height: 355px;
  }

  .home-page .resource-image {
    height: 150px;
  }
}

@media (max-width: 950px) {

  .home-page .home-hero {
    min-height: 300px;
    grid-template-columns: 1fr 1fr;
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
    padding: 25px 0 10px;
    grid-template-columns: 1fr 1fr;
  }

}

@media (max-width: 650px) {

  .home-page .home-hero {
    grid-template-columns: 1fr;
    padding: 35px 20px 15px;
    gap: 0;
  }

  .home-page .hero-copy h1 {
    font-size: 66px;
  }

  .home-page .hero-art {
    height: 210px;
  }

  .home-page .hero-flower {
    display: none;
  }

  .home-page .resources-section {
    padding: 20px 17px 30px;
  }

  .home-page .resource-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 24px 15px;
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
    padding: 25px 17px;
  }

  .home-page .featured-grid {
    grid-template-columns: 1fr;
  }

  .home-page .featured-card {
    display: grid;
    grid-template-columns: 38% 1fr;
  }

  .home-page .featured-card-image {
    height: 100%;
    min-height: 140px;
  }

  .home-page .featured-card-content {
    padding: 13px;
  }

  .home-page .local-focus {
    grid-template-columns: 1fr .75fr;
    gap: 10px;
  }

  .home-page .local-copy h2 {
    font-size: 32px;
  }

  .home-page .flower-footer {
    height: 65px;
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
      <a class="button" href="#resources">Explore the resources →</a>
      <a class="button button-outline" href="{{ '/locations/' | relative_url }}">Find local venues</a>
    </div>

  </div>


  <!-- Illustrated Southwestern Ontario countryside -->

  <div class="hero-art">

    <svg viewBox="0 0 700 330" xmlns="http://www.w3.org/2000/svg"
         role="img" aria-label="Illustrated countryside with a farmhouse, trees and flowers">

      <defs>
        <linearGradient id="fieldGold" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0" stop-color="#f7d982"/>
          <stop offset="1" stop-color="#e9b94d"/>
        </linearGradient>
        <linearGradient id="fieldGreen" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0" stop-color="#dce5bd"/>
          <stop offset="1" stop-color="#a8bd83"/>
        </linearGradient>
      </defs>

      <!-- Sky and clouds -->
      <path d="M95 102 Q125 68 170 79 Q194 35 245 54 Q280 23 322 65 Q365 55 389 91"
            fill="none" stroke="#b9c8a0" stroke-width="3" stroke-linecap="round"/>

      <!-- Distant hills -->
      <path d="M0 176 Q110 112 235 153 Q360 93 485 150 Q590 112 700 157 L700 240 L0 240Z"
            fill="#dce5c3"/>

      <path d="M0 190 Q110 147 225 174 Q340 124 450 174 Q575 130 700 176"
            fill="none" stroke="#829d6e" stroke-width="3"/>

      <!-- Farmland -->
      <path d="M0 205 Q130 175 260 204 Q420 165 700 197 L700 330 L0 330Z"
            fill="url(#fieldGold)"/>

      <path d="M0 235 Q150 194 290 232 Q455 190 700 223 L700 330 L0 330Z"
            fill="url(#fieldGreen)"/>

      <path d="M0 255 Q130 215 300 250 Q460 210 700 242"
            fill="none" stroke="#8b9e69" stroke-width="3"/>

      <!-- Farmhouse -->
      <g stroke="#253d2d" stroke-width="3" stroke-linejoin="round">

        <path d="M385 163 L449 111 L515 163 V225 H385Z"
              fill="#f7e5bd"/>

        <path d="M375 165 L449 104 L525 165"
              fill="none" stroke-width="7"/>

        <path d="M385 165 L449 104 L525 165"
              fill="#e5a75d"/>

        <path d="M413 143 L449 113 L487 143"
              fill="#d8a16d"/>

        <rect x="433" y="176" width="31" height="49"
              fill="#9a6545"/>

        <rect x="399" y="177" width="20" height="22"
              fill="#c3d7d1"/>

        <rect x="478" y="177" width="20" height="22"
              fill="#c3d7d1"/>

        <path d="M443 176 V225 M433 199 H464"
              fill="none" stroke-width="1.5"/>

        <path d="M395 165 H510" stroke="#253d2d" stroke-width="2"/>

      </g>

      <!-- Large trees -->
      <g stroke="#35533a" stroke-width="3" stroke-linecap="round">

        <path d="M566 190 Q558 140 568 88" fill="none" stroke-width="8"/>
        <path d="M568 120 Q525 105 527 75 Q552 49 579 75 Q611 47 635 78 Q640 112 603 126 Q587 139 568 120Z"
              fill="#a8b77c"/>

        <path d="M640 190 Q640 145 653 110" fill="none" stroke-width="7"/>
        <path d="M647 135 Q613 120 618 92 Q641 68 662 92 Q688 77 698 104 Q696 132 671 143Z"
              fill="#b9c58b"/>

        <path d="M540 185 Q529 157 510 148" fill="none" stroke-width="5"/>
        <path d="M514 150 Q491 139 501 118 Q520 104 538 121 Q553 140 534 153Z"
              fill="#91aa72"/>

      </g>

      <!-- Curving country road -->
      <path d="M260 330 Q350 260 438 255 Q510 252 570 224"
            fill="none" stroke="#fff4d8" stroke-width="32" stroke-linecap="round"/>

      <path d="M260 330 Q350 260 438 255 Q510 252 570 224"
            fill="none" stroke="#d7bd82" stroke-width="2" stroke-dasharray="12 10"/>

      <!-- Field rows -->
      <g fill="none" stroke="#d5a74f" stroke-width="2" opacity=".8">
        <path d="M10 220 Q100 200 190 220"/>
        <path d="M0 245 Q105 218 215 246"/>
        <path d="M10 270 Q120 242 225 275"/>
        <path d="M510 205 Q600 185 700 205"/>
        <path d="M500 225 Q600 205 700 225"/>
      </g>

      <!-- Fence -->
      <g stroke="#6b573c" stroke-width="4" fill="none">
        <path d="M550 276 L685 246"/>
        <path d="M550 300 L685 270"/>
        <path d="M565 265 L565 307"/>
        <path d="M600 258 L600 293"/>
        <path d="M640 249 L640 284"/>
        <path d="M675 240 L675 275"/>
      </g>

      <!-- Meadow flowers -->
      <g stroke="#47613b" stroke-width="2" stroke-linecap="round">

        <path d="M55 320 Q50 282 58 252" fill="none"/>
        <path d="M55 291 Q35 276 25 286 Q35 303 55 291Z" fill="#8fae73"/>

        <path d="M105 324 Q110 282 120 270" fill="none"/>
        <path d="M110 300 Q92 282 83 294 Q94 310 110 300Z" fill="#a5bb7c"/>

        <path d="M155 323 Q153 280 165 258" fill="none"/>
        <path d="M158 291 Q140 278 130 290 Q142 305 158 291Z" fill="#9cb47a"/>

        <path d="M610 324 Q615 290 625 269" fill="none"/>
        <path d="M615 300 Q596 282 588 296 Q598 312 615 300Z" fill="#a5bb7c"/>

        <path d="M665 320 Q666 290 681 270" fill="none"/>
        <path d="M675 297 Q658 283 650 297 Q660 310 675 297Z" fill="#a5bb7c"/>

      </g>

      <!-- Flower heads -->
      <g stroke="#7a593d" stroke-width="1.4">

        <g transform="translate(58 250)">
          <circle r="6" fill="#8f493b"/>
          <g fill="#f3c84d">
            <ellipse cy="-11" rx="5" ry="8"/>
            <ellipse cy="11" rx="5" ry="8"/>
            <ellipse cx="-11" rx="8" ry="5"/>
            <ellipse cx="11" rx="8" ry="5"/>
          </g>
        </g>

        <g transform="translate(120 268)">
          <circle r="5" fill="#9a513d"/>
          <g fill="#df866d">
            <ellipse cy="-10" rx="5" ry="7"/>
            <ellipse cy="10" rx="5" ry="7"/>
            <ellipse cx="-10" rx="7" ry="5"/>
            <ellipse cx="10" rx="7" ry="5"/>
          </g>
        </g>

        <g transform="translate(165 256)">
          <circle r="5" fill="#9a513d"/>
          <g fill="#f3c84d">
            <ellipse cy="-9" rx="5" ry="7"/>
            <ellipse cy="9" rx="5" ry="7"/>
            <ellipse cx="-9" rx="7" ry="5"/>
            <ellipse cx="9" rx="7" ry="5"/>
          </g>
        </g>

        <g transform="translate(625 265)">
          <circle r="5" fill="#9a513d"/>
          <g fill="#df866d">
            <ellipse cy="-10" rx="5" ry="7"/>
            <ellipse cy="10" rx="5" ry="7"/>
            <ellipse cx="-10" rx="7" ry="5"/>
            <ellipse cx="10" rx="7" ry="5"/>
          </g>
        </g>

      </g>

    </svg>

  </div>


  <!-- Left floral decoration -->

  <div class="hero-flower" aria-hidden="true">

    <svg viewBox="0 0 85 190" xmlns="http://www.w3.org/2000/svg">

      <g fill="none" stroke="#47613b" stroke-width="2">
        <path d="M35 190 Q28 125 40 55"/>
        <path d="M35 143 Q12 121 8 133 Q14 150 35 143Z" fill="#a6b98a"/>
        <path d="M38 105 Q62 83 74 98 Q66 116 38 105Z" fill="#a6b98a"/>
        <path d="M40 67 Q22 49 17 60 Q22 76 40 67Z" fill="#a6b98a"/>
      </g>

      <g transform="translate(40 53)" fill="#ed9c49" stroke="#b86f40" stroke-width="1">
        <ellipse cy="-10" rx="6" ry="10"/>
        <ellipse cy="10" rx="6" ry="10"/>
        <ellipse cx="-10" rx="10" ry="6"/>
        <ellipse cx="10" rx="10" ry="6"/>
        <circle r="5" fill="#9b7040"/>
      </g>

      <g transform="translate(17 108)" fill="#e7a54a">
        <circle r="4"/>
        <ellipse cy="-7" rx="3" ry="5"/>
        <ellipse cy="7" rx="3" ry="5"/>
        <ellipse cx="-7" rx="5" ry="3"/>
        <ellipse cx="7" rx="5" ry="3"/>
      </g>

    </svg>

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
         aria-label="Wedding Tips">

        <svg viewBox="0 0 190 135" xmlns="http://www.w3.org/2000/svg">

          <ellipse cx="94" cy="82" rx="87" ry="48" fill="#e8ead7"/>

          <!-- Checklist -->
          <g transform="rotate(-6 92 72)">
            <rect x="52" y="19" width="83" height="99" rx="5"
                  fill="#fff6df" stroke="#344d37" stroke-width="3"/>

            <rect x="78" y="12" width="31" height="14" rx="5"
                  fill="#e6c58b" stroke="#344d37" stroke-width="2.5"/>

            <g stroke="#344d37" stroke-width="2" fill="none">
              <path d="M65 43 L72 50 L82 36"/>
              <path d="M65 62 L72 69 L82 55"/>
              <path d="M65 81 L72 88 L82 74"/>
              <path d="M65 100 L72 107 L82 93"/>
              <path d="M91 44 H119 M91 63 H119 M91 82 H119 M91 101 H119"/>
            </g>

            <path d="M104 87 C93 74 85 90 104 106 C124 90 115 74 104 87Z"
                  fill="#e98b75" stroke="#b76b59" stroke-width="1.5"/>
          </g>

          <!-- Leaves -->
          <g fill="#91a875" stroke="#35553a" stroke-width="2">
            <path d="M28 104 Q5 78 12 66 Q32 72 28 104Z"/>
            <path d="M27 88 Q36 61 49 62 Q49 82 27 88Z"/>
            <path d="M143 102 Q162 77 175 83 Q169 103 143 102Z"/>
            <path d="M145 80 Q144 57 157 51 Q168 69 145 80Z"/>
          </g>

        </svg>

      </a>

      <h3><a href="{{ '/wedding-tips/' | relative_url }}">Wedding Tips</a></h3>

      <p>Planning advice, timelines and answers to common questions.</p>

      <a class="resource-button" href="{{ '/wedding-tips/' | relative_url }}">
        Explore tips →
      </a>

    </article>



    <!-- WEDDING CRAFTS -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/wedding-crafts/' | relative_url }}"
         aria-label="Wedding Crafts">

        <svg viewBox="0 0 190 135" xmlns="http://www.w3.org/2000/svg">

          <ellipse cx="95" cy="83" rx="88" ry="47" fill="#f8e4ad"/>

          <!-- Scissors -->
          <g fill="none" stroke="#354c38" stroke-width="3" stroke-linecap="round">
            <circle cx="49" cy="91" r="13" fill="#f2d0c2"/>
            <circle cx="77" cy="98" r="13" fill="#f2d0c2"/>
            <path d="M58 82 L123 19 L132 25 L69 94"/>
            <path d="M69 83 L120 113"/>
            <path d="M69 83 L139 49"/>
          </g>

          <!-- Thread spool -->
          <g stroke="#6e5339" stroke-width="2">
            <rect x="123" y="72" width="29" height="48" rx="4" fill="#d9a46e"/>
            <path d="M120 72 H155 V80 H120Z" fill="#f2d6b3"/>
            <path d="M120 116 H155 V123 H120Z" fill="#f2d6b3"/>
            <path d="M125 85 H151 M125 92 H151 M125 99 H151 M125 106 H151"
                  fill="none"/>
          </g>

          <!-- Ribbon -->
          <path d="M20 112 Q50 83 87 112 Q107 127 122 109"
                fill="none" stroke="#e58c76" stroke-width="6"
                stroke-linecap="round"/>

          <!-- Small heart -->
          <path d="M94 42 C85 29 74 43 94 58 C113 43 103 29 94 42Z"
                fill="#e58c76" stroke="#b66b5a" stroke-width="1.5"/>

        </svg>

      </a>

      <h3><a href="{{ '/wedding-crafts/' | relative_url }}">Wedding Crafts</a></h3>

      <p>DIY projects, handmade decorations and personal touches.</p>

      <a class="resource-button" href="{{ '/wedding-crafts/' | relative_url }}">
        Get crafty →
      </a>

    </article>



    <!-- CEREMONY GUIDES -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/ceremony-guides/' | relative_url }}"
         aria-label="Ceremony Guides">

        <svg viewBox="0 0 190 135" xmlns="http://www.w3.org/2000/svg">

          <ellipse cx="95" cy="83" rx="88" ry="48" fill="#e6ead8"/>

          <!-- Arch -->
          <path d="M40 120 V69 Q40 12 95 12 Q150 12 150 69 V120"
                fill="none" stroke="#35533a" stroke-width="4"/>

          <path d="M52 120 V70 Q52 26 95 26 Q138 26 138 70 V120"
                fill="none" stroke="#d5a56b" stroke-width="3"/>

          <!-- Fabric -->
          <path d="M40 61 Q65 84 78 71 Q105 51 150 63"
                fill="none" stroke="#e8bd72" stroke-width="5"/>

          <path d="M40 61 L49 104 M150 63 L139 104"
                fill="none" stroke="#e8bd72" stroke-width="4"/>

          <!-- Flowers on arch -->
          <g fill="#e48d78" stroke="#a75f50" stroke-width="1.2">
            <circle cx="42" cy="59" r="5"/>
            <circle cx="55" cy="40" r="5"/>
            <circle cx="70" cy="27" r="5"/>
            <circle cx="91" cy="16" r="5"/>
            <circle cx="112" cy="19" r="5"/>
            <circle cx="130" cy="34" r="5"/>
            <circle cx="147" cy="55" r="5"/>
          </g>

          <g fill="#f4c65c" stroke="#b68a40" stroke-width="1">
            <circle cx="49" cy="48" r="4"/>
            <circle cx="80" cy="19" r="4"/>
            <circle cx="105" cy="14" r="4"/>
            <circle cx="138" cy="42" r="4"/>
          </g>

          <!-- Leaves -->
          <g fill="#8fa775" stroke="#35533a" stroke-width="1.5">
            <path d="M53 39 Q38 19 29 30 Q34 45 53 39Z"/>
            <path d="M68 26 Q63 5 77 4 Q85 17 68 26Z"/>
            <path d="M119 27 Q130 6 141 16 Q138 32 119 27Z"/>
            <path d="M145 58 Q161 39 169 52 Q165 68 145 58Z"/>
          </g>

        </svg>

      </a>

      <h3><a href="{{ '/ceremony-guides/' | relative_url }}">Ceremony Guides</a></h3>

      <p>Ceremony structures, readings, rituals and ideas to make it personal.</p>

      <a class="resource-button" href="{{ '/ceremony-guides/' | relative_url }}">
        Explore guides →
      </a>

    </article>



    <!-- VOW WORKSHOP -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/vow-workshop/' | relative_url }}"
         aria-label="Vow Workshop">

        <svg viewBox="0 0 190 135" xmlns="http://www.w3.org/2000/svg">

          <ellipse cx="95" cy="83" rx="88" ry="48" fill="#f4dcd2"/>

          <!-- Open book -->
          <path d="M95 37 Q58 21 29 33 L29 106 Q63 95 95 112Z"
                fill="#fff8e9" stroke="#354c38" stroke-width="3"/>

          <path d="M95 37 Q130 21 162 33 L162 106 Q128 95 95 112Z"
                fill="#fffaf0" stroke="#354c38" stroke-width="3"/>

          <path d="M95 37 V112" fill="none" stroke="#354c38" stroke-width="2"/>

          <!-- Text -->
          <g stroke="#a5a18d" stroke-width="1.5" stroke-linecap="round">
            <path d="M43 55 H81 M43 66 H81 M43 77 H77"/>
            <path d="M108 55 H147 M108 66 H147 M108 77 H140"/>
          </g>

          <!-- Book title -->
          <text x="56" y="47" font-size="12" font-family="Caveat"
                fill="#193c2e">Our Vows</text>

          <!-- Heart -->
          <path d="M96 87 C85 72 72 88 96 105 C119 88 107 72 96 87Z"
                fill="#e58d78"/>

          <!-- Pencil -->
          <g transform="rotate(25 143 52)">
            <rect x="139" y="17" width="8" height="62" rx="2"
                  fill="#e98b71" stroke="#5b4a36" stroke-width="1.5"/>
            <path d="M139 17 L143 7 L147 17Z" fill="#d7b47e"/>
          </g>

        </svg>

      </a>

      <h3><a href="{{ '/vow-workshop/' | relative_url }}">Vow Workshop</a></h3>

      <p>Questions and exercises to help you write meaningful vows.</p>

      <a class="resource-button" href="{{ '/vow-workshop/' | relative_url }}">
        Start writing →
      </a>

    </article>



    <!-- VENUES PER AREA -->

    <article class="resource-card">

      <a class="resource-image"
         href="{{ '/locations/' | relative_url }}"
         aria-label="Venues per Area">

        <svg viewBox="0 0 190 135" xmlns="http://www.w3.org/2000/svg">

          <ellipse cx="95" cy="83" rx="88" ry="48" fill="#e7ead9"/>

          <!-- Map -->
          <path d="M28 44 L73 30 L118 43 L162 28 V104 L118 119 L73 105 L28 119Z"
                fill="#f8edcf" stroke="#35533a" stroke-width="2.5"/>

          <path d="M73 30 V105 M118 43 V119"
                fill="none" stroke="#a2ae80" stroke-width="2"/>

          <!-- Roads -->
          <path d="M36 64 L154 51 M36 88 L154 76"
                fill="none" stroke="#d2b46d" stroke-width="3"/>

          <path d="M53 36 L69 111 M103 37 L135 114"
                fill="none" stroke="#d2b46d" stroke-width="2"/>

          <!-- Forest trees -->
          <g fill="#78946a" stroke="#35533a" stroke-width="1.5">
            <path d="M39 49 L49 27 L59 49Z"/>
            <path d="M49 49 V57"/>
            <path d="M130 91 L141 65 L152 91Z"/>
            <path d="M141 91 V100"/>
            <path d="M82 91 L91 71 L100 91Z"/>
            <path d="M91 91 V98"/>
          </g>

          <!-- Location pin -->
          <path d="M96 12 C78 12 74 30 96 54 C118 30 114 12 96 12Z"
                fill="#e89a77" stroke="#754c3b" stroke-width="2"/>

          <circle cx="96" cy="28" r="7" fill="#fff6e5" stroke="#754c3b" stroke-width="2"/>

        </svg>

      </a>

      <h3><a href="{{ '/locations/' | relative_url }}">Venues per Area</a></h3>

      <p>Discover venues and local information across Southwestern Ontario.</p>

      <a class="resource-button" href="{{ '/locations/' | relative_url }}">
        Find venues →
      </a>

    </article>


  </div>

</section>



<!-- ========================================================
     FEATURED RESOURCES + LOCAL FOCUS
     ======================================================== -->

<section class="lower-section">


  <!-- FEATURED ARTICLES -->

  <div class="featured-section">

    <div class="featured-heading">
      <h2 class="heading-decoration">Featured resources</h2>
    </div>

    <div class="featured-grid">


      <article class="featured-card">

        <a class="featured-card-image"
           href="{{ '/ceremony-guides/' | relative_url }}">

          <img
            src="https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=800&q=85"
            alt="Wedding flowers and ceremony details"
            loading="lazy">

        </a>

        <div class="featured-card-content">

          <h3>20 Meaningful Ceremony Rituals</h3>

          <p>Symbolic ideas to make your ceremony uniquely yours.</p>

          <a class="featured-link"
             href="{{ '/ceremony-guides/' | relative_url }}">
            Read more →
          </a>

        </div>

      </article>



      <article class="featured-card">

        <a class="featured-card-image"
           href="{{ '/wedding-crafts/' | relative_url }}">

          <img
            src="https://images.unsplash.com/photo-1519225421980-888cbf7b4a13?auto=format&fit=crop&w=800&q=85"
            alt="Wedding reception table decorated with flowers and candles"
            loading="lazy">

        </a>

        <div class="featured-card-content">

          <h3>DIY Decor Ideas (That Actually Work)</h3>

          <p>Creative, budget-friendly projects for your big day.</p>

          <a class="featured-link"
             href="{{ '/wedding-crafts/' | relative_url }}">
            Read more →
          </a>

        </div>

      </article>



      <article class="featured-card">

        <a class="featured-card-image"
           href="{{ '/vow-workshop/' | relative_url }}">

          <img
            src="https://images.unsplash.com/photo-1464366400600-7168b8af9bc3?auto=format&fit=crop&w=800&q=85"
            alt="Outdoor wedding ceremony setting"
            loading="lazy">

        </a>

        <div class="featured-card-content">

          <h3>How to Write Personal Vows</h3>

          <p>A step-by-step guide with prompts and examples.</p>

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

      <a class="button" href="{{ '/locations/' | relative_url }}">
        Explore the area →
      </a>

    </div>


    <!-- Illustrated regional signpost -->

    <div class="local-art">

      <svg viewBox="0 0 230 300" xmlns="http://www.w3.org/2000/svg"
           role="img" aria-label="Wooden signpost pointing to Guelph, Woodstock and London">

        <!-- Post -->
        <path d="M114 40 V273" stroke="#614b35" stroke-width="9"
              stroke-linecap="round"/>

        <path d="M110 40 V273" stroke="#a47c4d" stroke-width="2"/>

        <!-- Guelph sign -->
        <path d="M110 65 H210 L226 83 L210 101 H110Z"
              fill="#f8e5b9" stroke="#493e2e" stroke-width="3"/>

        <text x="162" y="90" text-anchor="middle"
              font-family="Caveat" font-size="22"
              fill="#263b2c">Guelph</text>

        <!-- Woodstock sign -->
        <path d="M110 125 H25 L9 143 L25 161 H110Z"
              fill="#f7e7c5" stroke="#493e2e" stroke-width="3"/>

        <text x="61" y="150" text-anchor="middle"
              font-family="Caveat" font-size="21"
              fill="#263b2c">Woodstock</text>

        <!-- London sign -->
        <path d="M110 185 H210 L226 203 L210 221 H110Z"
              fill="#f8e5b9" stroke="#493e2e" stroke-width="3"/>

        <text x="163" y="211" text-anchor="middle"
              font-family="Caveat" font-size="22"
              fill="#263b2c">London</text>

        <!-- Ground -->
        <path d="M15 277 Q90 264 220 277"
              fill="none" stroke="#8a9b68" stroke-width="3"/>

        <!-- Flowers -->
        <g stroke="#49613b" stroke-width="2" fill="none">

          <path d="M36 276 Q28 243 33 218"/>
          <path d="M33 251 Q12 234 8 246 Q17 262 33 251Z"/>

          <path d="M55 277 Q54 248 68 232"/>
          <path d="M59 258 Q43 244 39 254 Q48 267 59 258Z"/>

          <path d="M195 276 Q195 248 205 234"/>
          <path d="M199 256 Q180 241 176 253 Q186 267 199 256Z"/>

        </g>

        <!-- Flower heads -->
        <g fill="#f0b747" stroke="#9e7440" stroke-width="1">
          <g transform="translate(33 217)">
            <circle r="4"/>
            <ellipse cy="-8" rx="4" ry="6"/>
            <ellipse cy="8" rx="4" ry="6"/>
            <ellipse cx="-8" rx="6" ry="4"/>
            <ellipse cx="8" rx="6" ry="4"/>
          </g>

          <g transform="translate(68 231)">
            <circle r="4"/>
            <ellipse cy="-8" rx="4" ry="6"/>
            <ellipse cy="8" rx="4" ry="6"/>
            <ellipse cx="-8" rx="6" ry="4"/>
            <ellipse cx="8" rx="6" ry="4"/>
          </g>

          <g transform="translate(205 233)">
            <circle r="4"/>
            <ellipse cy="-8" rx="4" ry="6"/>
            <ellipse cy="8" rx="4" ry="6"/>
            <ellipse cx="-8" rx="6" ry="4"/>
            <ellipse cx="8" rx="6" ry="4"/>
          </g>
        </g>

        <!-- Leaves -->
        <g fill="#8da576" stroke="#49613b" stroke-width="1.5">
          <path d="M28 263 Q10 260 13 247 Q29 248 28 263Z"/>
          <path d="M45 270 Q48 251 62 251 Q62 267 45 270Z"/>
          <path d="M190 269 Q174 253 178 243 Q195 247 190 269Z"/>
        </g>

      </svg>

    </div>

  </div>

</section>



<!-- ========================================================
     FLOWER BORDER
     ======================================================== -->

<svg class="flower-footer" viewBox="0 0 1200 100"
     preserveAspectRatio="xMidYMax slice"
     xmlns="http://www.w3.org/2000/svg"
     aria-hidden="true">

  <path d="M0 80 Q150 55 300 80 Q450 55 600 80 Q750 55 900 80 Q1050 55 1200 80 V100 H0Z"
        fill="#e7ead8"/>

  <g fill="none" stroke="#627b50" stroke-width="2">

    <path d="M25 100 Q35 55 45 24"/>
    <path d="M45 74 Q18 53 8 65 Q19 82 45 74Z" fill="#a9bc8c"/>
    <path d="M45 55 Q65 37 78 49 Q68 68 45 55Z" fill="#a9bc8c"/>

    <path d="M190 100 Q195 66 215 40"/>
    <path d="M205 75 Q180 60 173 71 Q184 88 205 75Z" fill="#a9bc8c"/>
    <path d="M208 61 Q220 38 235 48 Q231 67 208 61Z" fill="#a9bc8c"/>

    <path d="M420 100 Q410 66 430 28"/>
    <path d="M418 72 Q394 56 385 70 Q398 86 418 72Z" fill="#a9bc8c"/>

    <path d="M690 100 Q700 60 714 34"/>
    <path d="M705 75 Q680 58 671 73 Q685 89 705 75Z" fill="#a9bc8c"/>

    <path d="M920 100 Q925 65 940 30"/>
    <path d="M930 77 Q908 60 897 74 Q910 90 930 77Z" fill="#a9bc8c"/>

    <path d="M1110 100 Q1105 62 1120 31"/>
    <path d="M1115 74 Q1090 56 1081 70 Q1095 88 1115 74Z" fill="#a9bc8c"/>

  </g>

  <g fill="#f2bf4d" stroke="#a87d3e" stroke-width="1.3">

    <g transform="translate(45 24)">
      <circle r="4"/>
      <ellipse cy="-9" rx="4" ry="6"/>
      <ellipse cy="9" rx="4" ry="6"/>
      <ellipse cx="-9" rx="6" ry="4"/>
      <ellipse cx="9" rx="6" ry="4"/>
    </g>

    <g transform="translate(215 40)">
      <circle r="4"/>
      <ellipse cy="-9" rx="4" ry="6"/>
      <ellipse cy="9" rx="4" ry="6"/>
      <ellipse cx="-9" rx="6" ry="4"/>
      <ellipse cx="9" rx="6" ry="4"/>
    </g>

    <g transform="translate(430 28)">
      <circle r="4"/>
      <ellipse cy="-9" rx="4" ry="6"/>
      <ellipse cy="9" rx="4" ry="6"/>
      <ellipse cx="-9" rx="6" ry="4"/>
      <ellipse cx="9" rx="6" ry="4"/>
    </g>

    <g transform="translate(714 34)">
      <circle r="4"/>
      <ellipse cy="-9" rx="4" ry="6"/>
      <ellipse cy="9" rx="4" ry="6"/>
      <ellipse cx="-9" rx="6" ry="4"/>
      <ellipse cx="9" rx="6" ry="4"/>
    </g>

    <g transform="translate(940 30)">
      <circle r="4"/>
      <ellipse cy="-9" rx="4" ry="6"/>
      <ellipse cy="9" rx="4" ry="6"/>
      <ellipse cx="-9" rx="6" ry="4"/>
      <ellipse cx="9" rx="6" ry="4"/>
    </g>

    <g transform="translate(1120 31)">
      <circle r="4"/>
      <ellipse cy="-9" rx="4" ry="6"/>
      <ellipse cy="9" rx="4" ry="6"/>
      <ellipse cx="-9" rx="6" ry="4"/>
      <ellipse cx="9" rx="6" ry="4"/>
    </g>

  </g>

  <g fill="#df8a70">
    <circle cx="140" cy="72" r="5"/>
    <circle cx="355" cy="76" r="5"/>
    <circle cx="580" cy="68" r="5"/>
    <circle cx="830" cy="72" r="5"/>
    <circle cx="1035" cy="75" r="5"/>
  </g>

</svg>


</div>

