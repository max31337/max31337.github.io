---
layout: default
title: Mark Anthony Navarro
description: Mark Anthony Navarro is a software engineer focused on backend systems, APIs, and enterprise integration engineering.
---

<section class="home-page">
  <section class="hero" aria-labelledby="hero-title">
    <div class="hero-copy">
      <p class="eyebrow"><span class="eyebrow-mark" aria-hidden="true"></span> Software engineer · Backend &amp; integration systems</p>
      <h1 id="hero-title">Engineering the systems behind <em>connected experiences.</em></h1>
      <p class="hero-summary">I build backend services, APIs, and integrations that connect systems, move data reliably, and support real-world business operations.</p>
      <div class="hero-actions">
        <a class="button button-primary" href="#projects">View projects <span aria-hidden="true">↗</span></a>
        <a class="button button-quiet" href="#contact">Get in touch <span aria-hidden="true">↗</span></a>
      </div>
      <a class="hero-github" href="https://github.com/{{ site.author.socials.github }}" target="_blank" rel="noopener noreferrer"><span aria-hidden="true">↗</span> github.com/{{ site.author.socials.github }}</a>
    </div>
    <aside class="hero-note" aria-label="Professional information">
      <span class="note-label">Currently</span>
      <p>Integration Engineer<br><strong>Inchcape</strong></p>
      <span class="note-rule"></span>
      <span class="note-label">Working across</span>
      <p>APIs, cloud platforms<br>and enterprise systems</p>
    </aside>
  </section>

  <div class="section-shell">
    <section class="content-section about-section" id="about" aria-labelledby="about-title">
      <div class="section-heading"><p class="section-kicker">01 / About</p><h2 id="about-title">Curious about what happens <span>between the systems.</span></h2></div>
      <div class="about-layout">
        <figure class="about-portrait">
          <img src="{{ '/assets/my-picture.webp' | relative_url }}" alt="Portrait of Mark Anthony Navarro" width="1024" height="1024" loading="lazy" decoding="async">
          <figcaption><span>MARK ANTHONY NAVARRO</span><span>Software Engineer</span></figcaption>
        </figure>
        <div class="about-copy">
          <p class="lead-copy">I’m Mark, a software engineer drawn to the backend work that makes connected products dependable.</p>
          <p>My path has taken me from building complete applications to focusing more closely on APIs, system integration, and the flow of data between services. Today, I work as an Integration Engineer at Inchcape, where I specialize in API development and enterprise integrations.</p>
          <p>I care about clear contracts, maintainable services, asynchronous workflows, and understanding how a system behaves when things go wrong. I keep exploring distributed processing, observability, and practical ways to make software more resilient.</p>
        </div>
      </div>
    </section>

    <section class="content-section experience-section" id="experience" aria-labelledby="experience-title">
      <div class="section-heading"><p class="section-kicker">02 / Experience</p><h2 id="experience-title">Engineering in the space <span>between platforms.</span></h2></div>
      <article class="experience-entry">
        <div class="experience-date"><span class="status-dot" aria-hidden="true"></span> Current</div>
        <div class="experience-main">
          <div class="experience-title-row"><h3>Integration Engineer</h3><span>Inchcape</span></div>
          <p>Developing APIs and connecting enterprise systems across business workflows. The role brings together integration design, platform configuration, security, and the ongoing care needed to keep services communicating reliably.</p>
          <ul class="experience-focus" aria-label="Areas of focus"><li>API development</li><li>OpenAPI / Swagger</li><li>Google Cloud Platform</li><li>Apigee</li><li>Cloud Run</li><li>Application Integration</li><li>Enterprise integration</li><li>API security and lifecycle</li><li>Workflow orchestration</li><li>Event-driven architecture</li><li>Distributed systems</li><li>System interoperability</li><li>Integration reliability</li></ul>
        </div>
      </article>
      <article class="experience-entry experience-entry-previous">
        <div class="experience-date">Sep 2025 – Mar 2026</div>
        <div class="experience-main">
          <div class="experience-title-row"><h3>Software Engineer Intern</h3><span>Quezon City Government · Quezon City Public Library</span></div>
          <p>Designed and built AIMS, a multi-branch asset and inventory management system for library assets and supplies, including request, reservation, transfer, and audit workflows.</p>
          <ul class="experience-focus" aria-label="Internship technologies"><li>Laravel / PHP</li><li>Livewire</li><li>Alpine.js</li><li>MySQL</li><li>Role-based access</li></ul>
        </div>
      </article>
      <p class="experience-footnote">I keep project and technical notes in the <a href="{{ '/blog/' | relative_url }}">engineering journal <span aria-hidden="true">↗</span></a>.</p>
    </section>

    <section class="content-section projects-section" id="projects" aria-labelledby="projects-title">
      <div class="section-heading section-heading-wide"><div><p class="section-kicker">03 / Selected work</p><h2 id="projects-title">Systems built to solve <span>real problems.</span></h2></div><a class="text-link" href="{{ '/projects/' | relative_url }}">All projects <span aria-hidden="true">↗</span></a></div>
      <div class="project-grid">
        <article class="project-card project-card-featured">
          <a class="project-image" href="{{ '/projects/cameco-hris/' | relative_url }}" aria-label="Read the CAMECO HRIS capstone"><img src="{{ '/assets/projects/cameco-hris/landing-page.png' | relative_url }}" srcset="{{ '/assets/optimized/home/cameco-hris-landing-480w.jpg' | relative_url }} 480w, {{ '/assets/optimized/home/cameco-hris-landing-768w.jpg' | relative_url }} 768w, {{ '/assets/optimized/home/cameco-hris-landing-960w.jpg' | relative_url }} 960w, {{ '/assets/projects/cameco-hris/landing-page.png' | relative_url }} 1365w" sizes="(max-width: 680px) calc(100vw - 40px), (max-width: 900px) calc(50vw - 36px), 660px" alt="CAMECO HRIS capstone project" loading="lazy" decoding="async" width="1365" height="595"><span class="project-number">01</span></a>
          <div class="project-copy"><p class="project-type">Capstone · Lead Programmer</p><h3><a href="{{ '/projects/cameco-hris/' | relative_url }}">CAMECO HRIS</a></h3><p>My capstone project, focused on designing an HRIS around an append-only timekeeping ledger, queued RFID event processing, and deterministic payroll computation. The project archive includes detailed engineering pages for the system architecture, event ledger, RFID pipeline, and payroll engine.</p><div class="project-meta"><span>Laravel</span><span>PostgreSQL</span><span>Redis queues</span></div><div class="project-links"><a href="{{ '/projects/cameco-hris/' | relative_url }}">Project overview <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/architecture-overview/' | relative_url }}">Architecture <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/event-ledger/' | relative_url }}">Event ledger <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/rfid-integration/' | relative_url }}">RFID pipeline <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/payroll-engine/' | relative_url }}">Payroll engine <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/' | relative_url }}">All engineering pages <span aria-hidden="true">↗</span></a></div></div>
        </article>
        <article class="project-card">
          <a class="project-image" href="{{ '/projects/geoscope/' | relative_url }}" aria-label="Read the GeoScope project"><img src="{{ '/assets/optimized/home/geoscope-dashboard-1365w.jpg' | relative_url }}" srcset="{{ '/assets/optimized/home/geoscope-dashboard-480w.jpg' | relative_url }} 480w, {{ '/assets/optimized/home/geoscope-dashboard-768w.jpg' | relative_url }} 768w, {{ '/assets/optimized/home/geoscope-dashboard-960w.jpg' | relative_url }} 960w, {{ '/assets/optimized/home/geoscope-dashboard-1365w.jpg' | relative_url }} 1365w" sizes="(max-width: 680px) calc(100vw - 40px), (max-width: 900px) calc(50vw - 36px), 608px" alt="GeoScope IP intelligence dashboard" loading="lazy" decoding="async" width="1365" height="592"><span class="project-number">02</span></a>
          <div class="project-copy"><p class="project-type">API · Data · Web</p><h3><a href="{{ '/projects/geoscope/' | relative_url }}">GeoScope</a></h3><p>An IP intelligence dashboard built around lookup, map visualization, and searchable history. A Next.js and Express application uses Redis for persistent history and HttpOnly cookie authentication.</p><div class="project-meta"><span>Next.js</span><span>Express</span><span>Redis</span></div><div class="project-links"><a href="{{ '/projects/geoscope/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a><a href="https://test-react-program.vercel.app" target="_blank" rel="noopener noreferrer">Live demo <span aria-hidden="true">↗</span></a></div></div>
        </article>
        <article class="project-card">
          <a class="project-image project-image-contain" href="{{ '/projects/clinkkit/' | relative_url }}" aria-label="Read the ClinkKit project"><img src="{{ '/assets/projects/clinkkit/clinkkit-banner.svg' | relative_url }}" alt="ClinkKit modular command line toolkit" loading="lazy" decoding="async" width="1200" height="630"><span class="project-number">03</span></a>
          <div class="project-copy"><p class="project-type">Open source · Developer tools</p><h3><a href="{{ '/projects/clinkkit/' | relative_url }}">ClinkKit</a></h3><p>A modular Lua toolkit for Clink that extends Windows Command Prompt. Its HistoryGuard module adds configurable protection for command history.</p><div class="project-meta"><span>Lua</span><span>Clink</span><span>Modular design</span></div><div class="project-links"><a href="{{ '/projects/clinkkit/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a><a href="https://github.com/max31337/ClinkKit" target="_blank" rel="noopener noreferrer">Source <span aria-hidden="true">↗</span></a></div></div>
        </article>
        <article class="project-card">
          <a class="project-image" href="{{ '/projects/patientmanagementsystem/' | relative_url }}" aria-label="Read the Patient Management System project"><img src="{{ '/assets/optimized/home/patientmanagement-dashboard-1063w.jpg' | relative_url }}" srcset="{{ '/assets/optimized/home/patientmanagement-dashboard-480w.jpg' | relative_url }} 480w, {{ '/assets/optimized/home/patientmanagement-dashboard-768w.jpg' | relative_url }} 768w, {{ '/assets/optimized/home/patientmanagement-dashboard-960w.jpg' | relative_url }} 960w, {{ '/assets/optimized/home/patientmanagement-dashboard-1063w.jpg' | relative_url }} 1063w" sizes="(max-width: 680px) calc(100vw - 40px), (max-width: 900px) calc(50vw - 36px), 608px" alt="Patient Management System dashboard" loading="lazy" decoding="async" width="1063" height="467"><span class="project-number">04</span></a>
          <div class="project-copy"><p class="project-type">Backend · API</p><h3><a href="{{ '/projects/patientmanagementsystem/' | relative_url }}">Patient Management System</a></h3><p>An ASP.NET Core MVC application with a relational data model, authentication, and REST endpoints designed to support integration with other systems.</p><div class="project-meta"><span>C#</span><span>ASP.NET Core</span><span>SQL Server</span></div><div class="project-links"><a href="{{ '/projects/patientmanagementsystem/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a><a href="https://github.com/max31337/PatientManagementSystem" target="_blank" rel="noopener noreferrer">Source <span aria-hidden="true">↗</span></a></div></div>
        </article>
        <article class="project-card">
          <a class="project-image" href="{{ '/projects/queuing/' | relative_url }}" aria-label="Read the Bank Queueing System project"><img src="{{ '/assets/projects/queuing/queue-list.png' | relative_url }}" srcset="{{ '/assets/optimized/home/queue-list-480w.jpg' | relative_url }} 480w, {{ '/assets/optimized/home/queue-list-768w.jpg' | relative_url }} 768w, {{ '/assets/projects/queuing/queue-list.png' | relative_url }} 1364w" sizes="(max-width: 680px) calc(100vw - 40px), (max-width: 900px) calc(50vw - 36px), 608px" alt="Bank Queueing System queue list" loading="lazy" decoding="async" width="1364" height="594"><span class="project-number">05</span></a>
          <div class="project-copy"><p class="project-type">Backend · Hardware integration</p><h3><a href="{{ '/projects/queuing/' | relative_url }}">Bank Queueing System</a></h3><p>A FastAPI queue management system with operator dashboards, hardware button input, printed receipts, and real-time queue updates.</p><div class="project-meta"><span>FastAPI</span><span>SQLAlchemy</span><span>Hardware I/O</span></div><div class="project-links"><a href="{{ '/projects/queuing/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a></div></div>
        </article>
      </div>
    </section>

    <section class="content-section expertise-section" id="expertise" aria-labelledby="expertise-title">
      <div class="section-heading"><p class="section-kicker">04 / Technical expertise</p><h2 id="expertise-title">Tools for thoughtful <span>systems work.</span></h2></div>
      <div class="expertise-layout">
        <div class="tech-icon-collection" id="tech-icon-collection">
          <div class="tech-icon-viewport">
            <div class="tech-icon-track" id="tech-icon-track">
              <ul class="tech-icon-list" aria-label="Technology stacks and tools">
                {% for technology in site.data.technologies %}
                <li class="tech-icon-card" data-tooltip="{{ technology.name }}"><img class="tech-logo{% if technology.icon == 'express.svg' %} tech-logo-express{% endif %}" src="{{ '/assets/tech-icons/' | append: technology.icon | relative_url }}" alt="{{ technology.name }} logo" width="40" height="40" loading="lazy" decoding="async"></li>
                {% endfor %}
              </ul>
              <ul class="tech-icon-list tech-icon-copy" aria-hidden="true">
                {% for technology in site.data.technologies %}
                <li class="tech-icon-card"><img class="tech-logo{% if technology.icon == 'express.svg' %} tech-logo-express{% endif %}" src="{{ '/assets/tech-icons/' | append: technology.icon | relative_url }}" alt="" width="40" height="40" loading="lazy" decoding="async"></li>
                {% endfor %}
              </ul>
            </div>
          </div>
        </div>
        <div class="expertise-list">
          <article class="expertise-row"><h3>Backend development</h3><p>C# · .NET / ASP.NET Core · PHP / Laravel · Python / FastAPI · JavaScript / TypeScript / Express</p></article>
          <article class="expertise-row"><h3>Integration &amp; APIs</h3><p>REST APIs · OpenAPI/Swagger · Google Cloud Platform (GCP) · Apigee · Cloud Run · Application Integration · Authentication · API security · System integration</p></article>
          <article class="expertise-row"><h3>Distributed application patterns</h3><p>Asynchronous processing · Redis queues · WebSockets · Event-driven design · Serverless deployment</p></article>
          <article class="expertise-row"><h3>Data &amp; delivery</h3><p>PostgreSQL · SQL Server · MySQL · Redis · Docker · GitHub Actions</p></article>
        </div>
      </div>
      <p class="expertise-note">A working toolkit shaped by projects and day-to-day integration work. I’m always learning where each tool fits best.</p>
    </section>

    <section class="content-section credentials-section" id="credentials" aria-labelledby="credentials-title">
      <div class="section-heading section-heading-wide credentials-heading"><div><p class="section-kicker">05 / Certificates &amp; credentials</p><h2 id="credentials-title">Learning that supports <span>connected systems.</span></h2></div><a class="button button-quiet credentials-all-link" href="https://www.linkedin.com/in/markanthonynavarro/details/certifications/" target="_blank" rel="noopener noreferrer">View all credentials <span aria-hidden="true">↗</span></a></div>
      <p class="credentials-intro">Selected, verifiable training in API integration and security.</p>
      <div class="credentials-grid">
        <article class="credential-card">
          <a class="credential-badge-image" href="https://www.credly.com/badges/9693017c-ead5-449a-9fe9-595ee12c786a/linked_in_profile" target="_blank" rel="noopener noreferrer" aria-label="View Develop and Secure APIs with Apigee X badge on Credly"><img src="{{ '/assets/credentials/apigee-develop-secure.png' | relative_url }}" alt="Develop and Secure APIs with Apigee X skill badge from Google Cloud" width="320" height="320" loading="lazy" decoding="async"></a>
          <div class="credential-card-body">
            <div class="credential-card-meta"><span>Google · Skill badge</span><time datetime="2026-09">Sep 2026</time></div>
            <h3><a href="https://www.credly.com/badges/9693017c-ead5-449a-9fe9-595ee12c786a/linked_in_profile" target="_blank" rel="noopener noreferrer">Develop and Secure APIs with Apigee X</a></h3>
            <p>API products, OAuth, service accounts, and integrations with Google Cloud services.</p>
            <a class="credential-card-link" href="https://www.credly.com/badges/9693017c-ead5-449a-9fe9-595ee12c786a/linked_in_profile" target="_blank" rel="noopener noreferrer">View verified badge <span aria-hidden="true">↗</span></a>
          </div>
        </article>
        <article class="credential-card">
          <a class="credential-badge-image" href="https://www.credly.com/badges/e3799278-e667-4ca8-a51d-5a046c9c85d3/linked_in_profile" target="_blank" rel="noopener noreferrer" aria-label="View Deploy and Manage Apigee X badge on Credly"><img src="{{ '/assets/credentials/apigee-deploy-manage.png' | relative_url }}" alt="Deploy and Manage Apigee X skill badge from Google Cloud" width="320" height="320" loading="lazy" decoding="async"></a>
          <div class="credential-card-body">
            <div class="credential-card-meta"><span>Google · Skill badge</span><time datetime="2026-10">Oct 2026</time></div>
            <h3><a href="https://www.credly.com/badges/e3799278-e667-4ca8-a51d-5a046c9c85d3/linked_in_profile" target="_blank" rel="noopener noreferrer">Deploy and Manage Apigee X</a></h3>
            <p>Apigee X architecture, Google Cloud provisioning, and API protection with Cloud Armor.</p>
            <a class="credential-card-link" href="https://www.credly.com/badges/e3799278-e667-4ca8-a51d-5a046c9c85d3/linked_in_profile" target="_blank" rel="noopener noreferrer">View verified badge <span aria-hidden="true">↗</span></a>
          </div>
        </article>
        <article class="credential-card">
          <a class="credential-badge-image" href="https://www.credly.com/badges/658372ee-9f50-4f84-aa24-5d74b9ad63a3/linked_in_profile" target="_blank" rel="noopener noreferrer" aria-label="View Introduction to Cybersecurity badge on Credly"><img src="{{ '/assets/credentials/cisco-cybersecurity.png' | relative_url }}" alt="Introduction to Cybersecurity verified badge from Cisco Networking Academy" width="320" height="320" loading="lazy" decoding="async"></a>
          <div class="credential-card-body">
            <div class="credential-card-meta"><span>Cisco · Course badge</span><time datetime="2026-01">Jan 2026</time></div>
            <h3><a href="https://www.credly.com/badges/658372ee-9f50-4f84-aa24-5d74b9ad63a3/linked_in_profile" target="_blank" rel="noopener noreferrer">Introduction to Cybersecurity</a></h3>
            <p>Foundational security concepts, common vulnerabilities, threat detection, and defense.</p>
            <a class="credential-card-link" href="https://www.credly.com/badges/658372ee-9f50-4f84-aa24-5d74b9ad63a3/linked_in_profile" target="_blank" rel="noopener noreferrer">View verified badge <span aria-hidden="true">↗</span></a>
          </div>
        </article>
        <article class="credential-card">
          <a class="credential-badge-image" href="https://www.credly.com/badges/65561812-ad85-49b3-a6d8-4ce9a9b7f4bf/linked_in_profile" target="_blank" rel="noopener noreferrer" aria-label="View Network Defense badge on Credly"><img src="{{ '/assets/credentials/cisco-network-defense.png' | relative_url }}" alt="Network Defense verified badge from Cisco Networking Academy" width="320" height="320" loading="lazy" decoding="async"></a>
          <div class="credential-card-body">
            <div class="credential-card-meta"><span>Cisco · Course badge</span><time datetime="2026-04">Apr 2026</time></div>
            <h3><a href="https://www.credly.com/badges/65561812-ad85-49b3-a6d8-4ce9a9b7f4bf/linked_in_profile" target="_blank" rel="noopener noreferrer">Network Defense</a></h3>
            <p>Network monitoring and protection, including access control, firewalls, and cloud security.</p>
            <a class="credential-card-link" href="https://www.credly.com/badges/65561812-ad85-49b3-a6d8-4ce9a9b7f4bf/linked_in_profile" target="_blank" rel="noopener noreferrer">View verified badge <span aria-hidden="true">↗</span></a>
          </div>
        </article>
      </div>
    </section>

    <section class="content-section interests-section" id="interests" aria-labelledby="interests-title">
      <div class="section-heading"><p class="section-kicker">06 / Engineering notebook</p><h2 id="interests-title">Questions I keep <span>coming back to.</span></h2></div>
      <div class="interest-layout"><p class="interest-intro">The details that make services easier to evolve, operate, and trust.</p><ul class="interest-list"><li><span>01</span> Idempotent processing and safe retries</li><li><span>02</span> Event-driven architecture and delivery guarantees</li><li><span>03</span> API gateway design and stable contracts</li><li><span>04</span> Fault tolerance, resilience, and observability</li><li><span>05</span> Domain boundaries and maintainable backend architecture</li></ul></div>
    </section>

    <section class="contact-section" id="contact" aria-labelledby="contact-title">
      <div><p class="section-kicker">07 / Contact</p><h2 id="contact-title">Let’s connect the dots.</h2><p class="contact-copy">For engineering conversations, collaboration, and professional opportunities, you can reach me here.</p></div>
      <div class="contact-links">
        <a class="contact-email" href="mailto:{{ site.author.email }}"><span class="contact-link-label"><svg class="contact-icon contact-icon-mail" aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m4 7 8 6 8-6"/></svg>Email <small>{{ site.author.email }}</small></span><span class="contact-link-arrow" aria-hidden="true">↗</span></a>
        <a href="https://github.com/{{ site.author.socials.github }}" target="_blank" rel="noopener noreferrer"><span class="contact-link-label"><svg class="contact-icon" aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M12 .9a11.1 11.1 0 0 0-3.51 21.63c.56.1.76-.24.76-.54v-2.02c-3.1.67-3.76-1.31-3.76-1.31-.51-1.29-1.24-1.63-1.24-1.63-1.02-.7.08-.69.08-.69 1.13.08 1.73 1.16 1.73 1.16 1 .1.81 2.6 4.06 1.84.1-.72.4-1.2.72-1.48-2.48-.28-5.1-1.24-5.1-5.52 0-1.22.44-2.21 1.16-2.99-.12-.29-.5-1.42.11-2.95 0 0 .95-.3 3.05 1.14a10.6 10.6 0 0 1 5.56 0c2.12-1.44 3.06-1.14 3.06-1.14.61 1.53.23 2.66.12 2.95.72.78 1.15 1.77 1.15 2.99 0 4.29-2.62 5.23-5.11 5.51.4.35.76 1.02.76 2.07v3.07c0 .3.2.65.77.54A11.1 11.1 0 0 0 12 .9Z"/></svg>GitHub</span><span class="contact-link-arrow" aria-hidden="true">↗</span></a>
        <a href="https://www.linkedin.com/in/{{ site.author.socials.linkedin }}/" target="_blank" rel="noopener noreferrer"><span class="contact-link-label"><svg class="contact-icon contact-icon-linkedin" aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M19 3H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V5a2 2 0 0 0-2-2ZM8.1 18H5.4V9.4h2.7ZM6.75 8.2a1.56 1.56 0 1 1 0-3.12 1.56 1.56 0 0 1 0 3.12ZM18.6 18h-2.7v-4.2c0-1-.02-2.3-1.4-2.3-1.4 0-1.62 1.1-1.62 2.22V18h-2.7V9.4h2.6v1.17h.04a2.85 2.85 0 0 1 2.56-1.4c2.74 0 3.25 1.8 3.25 4.13Z"/></svg>LinkedIn</span><span class="contact-link-arrow" aria-hidden="true">↗</span></a>
      </div>
    </section>
  </div>
</section>
