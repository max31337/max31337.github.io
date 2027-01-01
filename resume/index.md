---
layout: default
title: Resume
description: Professional summary, experience, skills, and selected projects for Mark Anthony Navarro.
---
<section class="resume-page" aria-labelledby="resume-title">
  <header class="resume-heading">
    <div class="resume-heading-main">
      <p class="section-kicker">Professional profile / Resume</p>
      <h1 id="resume-title">{{ site.author.name }}</h1>
      <p class="resume-position">Software engineer specializing in backend systems, APIs, and enterprise integration.</p>
      <div class="resume-contact-links">
        <a href="https://github.com/{{ site.author.socials.github }}" target="_blank" rel="noopener noreferrer">GitHub <span>@{{ site.author.socials.github }}</span></a>
        {% if site.author.socials.linkedin %}<a href="https://www.linkedin.com/in/{{ site.author.socials.linkedin }}/" target="_blank" rel="noopener noreferrer">LinkedIn <span>/{{ site.author.socials.linkedin }}</span></a>{% endif %}
      </div>
      <p class="resume-print-contact">{{ site.author.email }} · {{ site.url }}{{ site.baseurl }}/resume/</p>
    </div>
    <div class="resume-actions">
      <a class="resume-action-primary" href="#request"><svg class="resume-button-icon" aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m4 7 8 6 8-6"/></svg>Request resume</a>
      <button type="button" onclick="window.print()"><svg class="resume-button-icon" aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M7 8V3h10v5M7 17H5a2 2 0 0 1-2-2v-4a3 3 0 0 1 3-3h12a3 3 0 0 1 3 3v4a2 2 0 0 1-2 2h-2"/><path d="M7 14h10v7H7z"/><path d="M17 11h.01"/></svg>Print / Save PDF</button>
    </div>
  </header>

  <section class="resume-section" aria-labelledby="resume-summary-title">
    <div class="resume-section-label"><span>01 / Overview</span><h2 id="resume-summary-title">Profile</h2></div>
    <div class="resume-section-content"><p class="resume-summary">I build backend services, APIs, and integrations that connect systems and support business workflows. My experience spans C#/.NET, Python/FastAPI, PHP/Laravel, and JavaScript/TypeScript, with an emphasis on clear data models, maintainable APIs, and reliable service behavior.</p></div>
  </section>

  <section class="resume-section" aria-labelledby="resume-experience-title">
    <div class="resume-section-label"><span>02 / Career</span><h2 id="resume-experience-title">Experience</h2></div>
    <div class="resume-section-content">
      <article class="resume-role">
        <div class="resume-role-heading"><div><h3>Integration Engineer</h3><p>Inchcape</p></div><span class="resume-current">Sep 2026 – Present</span></div>
        <p>Developing APIs and connecting enterprise systems across business workflows. The role brings together integration design, platform configuration, security, and the ongoing care needed to keep services communicating reliably.</p>
        <ul class="resume-focus-list"><li>API development and lifecycle management</li><li>Google Cloud and Apigee</li><li>Enterprise integration and workflow orchestration</li><li>API security and platform configuration</li></ul>
      </article>
      <article class="resume-role resume-role-previous">
        <div class="resume-role-heading"><div><h3>Software Engineer Intern</h3><p>Quezon City Government · Quezon City Public Library</p></div><span>Sep 2025 – Mar 2026</span></div>
        <p>Developed AIMS, a multi-branch asset and inventory management system for tracking library assets and supplies across branches.</p>
        <p>Built request, approval, fulfillment, and transfer workflows with role-based access and audit history.</p>
        <ul class="resume-focus-list"><li>Laravel / PHP</li><li>Livewire</li><li>Alpine.js</li><li>Tailwind CSS</li><li>MySQL</li></ul>
      </article>
    </div>
  </section>

  <section class="resume-section" aria-labelledby="resume-projects-title">
    <div class="resume-section-label"><span>03 / Selected work</span><h2 id="resume-projects-title">Projects</h2></div>
    <div class="resume-section-content resume-project-list">
      <article class="resume-project">
        <div class="resume-project-heading"><h3><a href="{{ '/projects/cameco-hris/' | relative_url }}">CAMECO HRIS</a></h3><span>Capstone · Lead Programmer</span></div>
        <p>Designed an HRIS around an append-only timekeeping ledger, queued RFID event processing, and deterministic payroll computation.</p>
        <p class="resume-project-links"><a href="{{ '/projects/cameco-hris/' | relative_url }}">Project overview</a><a href="{{ '/projects/cameco-hris/docs/architecture-overview/' | relative_url }}">Architecture</a><a href="{{ '/projects/cameco-hris/docs/' | relative_url }}">Engineering pages</a></p>
      </article>
      <article class="resume-project">
        <div class="resume-project-heading"><h3><a href="{{ '/projects/geoscope/' | relative_url }}">GeoScope</a></h3><span>API · Data · Web</span></div>
        <p>IP intelligence dashboard for lookups, map visualization, and searchable history, using Next.js, Express, Redis, and cookie authentication.</p>
      </article>
      <article class="resume-project">
        <div class="resume-project-heading"><h3><a href="{{ '/projects/clinkkit/' | relative_url }}">ClinkKit</a></h3><span>Open source · Developer tools</span></div>
        <p>Modular Lua toolkit for Clink that extends Windows Command Prompt, including configurable protection for command history.</p>
      </article>
      <article class="resume-project">
        <div class="resume-project-heading"><h3><a href="{{ '/projects/patientmanagementsystem/' | relative_url }}">Patient Management System</a></h3><span>Backend · API</span></div>
        <p>ASP.NET Core MVC application with a relational data model, authentication, and REST endpoints for system integrations.</p>
      </article>
      <article class="resume-project">
        <div class="resume-project-heading"><h3><a href="{{ '/projects/queuing/' | relative_url }}">Bank Queueing System</a></h3><span>Backend · Hardware integration</span></div>
        <p>FastAPI queue management system with operator dashboards, hardware button input, printed receipts, and real-time queue updates.</p>
      </article>
    </div>
  </section>

  <section class="resume-section" aria-labelledby="resume-skills-title">
    <div class="resume-section-label"><span>04 / Toolkit</span><h2 id="resume-skills-title">Technical skills</h2></div>
    <div class="resume-section-content">
      <ul class="resume-skills">
        <li><strong>Backend</strong><span>C#, .NET, ASP.NET Core, Python, FastAPI, PHP, Laravel, JavaScript, TypeScript, Express</span></li>
        <li><strong>Integration</strong><span>REST APIs, Apigee, Google Cloud, Application Integration, Cloud Run, API security</span></li>
        <li><strong>Data</strong><span>PostgreSQL, SQL Server, MySQL, Redis</span></li>
        <li><strong>Delivery</strong><span>Docker, GitHub Actions, GitHub Pages, Jekyll</span></li>
      </ul>
    </div>
  </section>

  <section class="resume-section" aria-labelledby="resume-credentials-title">
    <div class="resume-section-label"><span>05 / Credentials</span><h2 id="resume-credentials-title">Certificates &amp; credentials</h2></div>
    <div class="resume-section-content resume-credentials">
      <article class="resume-credential"><a href="https://www.credly.com/badges/9693017c-ead5-449a-9fe9-595ee12c786a/linked_in_profile" target="_blank" rel="noopener noreferrer">Develop and Secure APIs with Apigee X</a><p>Google · Apigee X Skill Badge · Sep 2026</p></article>
      <article class="resume-credential"><a href="https://www.credly.com/badges/e3799278-e667-4ca8-a51d-5a046c9c85d3/linked_in_profile" target="_blank" rel="noopener noreferrer">Deploy and Manage Apigee X</a><p>Google · Apigee X Skill Badge · Oct 2026</p></article>
      <article class="resume-credential"><a href="https://www.credly.com/badges/658372ee-9f50-4f84-aa24-5d74b9ad63a3/linked_in_profile" target="_blank" rel="noopener noreferrer">Introduction to Cybersecurity</a><p>Cisco · Jan 2026</p></article>
      <article class="resume-credential"><a href="https://www.credly.com/badges/65561812-ad85-49b3-a6d8-4ce9a9b7f4bf/linked_in_profile" target="_blank" rel="noopener noreferrer">Network Defense</a><p>Cisco · Apr 2026</p></article>
    </div>
  </section>

  <section class="resume-section" aria-labelledby="resume-contact-title">
    <div class="resume-section-label"><span>06 / Contact</span><h2 id="resume-contact-title">Get in touch</h2></div>
    <div class="resume-section-content resume-contact-card"><p>For engineering conversations, collaboration, and professional opportunities.</p><a class="resume-email" href="mailto:{{ site.author.email }}"><svg class="resume-button-icon" aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m4 7 8 6 8-6"/></svg>{{ site.author.email }}</a></div>
  </section>

  <section id="request" class="resume-request" aria-labelledby="resume-request-title">
    <div><p class="section-kicker">07 / Request</p><h2 id="resume-request-title">Need my full resume?</h2><p>Choose an email option and add a little context about the role or company.</p></div>
    {% capture subject %}Resume request — {{ site.title }}{% endcapture %}
    {% capture body %}Hi {{ site.author.name }},%0D%0A%0D%0AI'd like to request your latest resume.%0D%0A%0D%0AName:%0D%0ACompany:%0D%0ARole/Position:%0D%0AHow did you find my portfolio?:%0D%0A%0D%0AThanks!{% endcapture %}
    <div class="resume-request-actions">
      <a href="https://mail.google.com/mail/?view=cm&fs=1&to={{ site.author.email | uri_escape }}&su={{ subject | uri_escape }}&body={{ body }}" target="_blank" rel="noopener noreferrer"><svg class="resume-button-icon resume-gmail-icon" aria-hidden="true" viewBox="0 0 24 24"><path fill="#4285F4" d="M3 6.3 5.2 8v10H3z"/><path fill="#34A853" d="M18.8 8 21 6.3V18h-2.2z"/><path fill="#FBBC04" d="M3 6.3c0-.7.8-1.1 1.4-.7L12 11.4l-1.4 2.1L3 8z"/><path fill="#EA4335" d="M21 6.3c0-.7-.8-1.1-1.4-.7L12 11.4l1.4 2.1L21 8z"/></svg>Request via Gmail</a>
      <a href="mailto:{{ site.author.email | uri_escape }}?subject={{ subject | uri_escape }}&body={{ body }}"><svg class="resume-button-icon" aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m4 7 8 6 8-6"/></svg>Request via Email</a>
    </div>
  </section>
</section>
