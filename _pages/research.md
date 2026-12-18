---
layout: archive
title: "Research"
permalink: /research/
author_profile: false
---

{% include base_path %}

<style>
  /* Styles are confined to the research page; the rest of the site keeps its theme. */
  #main > .archive {
    float: none;
    width: 100%;
    max-width: 940px;
    margin: 0 auto;
    padding-right: 0;
  }
  #main > .archive > .page__title {
    margin: 0 0 1.5rem;
    color: #233943;
    font-family: Georgia, 'Times New Roman', serif;
    font-size: clamp(2.1rem, 4vw, 2.8rem);
    font-weight: 600;
    letter-spacing: -0.04em;
    line-height: 1.15;
  }
  .research-index {
    --research-ink: #233943;
    --research-accent: #246678;
    --research-muted: #56656c;
    --research-border: #dbe4e7;
    color: var(--research-ink);
    padding-bottom: 1.5rem;
  }
  .research-index .research-section + .research-section { margin-top: 2.1rem; }
  .research-index .research-section-title {
    margin: 0 0 0.9rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--research-border);
    color: var(--research-ink);
    font-size: 1.25rem;
    line-height: 1.35;
    font-weight: 700;
  }
  .research-index .paper-card {
    margin: 0 0 0.7rem;
    padding: 1.05rem 1.15rem 0.95rem;
    border: 1px solid var(--research-border);
    border-radius: 9px;
    background: #fff;
  }
  .research-index .paper-card.featured-paper {
    border-left: 4px solid var(--research-accent);
    background: #f6fafb;
  }
  .research-index .paper-kicker {
    margin: 0 0 0.35rem;
    color: var(--research-accent);
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.07em;
    text-transform: uppercase;
    line-height: 1.45;
  }
  .research-index .paper-heading {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 0.85rem;
  }
  .research-index .paper-title {
    margin: 0;
    color: var(--research-ink);
    font-size: 1.08rem;
    font-weight: 700;
    line-height: 1.38;
    overflow-wrap: break-word;
  }
  .research-index .paper-meta {
    margin: 0.35rem 0 0;
    color: var(--research-muted);
    font-size: 0.87rem;
    line-height: 1.5;
  }
  .research-index .paper-meta a {
    color: var(--research-accent);
    text-decoration: none;
    text-underline-offset: 0.13em;
  }
  .research-index .paper-meta a:hover { text-decoration: underline; }
  .research-index .paper-pdf {
    flex-shrink: 0;
    display: inline-block;
    padding: 0.3rem 0.65rem;
    border: 1px solid #9bb7bf;
    border-radius: 5px;
    color: var(--research-accent);
    background: #fff;
    font-size: 0.79rem;
    font-weight: 650;
    line-height: 1.45;
    text-decoration: none;
    white-space: nowrap;
  }
  .research-index .paper-pdf:hover { background: #eaf2f4; border-color: var(--research-accent); }
  .research-index .paper-abstract { margin: 0.65rem 0 0; }
  .research-index .paper-abstract summary {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    min-height: 30px;
    padding: 0.15rem 0.4rem 0.15rem 0;
    color: var(--research-accent);
    font-size: 0.86rem;
    font-weight: 650;
    line-height: 1.4;
    cursor: pointer;
    list-style: none;
  }
  .research-index .paper-abstract summary::-webkit-details-marker { display: none; }
  .research-index .paper-abstract summary::before {
    content: '+';
    display: inline-grid;
    place-items: center;
    width: 1.13rem;
    height: 1.13rem;
    border: 1px solid #adc6cd;
    border-radius: 50%;
    font-size: 1rem;
    font-weight: 500;
    line-height: 1;
  }
  .research-index .paper-abstract[open] summary::before { content: '−'; }
  .research-index .paper-abstract summary:hover { text-decoration: underline; text-underline-offset: 0.16em; }
  .research-index .paper-abstract summary:focus-visible,
  .research-index a:focus-visible { outline: 2px solid var(--research-accent); outline-offset: 3px; }
  .research-index .abstract-copy {
    margin: 0.55rem 0 0;
    padding: 0.85rem 1rem;
    border-left: 3px solid #7ca6b0;
    border-radius: 0 5px 5px 0;
    background: #f1f6f7;
    color: #37464d;
    font-size: 0.9rem;
    line-height: 1.7;
  }
  .research-index .paper-card.compact { padding-top: 0.9rem; padding-bottom: 0.9rem; }
  @media (max-width: 540px) {
    #main > .archive { max-width: 100%; }
    .research-index .paper-card { padding: 0.9rem; }
    .research-index .paper-heading { flex-wrap: wrap; gap: 0.55rem; }
    .research-index .paper-title { flex-basis: 100%; }
    .research-index .abstract-copy { padding: 0.7rem 0.75rem; }
  }
  @media print {
    .research-index .paper-card { break-inside: avoid; border: 0; }
    .research-index .paper-abstract summary, .research-index .paper-pdf { color: #000; }
  }
</style>

<div class="research-index">
  <section class="research-section" aria-labelledby="working-papers">
    <h2 class="research-section-title" id="working-papers">Working Papers</h2>
    <article class="paper-card featured-paper" id="air-pollution-and-economic-activity">
      <p class="paper-kicker">Job Market Paper</p>
      <div class="paper-heading">
        <h3 class="paper-title">Air Pollution and Economic Activity: Evidence from Foot Traffic Patterns</h3>
        <a class="paper-pdf" href="{% link /files/JMP_Pollution_Activity.pdf %}" aria-label="Read Air Pollution and Economic Activity (PDF)">Paper (PDF)</a>
      </div>
      <details class="paper-abstract">
        <summary>Abstract</summary>
        <p class="abstract-copy">I investigate how air pollution affects economic activity. Using over 36 billion phone-location-based foot traffic data points from SafeGraph, I examine its causal effect on daily activities across the US. Exploiting changes in local wind direction as an instrument, I find that a 1 µg/m³ increase in PM₂.₅ reduces same-day visits by 0.19%. These reductions are not substantially offset by increases in visits on subsequent days or by shifts to nearby locations. Reductions are widespread across sectors, with recreational activities experiencing the largest declines. The effects are more pronounced in higher-income counties, suggesting differences in capacity to avoid pollution exposure.</p>
      </details>
    </article>
    <article class="paper-card" id="go-with-the-wind">
      <div class="paper-heading">
        <h3 class="paper-title">Go with the Wind: Polluters’ Strategic Response to Wind Directions</h3>
        <a class="paper-pdf" href="{% link /files/Disguised_Pollution.pdf %}" aria-label="Read Go with the Wind (PDF)">Paper (PDF)</a>
      </div>
      <details class="paper-abstract">
        <summary>Abstract</summary>
        <p class="abstract-copy">I investigate the strategic behavior of polluters in the U.S. Under the Clean Air Act, air quality monitor data determine whether an area meets environmental standards. Because wind carries pollution, monitors detect more pollution from upwind sources and less from downwind sources. This disparity incentivizes polluters to emit less when they are upwind of a monitor and more when they are downwind. I identify such strategic behavior among U.S. coal-fired power plants, finding that a one-standard-deviation increase in favorable wind direction—when wind blows pollutants away from monitors—leads to a 0.8% (172 lbs) increase in sulfur dioxide (SO2) emissions and a 0.4% (54 lbs) increase in nitrogen oxides (NOx) emissions. At the same time, fuel input remains constant while emission rates rise, suggesting that power plants temporarily turn off pollution-control equipment. The increase is more pronounced when power plants are in a nonattainment county, located in the same state as the monitor, or surrounded by fewer nearby polluters. These findings suggest that polluters facing stricter regulatory pressure are more likely to respond strategically when conditions are favorable.</p>
      </details>
    </article>
  </section>
  <section class="research-section" aria-labelledby="works-in-progress">
    <h2 class="research-section-title" id="works-in-progress">Works in Progress</h2>
    <article class="paper-card" id="green-industrial-policy">
      <h3 class="paper-title">Quantifying the Spatial Impacts of a Green Industrial Policy: Evidence from China's Waste Import Ban</h3>
      <p class="paper-meta">with <a href="https://www.pthakur.com/home">Prakrati Thakur</a> and <a href="https://cihangwang2.github.io/">Cihang Wang</a></p>
      <p class="paper-meta">Preliminary draft available upon request.</p>
      <details class="paper-abstract">
        <summary>Abstract</summary>
        <p class="abstract-copy">How do green industrial policies reshape the balance between environmental protection and industrial competitiveness in developing economies? We study the spatial effects of a green industrial policy in a major developing economy—China—by examining China's national ban on waste imports implemented in 2013 ("Operation Green Fence") and expanded in 2017 ("National Sword"). Leveraging granular data from Chinese customs, firm-level and satellite sources, we estimate a Difference-in-Difference design that exploits the 2013 "green fence" waste trade ban and variations in prefecture-level exposure to waste trade. Firms more exposed to waste inputs experienced a 5–10 percent decline in total factor productivity and higher input costs immediately after the policy, consistent with short-run supply-chain disruptions. At the same time, these firms tripled their applications for waste-management patents and reduced pollution emissions by about 20–25 percent, indicating induced innovation and environmental benefits. Aggregating to the province level, we find that regions with greater initial exposure to waste imports experienced measurable short-run GDP declines. Motivated by the complete regime change in 2017 and to assess long-run consequences, we build a quantitative spatial general-equilibrium model with input–output linkages and pollution-productivity feedback. The model implies that the ban caused a modest welfare loss of 0.03 percent through input reallocation alone but a welfare gain of 2.37 percent once cleaner production and productivity improvements are incorporated. The findings highlight how green industrial policy can disrupt production networks in the short run yet yield long-run welfare gains through environmental quality and productivity channels.</p>
      </details>
    </article>
    <article class="paper-card" id="mississippi-flood">
      <h3 class="paper-title">Natural Disasters and Occupational Mobility: Evidence from the 1927 Mississippi Flood</h3>
      <p class="paper-meta">with <a href="https://xiaohanwang1997.github.io/">Xiaohan Wang</a></p>
      <details class="paper-abstract">
        <summary>Abstract</summary>
        <p class="abstract-copy">We investigate how a major natural disaster affect intergenerational occupational mobility in the agricultural sector. Linking individuals across the 1920, 1930, and 1940 Censuses, we show that children residing in counties affected by the 1927 Mississippi Flood were significantly less likely to become farmers as adults. This effect is mainly driven by children from non-farming families, who were 9% less likely to work in agriculture and 10% more likely to transition into the service sector. In the longer run, these individuals achieved socioeconomic status scores about 3% higher than comparable children in non-flooded counties. Our findings suggest that natural disasters can accelerate structural change by shifting new labor market entrants out of agriculture and into higher-status occupations.</p>
      </details>
    </article>
    <article class="paper-card compact" id="agricultural-adaptation-peru">
      <h3 class="paper-title">Climate Change and Agricultural Adaptation in Peru</h3>
      <p class="paper-meta">with <a href="https://deryugina.com/">Tatyana Deryugina</a></p>
    </article>
    <article class="paper-card compact" id="wildfire-smoke">
      <h3 class="paper-title">Social Networks and Household Protective Investments: Evidence from Wildfire Smoke</h3>
      <p class="paper-meta">with Sanjukta Mitra</p>
    </article>
    <article class="paper-card compact" id="indonesian-rainforest">
      <h3 class="paper-title">Deforestation and Air Pollution in the Indonesian Rainforest</h3>
      <p class="paper-meta">with <a href="https://sites.google.com/illinois.edu/francesco-cenerini/home">Francesco Cenerini</a></p>
    </article>
  </section>
</div>
