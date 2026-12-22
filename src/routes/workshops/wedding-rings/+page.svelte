<script lang="ts">
  import "#lib/styles/marketing.css";
  import EnquiryForm from "#lib/components/EnquiryForm/EnquiryForm.svelte";
  import { GIFT_VOUCHER_URL, WORKSHOP_EMAIL } from "#lib/constants.js";
  import { isAvifSupported } from "#lib/stores/isAvifSupported.js";
  import weddingBandsThreeJpg from "#lib/assets/wedding_bands_3.jpg";
  import weddingBandsNineJpg from "#lib/assets/wedding_bands_9.jpg";
  import weddingBandsElevenJpg from "#lib/assets/wedding_bands_11.jpg";
  import weddingBandsThirteenJpg from "#lib/assets/wedding_bands_13.jpg";
  import weddingBandsFifteenJpg from "#lib/assets/wedding_bands_15.jpg";
  import weddingBandsThreeAvif from "#lib/assets/wedding_bands_3.avif";
  import weddingBandsNineAvif from "#lib/assets/wedding_bands_9.avif";
  import weddingBandsElevenAvif from "#lib/assets/wedding_bands_11.avif";
  import weddingBandsThirteenAvif from "#lib/assets/wedding_bands_13.avif";
  import weddingBandsFifteenAvif from "#lib/assets/wedding_bands_15.avif";
  import { faqJsonLd, jsonLdScript } from "#lib/utils/structuredData.js";

  // FAQ content surfaced to AI answer engines (Google AI Overviews, Perplexity,
  // ChatGPT). These Q&As are the definitive answers about the service and
  // should be kept current.

  const facts = [
    { label: "Price", value: "from £450 per couple (not including materials)" },
    { label: "How long", value: "3.5 hours" },
    { label: "Metals", value: "Gold, silver, platinum and palladium" },
    { label: "Book ahead", value: "minimum 1 month before the wedding" },
  ];

  const steps = [
    {
      title: "Practise in silver",
      text: "Start with a silver practice ring, which you take home after the class.",
    },
    {
      title: "Make the real thing",
      text: "Make each other's rings in gold or the metal of your choice, with cake from Early Bird Bakery next door.",
    },
    {
      title: "Hallmarking",
      text: "We send your rings away to be officially hallmarked. This takes about 2 weeks.",
    },
    {
      title: "Ready for the big day",
      text: "Your rings come back to you in plenty of time for your wedding.",
    },
  ];

  const faqGroups = [
    {
      title: "The class",
      faqs: [
        {
          q: "Do we need any jewellery-making experience?",
          a: "No experience needed. You'll each make a practice ring in silver first to get comfortable with the tools, then make your real ring in your chosen metal.",
        },
        {
          q: "Is it a private class?",
          a: "Yes. It's just the two of you and one of our jewellers, in our workshop above Enki on Kings Heath High Street, Birmingham.",
        },
        {
          q: "Can we make each other's rings?",
          a: "Yes. Lots of couples make each other's and some make their own, whatever feels right for you.",
        },
        {
          q: "Can just one of us come?",
          a: "Yes. You can come on your own to make your partner's ring or your own; get in touch and we'll talk it through.",
        },
        {
          q: "Can I give the class as a gift?",
          a: "Yes, it makes a lovely wedding present. You can buy a gift voucher, or get in touch and we'll sort out the details with you.",
        },
        {
          q: "We're not local. Can you help?",
          a: "We can give you lots of tips on where to stay and what to do in the area if you'd like to make a mini-break of it.",
        },
      ],
    },
    {
      title: "Timings",
      faqs: [
        {
          q: "How long does the class take?",
          a: "Normally 3½ hours. If your class runs over, extra time is £50 an hour, and we'll always tell you first.",
        },
        {
          q: "When can we come?",
          a: "We can arrange classes most days, daytime or evening. Tell us what suits you and we'll find a date.",
        },
        {
          q: "How far ahead of our wedding should we book?",
          a: "Have your class at least 6 weeks before the wedding, or 8 weeks for platinum, engraving or stones, so there's time to hallmark and polish your rings. Please confirm your design at least 4 weeks before the class so we can order the right metal.",
        },
        {
          q: "Our wedding is sooner than that. Can we still do it?",
          a: "Often, yes, so do ask. You can take your rings home on the day and bring them back to be hallmarked after the wedding. If we have to make special trips to make sure your rings are finished in time, there may be an extra £50 charge.",
        },
      ],
    },
    {
      title: "Metals and design",
      faqs: [
        {
          q: "Which metals can we choose?",
          a: "Sterling silver; 9ct, 14ct or 18ct gold in yellow, white or rose; platinum; or palladium. You can each choose a different metal.",
        },
        {
          q: "How does platinum work?",
          a: "Platinum is very hard to work by hand, so you'll make two rings in silver and choose your favourite. We make a mould of it and have it cast in platinum.",
        },
        {
          q: "Which shapes and finishes can we choose?",
          a: "Different widths and shapes, such as D-shape, court and flat court, and finishes such as polished, hammered, brushed and frosted. Some textures, like tree bark, are added before the class, so come in and see our samples.",
        },
        {
          q: "Can my wedding ring fit around my engagement ring?",
          a: "Yes. We shape the wire for a curved or wishbone ring before the class, which costs an extra £60. Please bring your engagement ring into the shop about a week before your class.",
        },
        {
          q: "Can we use our own gold?",
          a: "Often, yes. We can work old or family gold into your rings in different ways depending on the metal and design, so bring it in and we'll look at the options together.",
        },
        {
          q: "How do you get the size right?",
          a: "We measure your fingers in the shop using our ring sizers. If you can't get to us, any local jeweller can measure you and you can send us your sizes.",
        },
      ],
    },
    {
      title: "Costs",
      faqs: [
        {
          q: "How much does it cost?",
          a: "The class is £450 per couple, plus the metal for your rings. Silver is £50 per ring; gold and platinum depend on your ring sizes, the width and shape, and that day's metal price, so we give you a personal estimate.",
        },
        {
          q: "Roughly what will we pay in total?",
          a: "This year, couples paid about £600–£700 for a pair in silver, £1,100–£1,550 in 9ct gold, £1,500–£2,300 in 18ct gold and £1,600–£2,300 in platinum, class included. For gold and platinum, that's usually much the same as buying plain bands on the high street, except you've made them yourselves.",
        },
        {
          q: "Are there any extra costs?",
          a: "Hallmarking is £48 per ring, plus £40 if your two rings are different metals or carats. Platinum casting has a small charge for the mould and finishing, which is included in your estimate. Engraving, stones and postage are extra if you'd like them.",
        },
        {
          q: "Why can't you give an exact price straight away?",
          a: "Gold and platinum prices change every day, and the amount of metal depends on your finger size and the ring you choose. Once we've measured you we'll send a personal estimate, and if metal prices move by more than 10% before we buy your metal, we'll call you first.",
        },
      ],
    },
    {
      title: "Booking and payment",
      faqs: [
        {
          q: "How do we book?",
          a: "Come into the shop to be measured, and we'll send your estimate. When you're happy, we agree a date and you pay the £450 class fee, which secures your date.",
        },
        {
          q: "When do we pay the rest?",
          a: "Half the materials cost is due 4 weeks before your class, and the rest when you collect your rings.",
        },
        {
          q: "What if we need to change the date or cancel?",
          a: "You can move your class once, free of charge, with at least 4 weeks' notice; with less notice we'll try to help, but we may not be able to if staff cover is already arranged. If you cancel, the £450 class fee isn't refundable, and anything you've paid towards materials is refunded minus costs we can't recover, as cut metal can only be sold back as scrap. If we have to cancel, you can choose another date or a full refund. Full details are in our terms and conditions.",
        },
      ],
    },
    {
      title: "On the day",
      faqs: [
        {
          q: "What happens during the class?",
          a: "You'll each make a practice ring in silver first, to get a feel for the tools, then make your real ring. Your jeweller guides you through sawing, soldering, shaping and finishing. Your rings will look professional, but may show small signs of being handmade.",
        },
        {
          q: "Is the workshop accessible?",
          a: "Our workshop is up two flights of stairs. If stairs are difficult for either of you, we can set the whole class up downstairs in the shop, outside opening hours. Just let us know when you book, and tell us about anything else that would make the day easier.",
        },
        {
          q: "What should we wear or bring?",
          a: "Just yourselves! Wear comfy clothes, tie long hair back and avoid loose sleeves.",
        },
        {
          q: "Will there be refreshments?",
          a: "Yes: tea, coffee and cake from the Early Bird Bakery next door. Tell us about any dietary needs a week before.",
        },
        {
          q: "Will there be photos?",
          a: "We take photos while you work and send them to you afterwards.",
        },
      ],
    },
    {
      title: "After the class",
      faqs: [
        {
          q: "What is hallmarking?",
          a: "A hallmark is the official stamp that proves what your ring is made of. Your rings go to the Birmingham Assay Office to be tested and stamped, then come back to us for a final polish. UK law requires gold and platinum rings to be hallmarked, and we hallmark every ring we make.",
        },
        { q: "How long does hallmarking take?", a: "Usually around 3 weeks." },
        {
          q: "When can we collect our rings?",
          a: "We'll email you when they're back from hallmarking and polished. You can collect them from the shop any day, 10am–5pm, once the rest of the materials cost is paid. We can also post them by insured Royal Mail Special Delivery, at cost.",
        },
        {
          q: "What if a ring doesn't fit later?",
          a: "Every ring made in our workshop gets one free resize within 6 months of your class.",
        },
        {
          q: "What if something goes wrong with a ring?",
          a: "If a ring breaks within a year of your class, we'll repair it free of charge, as long as it isn't from accidental damage or normal wear and tear. Please mention any concerns before you leave the workshop on the day.",
        },
      ],
    },
  ];

  const weddingFaqs = faqGroups
    .flatMap((group) => group.faqs)
    .map(({ q, a }) => ({ question: q, answer: a }));

  const gallery = $derived([
    {
      src: $isAvifSupported ? weddingBandsElevenAvif : weddingBandsElevenJpg,
      alt: "a couple's hands showing their gothic wedding rings",
    },
    {
      src: $isAvifSupported
        ? weddingBandsThirteenAvif
        : weddingBandsThirteenJpg,
      alt: "a couple midway through creating their wedding bands",
    },
    {
      src: $isAvifSupported ? weddingBandsThreeAvif : weddingBandsThreeJpg,
      alt: "finished wedding rings in Enki ring boxes",
    },
    {
      src: $isAvifSupported ? weddingBandsFifteenAvif : weddingBandsFifteenJpg,
      alt: "a lady with a blow torch, heating her ring while her partner watches",
    },
  ]);
</script>

<svelte:head>
  <title>Make Your Own Wedding Rings, Birmingham | Enki</title>
  <meta
    name="description"
    content="Make each other's wedding rings in a private class with our jewellers in Kings Heath, Birmingham. Silver, gold or platinum, hallmarked before the big day."
  />
  <meta
    property="og:title"
    content="Make Your Own Wedding Rings, Birmingham | Enki"
  />
  <meta
    property="og:description"
    content="Make each other's wedding rings in a private class with our jewellers in Kings Heath, Birmingham. Silver, gold or platinum, hallmarked before the big day."
  />
  <!-- eslint-disable-next-line svelte/no-at-html-tags -->
  {@html jsonLdScript(faqJsonLd(weddingFaqs))}
</svelte:head>

<main class="enki-page">
  <nav class="breadcrumb" aria-label="Breadcrumb">
    <ol>
      <li><a href="/workshops">Workshops</a></li>
      <li aria-current="page">Wedding ring workshops</li>
    </ol>
  </nav>

  <section class="split hero">
    <img
      class="photo hero-photo"
      src={$isAvifSupported ? weddingBandsNineAvif : weddingBandsNineJpg}
      alt="a couple enjoying their finished rings at the workbench"
    />
    <div>
      <h1>Make each other's wedding rings</h1>
      <p>
        A private class for you and your partner, guided by one of our resident
        jewellers, in our Kings Heath workshop.
      </p>
      <dl class="facts facts-2">
        {#each facts as fact (fact.label)}
          <div class="fact">
            <dt>{fact.label}</dt>
            <dd>{fact.value}</dd>
          </div>
        {/each}
      </dl>
      <div class="btn-row">
        <a class="btn" href="#enquire">Enquire about dates</a>
        <a
          class="btn btn-outline"
          href={GIFT_VOUCHER_URL}
          target="_blank"
          rel="noreferrer"
        >
          Give it as a voucher
        </a>
      </div>
    </div>
  </section>

  <section class="section" aria-labelledby="how-title">
    <h2 class="section-title" id="how-title">How the day works</h2>
    <ol class="steps grid grid-4">
      {#each steps as step, i (step.title)}
        <li class="framed step">
          <div class="framed-inner">
            <span class="step-number" aria-hidden="true">{i + 1}</span>
            <h3>{step.title}</h3>
            <p>{step.text}</p>
          </div>
        </li>
      {/each}
    </ol>
  </section>

  <section class="section photo-row" aria-label="Photos from our classes">
    {#each gallery as image (image.alt)}
      <img class="photo" src={image.src} alt={image.alt} loading="lazy" />
    {/each}
  </section>

  <section class="section" aria-labelledby="faq-title">
    <h2 class="section-title" id="faq-title">Questions</h2>
    <div class="faq">
      {#each faqGroups as group (group.title)}
        <details class="faq-group">
          <summary>{group.title}</summary>
          <div class="faq-group-inner">
            {#each group.faqs as faq (faq.q)}
              <details>
                <summary>{faq.q}</summary>
                <p>{faq.a}</p>
              </details>
            {/each}
          </div>
        </details>
      {/each}
    </div>
  </section>

  <section class="section panel" id="enquire" aria-labelledby="enquire-title">
    <h2 id="enquire-title">Enquire about dates</h2>
    <p>Tell us a little about you and we'll get back to you within 3 days.</p>
    <EnquiryForm to={WORKSHOP_EMAIL} subject="Wedding ring workshop enquiry">
      <div class="field">
        <label for="wr-names">Your names</label>
        <input id="wr-names" name="names" autocomplete="name" required />
      </div>
      <div class="field">
        <label for="wr-email">Email</label>
        <input
          id="wr-email"
          name="email"
          type="email"
          autocomplete="email"
          required
        />
      </div>
      <div class="field">
        <label for="wr-date">Wedding date</label>
        <input id="wr-date" name="wedding-date" type="date" />
      </div>
      <div class="field">
        <label for="wr-metal">Metal you're thinking of</label>
        <select id="wr-metal" name="metal">
          <option>Not sure yet</option>
          <option>Silver</option>
          <option>Gold</option>
          <option>Platinum</option>
        </select>
      </div>
      <div class="field field-full">
        <label for="wr-notes">
          Anything else? Dates that suit you, ring ideas, questions
        </label>
        <textarea id="wr-notes" name="notes"></textarea>
      </div>
      <div class="field field-full">
        <label for="wr-photos">Inspiration photos (optional)</label>
        <input
          id="wr-photos"
          name="photos"
          type="file"
          multiple
          accept="image/*"
        />
      </div>
    </EnquiryForm>
  </section>
</main>

<style>
  .hero {
    align-items: start;
  }

  .hero-photo {
    aspect-ratio: 5 / 4;
  }

  .faq-group > summary {
    font-size: 1.35rem;
    font-weight: 700;
    padding: 0.9rem 0;
  }

  .faq-group-inner {
    padding-left: 1.25rem;
    margin-bottom: 1rem;
  }

  .faq-group-inner summary {
    font-size: 1rem;
    font-weight: 400;
  }

  @media (min-width: 600px) {
    .facts-2 {
      grid-template-columns: repeat(2, 1fr);
    }
  }
</style>
