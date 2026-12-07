<a href="https://lat0s.com">
  <img src="assets/hero.svg" width="100%" alt="George Latos, full stack software engineer at RENER Energy. C#, .NET, TypeScript, React, Python, Docker, Azure DevOps, Linux.">
</a>

<p align="center">
  <a href="https://www.linkedin.com/in/latosgeorge"><img src="https://img.shields.io/badge/LinkedIn-latosgeorge-6B3FA0?style=flat-square&logo=linkedin&logoColor=white&labelColor=0B0714" alt="LinkedIn"></a>
  <a href="https://lat0s.com"><img src="https://img.shields.io/badge/Portfolio-lat0s.com-F4B942?style=flat-square&logo=googlechrome&logoColor=F4B942&labelColor=0B0714" alt="Portfolio"></a>
  <a href="https://github.com/lat0s/latos-taskmanager"><img src="https://img.shields.io/github/stars/lat0s/latos-taskmanager?style=flat-square&label=latos-taskmanager&logo=linux&logoColor=white&labelColor=0B0714&color=C4A8FF" alt="latos-taskmanager stars"></a>
  <img src="https://img.shields.io/badge/Remote-EU-8B5CF6?style=flat-square&labelColor=0B0714" alt="Remote, EU">
</p>

## About

I'm George, a **full stack software engineer** at **RENER Energy S.A.** RENER hired me in August 2025 while I was still a student. 15 months later I'm the **second biggest contributor** to Nexus, the **real-time monitoring and control platform for 53 battery and solar parks**, with **1,300+ commits** across the backend, the device layer, the web app and the iOS and Android app, which I built on my own.

Outside RENER I design, build, deploy and run websites and web platforms for businesses in Greece and Cyprus. Eight client sites are live below, plus RENER's own site. Together they have drawn 43k Google search clicks and over 1M impressions. Most of this work lives in private repositories, so this page describes it instead.

I take features from the ticket to production: design notes and ADRs, code, tests, review, CI/CD, deployment and the on-call fix when an alarm fires at night. I've worked in every layer, from the database to the phone app, so I fit into most teams. I explain my work in the reader's terms. Engineers get code and design notes, IT gets clear steps, and managers get cost and dates. I'm finishing an **MSc in Human-Centered AI** at the University of Gothenburg (thesis remaining) and hold a **BSc in Software Engineering and Management** from Chalmers / University of Gothenburg.

<img src="assets/divider.svg" width="100%" alt="">

## At RENER Energy

**Software Engineer, Full Stack · Mobile Team Lead** · Aug 2025 to present · remote, async

- **Built the alarm system from scratch for 53 parks.** Faults that went unseen for up to 12 days now reach operators in real time by ticket, email, SMS and push.
- **Built and released Rener Nexus alone in two months** on the [App Store](https://apps.apple.com/app/rener-nexus/id6831648503) and [Google Play](https://play.google.com/store/apps/details?id=com.renerenergy.nexus). About 230 test files, and one tag ships iOS and Android (React, Capacitor).
- **Fixed battery availability reporting that lost up to 74% of its updates at peak hours** by rewriting it as an incremental per minute job with a 30 day backfill.
- **Moved solar park control onto the core platform with zero change in behavior**, proven by golden tests, and added Modbus, IEC 60870-5-104, OPC UA and MQTT.
- **Saved about €5,200 a year** by moving alerts from paid SMS to push in that app.
- **Cut database transaction latency by 40%** by tuning the database with my manager.
- **Kept operator dashboards on live battery data** by redesigning the real-time telemetry pipeline.
- **Built the safety net for every production change:** a test suite with emulated parks and a promotion gate, a telemetry replay simulator and battery and solar simulators.
- **Connected Nexus to HENEX**, the Greek energy exchange, and built electricity price forecasting, RAG over company data and internal AI tools.
- **Shipped the company website**, [renerenergy.gr](https://renerenergy.gr), in three languages and prerendered for search.

`C#` `.NET` `Python` `TypeScript` `React` `PostgreSQL` `Azure DevOps`

<img src="assets/divider.svg" width="100%" alt="">

## Websites I built and run

Each one is live and maintained. I handled design, development, SEO and deployment for all of them.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://chrysolefou.com"><img src="assets/site-chrysolefou.svg" width="100%" alt="chrysolefou.com"></a>
      <b><a href="https://chrysolefou.com">chrysolefou.com</a></b><br>
      <sub>Recipe platform for a Cypriot TV chef. Semantic recipe search and an AI assistant in the admin.<br><code>Next.js</code> <code>AI search</code></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://gmasouras.com"><img src="assets/site-gmasouras.svg" width="100%" alt="gmasouras.com"></a>
      <b><a href="https://gmasouras.com">gmasouras.com</a></b><br>
      <sub>Bilingual property platform for a construction firm, with viewing bookings and a custom CMS.<br><code>React</code> <code>Supabase</code></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://eoko.gr"><img src="assets/site-eoko.svg" width="100%" alt="eoko.gr"></a>
      <b><a href="https://eoko.gr">eoko.gr</a></b><br>
      <sub>Business directory with 2,000+ listings, AI-assisted imports and an admin CRM.<br><code>React</code> <code>PostgreSQL</code> <code>Docker</code></sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://www.kaloxoritikakotopoula.com"><img src="assets/site-kaloxoritikakotopoula.svg" width="100%" alt="kaloxoritikakotopoula.com"></a>
      <b><a href="https://www.kaloxoritikakotopoula.com">kaloxoritikakotopoula.com</a></b><br>
      <sub>Product site for a poultry producer with a bilingual catalog.<br><code>Astro</code> <code>React</code></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://renerenergy.gr"><img src="assets/site-renerenergy.svg" width="100%" alt="renerenergy.gr"></a>
      <b><a href="https://renerenergy.gr">renerenergy.gr</a></b><br>
      <sub>RENER Energy's company site in three languages, prerendered for SEO.<br><code>React</code> <code>i18n</code></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://www.latos.gr"><img src="assets/site-latos.svg" width="100%" alt="latos.gr"></a>
      <b><a href="https://www.latos.gr">latos.gr</a></b><br>
      <sub>Earthworks and demolition company. Service pages, project gallery and quote requests.<br><code>Next.js</code> <code>Vercel</code></sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://charalabous.com"><img src="assets/site-charalabous.svg" width="100%" alt="charalabous.com"></a>
      <b><a href="https://charalabous.com">charalabous.com</a></b><br>
      <sub>Cleaning supplies distributor. Product catalog with 3D and scroll animation.<br><code>Next.js</code> <code>Three.js</code></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://www.exotico.gr"><img src="assets/site-exotico.svg" width="100%" alt="exotico.gr"></a>
      <b><a href="https://www.exotico.gr">exotico.gr</a></b><br>
      <sub>Beach bar and restaurant. Menu, events and reservations, covered by end-to-end tests.<br><code>Next.js</code> <code>Playwright</code></sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://www.sivori.gr"><img src="assets/site-sivori.svg" width="100%" alt="sivori.gr"></a>
      <b><a href="https://www.sivori.gr">sivori.gr</a></b><br>
      <sub>Private transfers with booking requests in Greek and English.<br><code>Astro</code></sub>
    </td>
  </tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

## Products and platforms

| Project | What it is | Stack |
| :-- | :-- | :-- |
| [**latos-taskmanager**](https://github.com/lat0s/latos-taskmanager) | Open-source task manager for Linux: per-app CPU, memory, disk and GPU, sensors, startup apps and services. Configurable by an AI agent skill. | `Rust` `React` `TypeScript` |
| [**flossophy**](https://github.com/lat0s/flossophy) · [live demo](https://flossophy.lat0s.com) | Dentist booking app for patients and dentists. Typed end to end, race-safe booking, and a bot-gated demo that sleeps when idle. | `Vue` `Koa` `MongoDB` `TypeScript` |
| **Nexus EMS & SCADA** (RENER, private) | Monitoring and control for battery storage and solar parks, with web and mobile apps for operators. | `C#` `.NET` `React` |
| **Melo** (private, in development) | Restaurant POS and back office, built with one other developer (about 2,000 of 3,000 commits mine): offline-first cashier, kitchen display, myDATA tax receipts, card terminal payments and cloud sync. | `.NET` `React` |
| **eoko** (private) | Multi-site directory platform with vector search and AI-assisted imports. | `React` `PostgreSQL` |
| [**bachelor-thesis**](https://github.com/lat0s/bachelor-thesis) | Measured how AI-generated code affects quality, performance and security in web apps. | `JavaScript` `research` |
| [**GreenThumb**](https://github.com/lat0s/GreenThumb) | University team project, where I was the main contributor: IoT plant monitoring with an Android app. | `Java` `IoT` |

<img src="assets/divider.svg" width="100%" alt="">

## Skills

<img src="assets/skills.svg" width="100%" alt="Skills: .NET and C#, TypeScript, React, Next.js, Python, Rust, PostgreSQL, Docker, CI/CD, Linux, LLM and RAG, mobile">

- **Languages:** C#, TypeScript, Python, SQL, C++, JavaScript, Rust, Java
- **Backend:** .NET, ASP.NET Core, Node.js, REST APIs, PostgreSQL, event-driven systems
- **Frontend and mobile:** React, Next.js, Angular, Vue, Capacitor (Android, iOS)
- **AI:** LLM applications, RAG, vector search, AI agents, forecasting
- **Cloud and DevOps:** Docker, CI/CD (Azure DevOps, GitHub Actions), Linux servers, network security
- **Practice:** system design, code review, testing, Agile, technical SEO

<img src="assets/divider.svg" width="100%" alt="">

## Infrastructure and delivery

<img src="assets/pipeline.svg" width="100%" alt="Delivery pipeline: git push, review, CI tests, build, deploy, monitor">

I deploy and run production systems end to end:

- **CI/CD** with automated builds, tests and reviews on every change.
- **Containerized deployments** on cloud and Linux servers I set up and secure myself.
- **Security:** firewalls, private admin access, encrypted secrets and tested backups.
- **Monitoring** with alerts, so problems are fixed before users notice.

<img src="assets/divider.svg" width="100%" alt="">

## Education

- **MSc Human-Centered Artificial Intelligence**, University of Gothenburg, 2025 to 2027. Coursework done, thesis remaining. Explainable AI, AI law (GDPR, EU AI Act), NLP.
- **BSc Software Engineering and Management**, Chalmers / University of Gothenburg, 2022 to 2025. Software architecture, distributed systems, agile methods.

Greek (native) · English (fluent) · Swedish (conversational) · Military service completed

<p align="center">
  <a href="https://www.linkedin.com/in/latosgeorge"><img src="https://img.shields.io/badge/Open_to_full--stack_and_backend_roles-Get_in_touch-F4B942?style=for-the-badge&logo=linkedin&logoColor=0B0714&labelColor=6B3FA0" alt="Open to full-stack and backend roles. Get in touch on LinkedIn."></a>
</p>
