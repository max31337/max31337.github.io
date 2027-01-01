---
layout: default
title: RSS
description: Subscribe to the engineering journal with your favorite feed reader.
permalink: /rss/
---
<section class="rss-page" aria-labelledby="rss-title">
  <header class="rss-heading">
    <p class="section-kicker">Journal tools / RSS</p>
    <h1 id="rss-title">Engineering notes, <span>delivered.</span></h1>
    <p>Follow new posts in a feed reader you already use. It only takes a moment to set up.</p>
  </header>

  <section class="rss-section rss-feed-panel" aria-labelledby="rss-feed-title">
    <div class="rss-section-heading"><span>01</span><div><p class="section-kicker">Feed address</p><h2 id="rss-feed-title">Your subscription link</h2></div></div>
    <div class="rss-feed-content">
      <p>Copy this URL into your reader, or open the feed directly.</p>
      <div class="rss-address"><code>{{ '/feed.xml' | absolute_url }}</code><a class="rss-open-feed" href="{{ '/feed.xml' | relative_url }}" aria-label="Open the RSS feed"><svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M5 19a2 2 0 1 0 0-4 2 2 0 0 0 0 4Z"/><path d="M4 10a10 10 0 0 1 10 10M4 4a16 16 0 0 1 16 16"/></svg></a></div>
    </div>
  </section>

  <section class="rss-section rss-steps" aria-labelledby="rss-steps-title">
    <div class="rss-section-heading"><span>02</span><div><p class="section-kicker">Setup</p><h2 id="rss-steps-title">Add it to your reader</h2></div></div>
    <ol>
      <li><span>01</span><p>Open your RSS reader.</p></li>
      <li><span>02</span><p>Choose its option to add or follow a feed.</p></li>
      <li><span>03</span><p>Paste the feed address above and save.</p></li>
    </ol>
  </section>

  <section class="rss-section rss-reader-note" aria-labelledby="rss-reader-note-title">
    <div class="rss-section-heading"><span>03</span><div><p class="section-kicker">A quick note</p><h2 id="rss-reader-note-title">What you’ll see</h2></div></div>
    <p>Opening the feed in a browser displays XML. That is the feed format; your reader turns it into a clean list of posts and updates it when new notes are published.</p>
  </section>
</section>
