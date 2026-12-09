---
layout: default
title: "Add a story"
---

<section class="contribution-guide">
  <p class="guide-kicker">Help build Carlton Common Ground</p>
  <h1>Add a story</h1>
  <p class="guide-intro">Found something about a person, business or place in Carlton? Follow these three steps to turn it into a short entry. A few sentences and one source are a great start. The editorial collective checks every contribution before it appears on the site.</p>

  <ol class="guide-steps">
    <li class="guide-step">
      <span class="guide-number" aria-hidden="true">1</span>
      <div>
        <h2>Find a source</h2>
        <p>Start with <a href="https://trove.nla.gov.au/search/category/newspapers" target="_blank" rel="noopener">Trove’s digitised newspapers</a>. Try a person’s name, a street, or a business name with “Carlton”. Historical spelling varies, so try a few versions.</p>
        <div class="trove-generator" id="troveGenerator">
          <div class="trove-wheel-wrap" aria-hidden="true"><div class="trove-wheel" id="troveWheel"><span>C</span><span>G</span><span>C</span><span>G</span><span>C</span><span>G</span><span>C</span><span>G</span></div><span class="trove-pointer"></span></div>
          <div class="trove-prompt">
            <p class="guide-label">Try a random Trove search</p>
            <p id="troveResult" class="trove-result" aria-live="polite">Spin to pick a Carlton street and decade.</p>
            <button class="guide-button" id="troveSpin" type="button">Spin the wheel</button>
            <a class="guide-button trove-search-link" id="troveSearchLink" href="https://trove.nla.gov.au/search/category/newspapers" target="_blank" rel="noopener">Open Trove</a>
            <noscript><p class="guide-small">Enable JavaScript to spin. <a href="https://trove.nla.gov.au/search/category/newspapers?keyword=Carlton" target="_blank" rel="noopener">Search Carlton on Trove</a>.</p></noscript>
          </div>
        </div>
        <p>Keep the article’s title, date and link handy. You can also use a directory, electoral roll, photograph or family memory.</p>
      </div>
    </li>

    <li class="guide-step">
      <span class="guide-number" aria-hidden="true">2</span>
      <div>
        <h2>Find the entry</h2>
        <p>Search Carlton Common Ground for the person, business or place. If an entry already exists, open it and use the contribution form at the bottom to add what your source tells you.</p>
        <a class="guide-button" href="search">Search the site</a>
        <p class="guide-small">No matching entry? You can suggest a new one in the next step.</p>
      </div>
    </li>

    <li class="guide-step">
      <span class="guide-number" aria-hidden="true">3</span>
      <div>
        <h2>Write a short entry</h2>
        <p>Write a few sentences in your own words, add the source details and choose how you’d like to be credited. You can leave the extra fields closed. Your contribution goes to the editors for review.</p>
        <a class="guide-button" href="new">Suggest a new entry</a>
        <p class="guide-small">To add to an existing entry, go back to its page and use the form there.</p>
      </div>
    </li>
  </ol>
</section>

<script>
(() => {
  const streets = [
    'Agra Place', 'Alexander Place', 'Alfred Cottages', 'Alma Place', 'Alma Street',
    'Ballarat Lane', 'Ballarat Street', 'Banbridge Place', 'Banbridge Terrace', 'Barkly Place',
    'Barry Street', 'Berkley Place', 'Berkley Street', 'Berkley Terrace', 'Bouverie Place',
    'Bouverie Street', 'Breadalbane Terrace', 'Brompton Place', 'Brompton Row', 'Cambridge Place',
    'Carlton Place', 'Caroline Cottages', 'Chelmshoe Cottages', 'Church Street', 'Clifton Terrace',
    'Cree Terrace', 'Cumberland Place', 'Cumberland Terrace', 'Devonshire Terrace', 'Domville Terrace',
    'Durham Terrace', 'Edith Terrace', 'Eliza Terrace', 'Elizabeth Street North', 'Eton Terrace',
    'Euston Cottages', 'Euston Place', 'Everton Cottages', 'Grattan Street', 'Harp of Erin Lane',
    'Haymarket Lane', 'Haymarket Street', 'Lancaster Terrace', 'Landsdowne Place', 'Lansdown Place',
    'Lansdowne Place', 'Leicester Place', 'Leicester Street', 'Lincoln Cottages', 'Lincoln Place',
    'Lincoln Place North', 'Lincoln Place South', 'Lincoln Square', 'Lincoln Square North', 'Lincoln Square South',
    'Lincoln Terrace', 'Little Grattan Street', 'Little Pelham Street', "Lope's Buildings", 'Madeline Street',
    'Malvina Place', 'Malvina Terrace', "Pattison's Terrace", 'Pelham Street', 'Prince of Wales Place',
    'Queensberry Street', 'Queensberry Terrace', 'Radcliffe Lane', "Scott's Place", 'Somerset Cottages',
    'Spring Cottages', 'Storey Place', 'Summerhill Terrace', 'Swanston Street', 'Sydney Road',
    'Trinity Cottages', 'Vernon Place', 'Victoria Cottages', 'Victoria Street', 'Wesley Cottages',
    'Wootten Place', "Wootten's Cottages"
  ];
  const decades = ['1850s', '1860s', '1870s', '1880s', '1890s', '1900s', '1910s', '1920s', '1930s', '1940s', '1950s'];
  const button = document.getElementById('troveSpin');
  const wheel = document.getElementById('troveWheel');
  const result = document.getElementById('troveResult');
  const link = document.getElementById('troveSearchLink');
  if (!button) return;
  button.addEventListener('click', () => {
    const street = streets[Math.floor(Math.random() * streets.length)];
    const decade = decades[Math.floor(Math.random() * decades.length)];
    const decadeStart = decade.slice(0, 3);
    const keyword = `Carlton ${street}`;
    const params = new URLSearchParams({ keyword, 'l-state': 'Victoria', 'l-decade': decadeStart });
    link.href = `https://trove.nla.gov.au/search/category/newspapers?${params.toString()}`;
    link.textContent = `Search Trove for ${street}, ${decade}`;
    result.textContent = `${street} · ${decade}`;
    const turns = 4 + Math.floor(Math.random() * 4);
    wheel.style.transform = `rotate(${turns * 360 + Math.floor(Math.random() * 360)}deg)`;
    button.disabled = true;
    window.setTimeout(() => { button.disabled = false; }, 1100);
  });
})();
</script>
