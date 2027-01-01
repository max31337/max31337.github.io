---
layout: default
title: Projects
description: Backend applications, APIs, integration work, and engineering experiments by Mark Anthony Navarro.
---
<section class="projects-index-page" aria-labelledby="projects-index-title">
  <header class="projects-index-heading">
    <div>
      <p class="section-kicker">03 / Selected work</p>
      <h1 id="projects-index-title">Systems built to solve <span>real problems.</span></h1>
      <p class="projects-index-intro">A collection of applications and engineering explorations, with a growing focus on backend systems, APIs, and reliable integration.</p>
    </div>
    <div class="projects-count" aria-label="Eight selected projects"><strong>08</strong><span>Projects</span></div>
  </header>

  <div class="project-grid">
    <article class="project-card project-card-featured">
      <a class="project-image" href="{{ '/projects/cameco-hris/' | relative_url }}" aria-label="Read the CAMECO HRIS capstone"><img src="{{ '/assets/projects/cameco-hris/landing-page.png' | relative_url }}" alt="CAMECO HRIS capstone project" loading="lazy" width="1200" height="760"><span class="project-number">01</span></a>
      <div class="project-copy"><p class="project-type">Capstone · Lead Programmer</p><h2><a href="{{ '/projects/cameco-hris/' | relative_url }}">CAMECO HRIS</a></h2><p>My capstone project, focused on designing an HRIS around an append-only timekeeping ledger, queued RFID event processing, and deterministic payroll computation. Explore the project overview and detailed engineering pages.</p><div class="project-meta"><span>Laravel</span><span>PostgreSQL</span><span>Redis queues</span></div><div class="project-links"><a href="{{ '/projects/cameco-hris/' | relative_url }}">Project overview <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/architecture-overview/' | relative_url }}">Architecture <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/event-ledger/' | relative_url }}">Event ledger <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/rfid-integration/' | relative_url }}">RFID pipeline <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/payroll-engine/' | relative_url }}">Payroll engine <span aria-hidden="true">↗</span></a><a href="{{ '/projects/cameco-hris/docs/' | relative_url }}">All engineering pages <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image" href="{{ '/projects/geoscope/' | relative_url }}" aria-label="Read the GeoScope project"><img src="{{ '/assets/projects/geoscope/dashboard.png' | relative_url }}" alt="GeoScope IP intelligence dashboard" loading="lazy" width="1200" height="760"><span class="project-number">02</span></a>
      <div class="project-copy"><p class="project-type">API · Data · Web</p><h2><a href="{{ '/projects/geoscope/' | relative_url }}">GeoScope</a></h2><p>An IP intelligence dashboard built around lookup, map visualization, and searchable history, with Redis-backed persistence and HttpOnly cookie authentication.</p><div class="project-meta"><span>Next.js</span><span>Express</span><span>Redis</span></div><div class="project-links"><a href="{{ '/projects/geoscope/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a><a href="https://test-react-program.vercel.app" target="_blank" rel="noopener noreferrer">Live demo <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image project-image-contain" href="{{ '/projects/clinkkit/' | relative_url }}" aria-label="Read the ClinkKit project"><img src="{{ '/assets/projects/clinkkit/clinkkit-banner.svg' | relative_url }}" alt="ClinkKit modular command line toolkit" loading="lazy" width="1200" height="630"><span class="project-number">03</span></a>
      <div class="project-copy"><p class="project-type">Open source · Developer tools</p><h2><a href="{{ '/projects/clinkkit/' | relative_url }}">ClinkKit</a></h2><p>A modular Lua toolkit for Clink that extends Windows Command Prompt. Its HistoryGuard module adds configurable protection for command history.</p><div class="project-meta"><span>Lua</span><span>Clink</span><span>Modular design</span></div><div class="project-links"><a href="{{ '/projects/clinkkit/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a><a href="https://github.com/max31337/ClinkKit" target="_blank" rel="noopener noreferrer">Source <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image" href="{{ '/projects/patientmanagementsystem/' | relative_url }}" aria-label="Read the Patient Management System project"><img src="{{ '/assets/projects/patientmanagementsystem/dashboard.png' | relative_url }}" alt="Patient Management System dashboard" loading="lazy" width="1200" height="760"><span class="project-number">04</span></a>
      <div class="project-copy"><p class="project-type">Backend · API</p><h2><a href="{{ '/projects/patientmanagementsystem/' | relative_url }}">Patient Management System</a></h2><p>An ASP.NET Core MVC application with a relational data model, authentication, and REST endpoints designed to support integration with other systems.</p><div class="project-meta"><span>C#</span><span>ASP.NET Core</span><span>SQL Server</span></div><div class="project-links"><a href="{{ '/projects/patientmanagementsystem/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a><a href="https://github.com/max31337/PatientManagementSystem" target="_blank" rel="noopener noreferrer">Source <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image" href="{{ '/projects/salesoptimizer/' | relative_url }}" aria-label="Read the SalesOptimizer project"><img src="{{ '/assets/projects/salesoptimizer/superadmin-overview.webp' | relative_url }}" alt="SalesOptimizer administration dashboard" loading="lazy" width="1200" height="760"><span class="project-number">05</span></a>
      <div class="project-copy"><p class="project-type">In progress · SaaS</p><h2><a href="{{ '/projects/salesoptimizer/' | relative_url }}">SalesOptimizer</a></h2><p>A multi-tenant CRM exploration with API-driven workflows, real-time SLA metrics, and alert delivery.</p><div class="project-meta"><span>FastAPI</span><span>REST APIs</span><span>WebSockets</span></div><div class="project-links"><a href="{{ '/projects/salesoptimizer/' | relative_url }}">Project notes <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image" href="{{ '/projects/flowforge/' | relative_url }}" aria-label="Read the FlowForge project"><img src="{{ '/assets/projects/flowforge/superadmin-dashboard.png' | relative_url }}" alt="FlowForge administration dashboard" loading="lazy" width="1200" height="760"><span class="project-number">06</span></a>
      <div class="project-copy"><p class="project-type">In progress · Full stack</p><h2><a href="{{ '/projects/flowforge/' | relative_url }}">FlowForge</a></h2><p>A multi-tenant SaaS dashboard built as a TALL stack project with Laravel, Livewire, and PostgreSQL.</p><div class="project-meta"><span>Laravel</span><span>Livewire</span><span>PostgreSQL</span></div><div class="project-links"><a href="{{ '/projects/flowforge/' | relative_url }}">Project notes <span aria-hidden="true">↗</span></a><a href="https://github.com/max31337/FlowForge" target="_blank" rel="noopener noreferrer">Source <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image" href="{{ '/projects/queuing/' | relative_url }}" aria-label="Read the Bank Queueing System project"><img src="{{ '/assets/projects/queuing/queue-list.png' | relative_url }}" alt="Bank Queueing System queue list" loading="lazy" width="1200" height="760"><span class="project-number">07</span></a>
      <div class="project-copy"><p class="project-type">Backend · Hardware integration</p><h2><a href="{{ '/projects/queuing/' | relative_url }}">Bank Queueing System</a></h2><p>A FastAPI queue management system with operator dashboards, hardware button input, printed receipts, and real-time queue updates.</p><div class="project-meta"><span>FastAPI</span><span>SQLAlchemy</span><span>Hardware I/O</span></div><div class="project-links"><a href="{{ '/projects/queuing/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a></div></div>
    </article>

    <article class="project-card">
      <a class="project-image" href="{{ '/projects/todo-app/' | relative_url }}" aria-label="Read the To-Do and Task Management App"><img src="{{ '/assets/projects/todo-app/dashboard-with-completed-task.png' | relative_url }}" alt="Task management dashboard" loading="lazy" width="1200" height="760"><span class="project-number">08</span></a>
      <div class="project-copy"><p class="project-type">Full stack · MVC</p><h2><a href="{{ '/projects/todo-app/' | relative_url }}">To-Do and Task Management App</a></h2><p>A PHP and MySQL MVC application with authentication, task priorities, deadlines, and dashboard analytics.</p><div class="project-meta"><span>PHP</span><span>MySQL</span><span>MVC</span></div><div class="project-links"><a href="{{ '/projects/todo-app/' | relative_url }}">Case study <span aria-hidden="true">↗</span></a></div></div>
    </article>
  </div>
</section>
