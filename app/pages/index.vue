<script setup lang="ts">
const squareOrder = 'https://adams-street-espresso.square.site/s/order'
const apparelStore = 'https://adams-street-apparel.spiritsale.com/'
const year = new Date().getFullYear()

const specials = [
  { name: 'Meg-ster', detail: 'Energy-infused, bright, and made to wake you up.', price: '$5.50', image: '/images/megster.jpeg', item: '582' },
  { name: 'Snowstorm', detail: 'A cool, creamy favorite for a little afternoon lift.', price: '$5.30+', image: '/images/snowstorm.png', item: '27' },
  { name: 'Turkey Bacon Ranch', detail: 'Toasted panini, savory turkey, bacon, and ranch.', price: '$10.70', image: '/images/turkey-bacon-ranch.jpeg', item: '116' }
]

const hours = [
  { day: 'Monday', time: 'Closed' },
  { day: 'Tuesday – Friday', time: '7:00 am – 2:30 pm' },
  { day: 'Saturday', time: '8:30 am – 1:30 pm' },
  { day: 'Sunday', time: 'Closed' }
]

useSeoMeta({
  title: 'Adams Street Espresso | Creston, Iowa',
  description: 'Coffee, brunch, and good company at 213 West Adams Street in Creston, Iowa.',
  ogTitle: 'Adams Street Espresso',
  ogDescription: 'Your neighborhood coffee stop in Creston, Iowa.',
  ogImage: '/images/shop-interior.jpg',
  twitterCard: 'summary_large_image'
})
</script>

<template>
  <div class="site-shell">
    <div class="announcement-bar">
      <p>213 West Adams Street <span aria-hidden="true">·</span> Creston, Iowa</p>
      <a href="tel:+16417825353">Call us <span>641-782-5353</span></a>
    </div>

    <header class="site-header">
      <NuxtLink
        to="/"
        class="brand"
        aria-label="Adams Street Espresso home"
      >
        <img
          src="/images/logo.png"
          alt="Adams Street Espresso"
          width="90"
          height="90"
        >
        <span class="brand-name">Adams Street <em>Espresso</em></span>
      </NuxtLink>
      <nav
        class="desktop-nav"
        aria-label="Main navigation"
      >
        <a href="#story">Our story</a>
        <a href="#specials">The menu</a>
        <a href="#visit">Find us</a>
        <a
          class="nav-order"
          :href="squareOrder"
          target="_blank"
          rel="noreferrer"
        >Order online <UIcon name="i-lucide-arrow-up-right" /></a>
      </nav>
      <details class="mobile-nav">
        <summary aria-label="Open navigation menu">
          <UIcon name="i-lucide-menu" /><span>Menu</span>
        </summary>
        <nav aria-label="Mobile navigation">
          <a href="#story">Our story</a>
          <a href="#specials">The menu</a>
          <a href="#visit">Find us</a>
          <a
            :href="squareOrder"
            target="_blank"
            rel="noreferrer"
          >Order online</a>
        </nav>
      </details>
    </header>

    <main>
      <section
        class="hero"
        aria-labelledby="hero-title"
      >
        <div class="hero-copy">
          <p class="eyebrow">
            <span /> A neighborhood coffeehouse
          </p>
          <h1 id="hero-title">
            Your cup of<br><em>small-town</em><br>comfort.
          </h1>
          <p class="hero-description">
            Good coffee, warm plates, and the kind of welcome that makes a regular out of you.
          </p>
          <div class="hero-actions">
            <a
              class="button button-dark"
              :href="squareOrder"
              target="_blank"
              rel="noreferrer"
            >Order online <UIcon name="i-lucide-arrow-up-right" /></a>
            <a
              class="text-link"
              href="#specials"
            >See what’s brewing <UIcon name="i-lucide-arrow-down" /></a>
          </div>
          <div class="hero-note">
            <span class="note-star">✳</span><span>Made with care<br>in Creston, Iowa</span>
          </div>
        </div>
        <div class="hero-image-wrap">
          <img
            class="hero-image"
            src="/images/shop-interior.jpg"
            alt="Warm, welcoming coffeehouse interior"
            fetchpriority="high"
          >
          <div class="hero-image-caption">
            <span>Pull up a chair</span><span>Since day one</span>
          </div>
          <div
            class="round-stamp"
            aria-label="Coffee, brunch, and good company"
          >
            <span>COFFEE · BRUNCH · GOOD COMPANY ·</span>
          </div>
        </div>
      </section>

      <section
        class="hours-ribbon"
        aria-label="Today's opening hours"
      >
        <span class="ribbon-label">Come on in</span>
        <span>Tue–Fri <strong>7 am – 2:30 pm</strong></span>
        <span class="ribbon-divider" />
        <span>Saturday <strong>8:30 am – 1:30 pm</strong></span>
        <a href="#visit">Plan your visit <UIcon name="i-lucide-arrow-right" /></a>
      </section>

      <section
        id="story"
        class="story-section section-wrap"
      >
        <div class="story-photo-frame">
          <img
            src="/images/owner-story.png"
            alt="A glimpse inside Adams Street Espresso"
            loading="lazy"
          >
          <span class="photo-index">01 / A PLACE TO GATHER</span>
        </div>
        <div class="story-copy">
          <p class="eyebrow">
            A new chapter, same warm welcome
          </p>
          <h2>Meet Krys.<br><em>Make yourself at home.</em></h2>
          <p>Adams Street Espresso is under new ownership. Krys Gerdes is bringing fresh energy to the place so many of us call our second kitchen, with the same familiar faces, good food, and heartfelt hospitality.</p>
          <p>Come by for your favorite, try something new, and help us make the next chapter a good one.</p>
          <a
            class="text-link"
            href="https://www.instagram.com/adams_street_espresso/"
            target="_blank"
            rel="noreferrer"
          >Follow along on Instagram <UIcon name="i-lucide-arrow-up-right" /></a>
          <div class="handwritten-note">
            There’s always<br>room at the table <span>♡</span>
          </div>
        </div>
      </section>

      <section class="flight-section">
        <div class="flight-image">
          <img
            src="/images/monthly-feature.jpeg"
            alt="A seasonal coffeehouse feature"
            loading="lazy"
          >
          <span class="photo-index">A LITTLE SOMETHING SPECIAL</span>
        </div>
        <div class="flight-copy">
          <p class="eyebrow">
            Made for slow Saturdays
          </p>
          <h2>Saturday<br><em>exclusive.</em></h2>
          <p>Join us for our brunch flights of the month. Choose regular or boozy and settle in for a little weekend treat.</p>
          <p class="small-note">
            Available in-house only. Not available for online ordering.
          </p>
          <a
            class="button button-outline"
            href="#visit"
          >See our hours <UIcon name="i-lucide-arrow-right" /></a>
        </div>
        <div class="flight-art">
          <img
            src="/images/event-cover.png"
            alt="Adams Street Espresso event artwork"
            loading="lazy"
          >
        </div>
      </section>

      <section
        id="specials"
        class="specials-section section-wrap"
      >
        <div class="section-heading">
          <div>
            <p class="eyebrow">
              A few house favorites
            </p><h2>Good things<br><em>on the menu.</em></h2>
          </div>
          <a
            class="text-link"
            :href="squareOrder"
            target="_blank"
            rel="noreferrer"
          >Browse the full menu <UIcon name="i-lucide-arrow-up-right" /></a>
        </div>
        <div class="specials-grid">
          <article
            v-for="(special, index) in specials"
            :key="special.item"
            class="special-item"
          >
            <a
              class="special-image"
              :href="`${squareOrder}?cs=true&cst=custom&item=${special.item}`"
              target="_blank"
              rel="noreferrer"
              :aria-label="`Order ${special.name}`"
            >
              <img
                :src="special.image"
                :alt="special.name"
                loading="lazy"
              >
              <span class="item-number">0{{ index + 1 }}</span>
              <span class="image-arrow"><UIcon name="i-lucide-arrow-up-right" /></span>
            </a>
            <div class="special-meta">
              <h3>{{ special.name }}</h3><span>{{ special.price }}</span>
            </div>
            <p>{{ special.detail }}</p>
          </article>
        </div>
      </section>

      <section class="gear-section">
        <div class="gear-image">
          <img
            src="/images/shop-gear.jpg"
            alt="Adams Street Espresso merchandise and shop collection"
            loading="lazy"
          >
        </div>
        <div class="gear-copy">
          <p class="eyebrow">
            Take a little ASE with you
          </p>
          <h2>Good coffee.<br><em>Good company.</em><br>Good gear.</h2>
          <p>Show your love for your favorite little coffee shop. Our online merch store is open.</p>
          <a
            class="button button-light"
            :href="apparelStore"
            target="_blank"
            rel="noreferrer"
          >Shop ASE gear <UIcon name="i-lucide-arrow-up-right" /></a>
        </div>
      </section>

      <section class="affogato-section section-wrap">
        <div class="affogato-copy">
          <p class="eyebrow">
            A sweet little pick-me-up
          </p>
          <h2>Meet your<br><em>new afternoon</em><br>favorite.</h2>
          <p>Velvety espresso meets a scoop of something sweet. Simple, lovely, and just right after lunch.</p>
          <div class="affogato-price">
            <span>Affogato</span><strong>$5.25</strong>
          </div>
          <a
            class="button button-dark"
            :href="`${squareOrder}?cs=true&cst=custom&item=113`"
            target="_blank"
            rel="noreferrer"
          >Yes, please <UIcon name="i-lucide-arrow-up-right" /></a>
        </div>
        <div class="affogato-image">
          <img
            src="/images/affogato.jpeg"
            alt="Adams Street Espresso affogato"
            loading="lazy"
          ><span class="photo-index">A SMALL JOY, SERVED COLD</span>
        </div>
      </section>

      <section
        class="photo-story"
        aria-label="A little more of Adams Street Espresso"
      >
        <div class="photo-story-copy">
          <p class="eyebrow">
            The good stuff happens here
          </p><h2>Come as you are.<br><em>Stay for a while.</em></h2>
        </div>
        <img
          src="/images/owner-story.png"
          alt="The cozy character of Adams Street Espresso"
          loading="lazy"
        >
        <img
          src="/images/monthly-feature.jpeg"
          alt="Seasonal treats at the coffee shop"
          loading="lazy"
        >
        <img
          src="/images/event-cover.png"
          alt="A special event at Adams Street Espresso"
          loading="lazy"
        >
      </section>

      <section
        id="visit"
        class="visit-section"
      >
        <div class="visit-intro">
          <p class="eyebrow">
            Your table’s waiting
          </p><h2>Find us on<br><em>Adams Street.</em></h2><p>Right in the heart of Creston. Stop in, say hello, and stay for another cup.</p><a
            class="text-link"
            href="https://www.google.com/maps/dir/?api=1&destination=213+West+Adams+Street+Creston+IA+50801"
            target="_blank"
            rel="noreferrer"
          >Get directions <UIcon name="i-lucide-arrow-up-right" /></a>
        </div>
        <div class="visit-details">
          <div class="address-block">
            <span class="detail-label">Come find us</span><address>213 West Adams Street<br>Creston, IA 50801</address><a href="tel:+16417825353">641-782-5353</a><a href="mailto:adamsstespresso@gmail.com">adamsstespresso@gmail.com</a>
          </div><div class="hours-block">
            <span class="detail-label">Opening hours</span><dl>
              <div
                v-for="entry in hours"
                :key="entry.day"
              >
                <dt>{{ entry.day }}</dt><dd>{{ entry.time }}</dd>
              </div>
            </dl>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-main">
        <NuxtLink
          to="/"
          class="footer-brand"
        ><img
          src="/images/logo.png"
          alt=""
          width="68"
          height="68"
        ><span>Adams Street <em>Espresso</em></span></NuxtLink>
        <p>Small-town coffee.<br>Big-hearted hospitality.</p>
        <div class="footer-links">
          <a href="mailto:adamsstespresso@gmail.com">Email us</a><a
            href="https://www.facebook.com/crestoncoffeeshop"
            target="_blank"
            rel="noreferrer"
          >Facebook</a><a
            href="https://www.instagram.com/adams_street_espresso/"
            target="_blank"
            rel="noreferrer"
          >Instagram</a>
        </div>
        <a
          class="footer-order"
          :href="squareOrder"
          target="_blank"
          rel="noreferrer"
        >Order online <UIcon name="i-lucide-arrow-up-right" /></a>
      </div>
      <div class="footer-bottom">
        <span>© {{ year }} Adams Street Espresso</span><div
          class="payment-methods"
          aria-label="Accepted payment methods"
        >
          <img
            v-for="method in ['applepay', 'googlepay', 'visa', 'mastercard', 'americanexpress', 'discover', 'jcb']"
            :key="method"
            :src="`/icons/${method}.svg`"
            :alt="method"
            loading="lazy"
          >
        </div><span>Creston, Iowa</span>
      </div>
    </footer>
  </div>
</template>
