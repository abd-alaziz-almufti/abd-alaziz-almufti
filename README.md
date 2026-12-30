<p align="center">
  <picture>
    <source media="(max-width: 1011px) and (prefers-reduced-motion: reduce)" srcset="assets/banner-phone-still.webp 2x" width="450">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-still.webp 2x">
    <source media="(max-width: 1011px)" srcset="assets/banner-phone.webp 2x" width="450">
    <img src="assets/banner.webp" width="846" alt="I build the backend behind your product. An app screen turns around, and behind it stand three walls with a doorway in each and a database.">
  </picture>
</p>

<p><a href="https://abdalaziz-almufti.is-a.dev/"><picture><source media="(max-width: 480px)" srcset="assets/button-portfolio.svg" width="41.4%"><img src="assets/button-portfolio.svg" height="45" alt="Portfolio"></picture></a><a href="https://www.linkedin.com/in/abdalaziz-almufti-a6a9a53a9/"><picture><source media="(max-width: 480px)" srcset="assets/button-linkedin.svg" width="34.0%"><img src="assets/button-linkedin.svg" height="45" alt="LinkedIn"></picture></a><a href="mailto:abedalmufti@gmail.com"><picture><source media="(max-width: 480px)" srcset="assets/button-email.svg" width="24.3%"><img src="assets/button-email.svg" height="45" alt="Email"></picture></a></p>

I'm [**Abdalaziz Almufti** (عبدالعزيز&nbsp;المفتي)](https://abdalaziz-almufti.is-a.dev/), a Laravel backend developer in Gaza with hands-on front-end experience in Next.js. I design secure APIs, multi-tenant SaaS and AI features, and I founded and lead [**HealthyLife AI**](https://healthylifecoach.app/en), an Arabic-first platform for nutrition specialists that is live today.

I'm open to remote backend roles, full-time included, and to freelance backend builds.

## Selected work

In every picture, the apricot paper is the backend: the rule at work behind the screen.

<p align="center"><a href="https://abdalaziz-almufti.is-a.dev/work/healthylife-ai"><picture><source media="(max-width: 1011px)" srcset="assets/healthylife-phone.webp 2x" width="408"><img src="assets/healthylife.webp" width="846" alt="HealthyLife AI, live in production: an Arabic-first SaaS platform for nutrition clinics. Read the case study."></picture></a></p>

<p align="center"><a href="https://abdalaziz-almufti.is-a.dev/work/real-estate-saas"><picture><source media="(max-width: 1011px)" srcset="assets/realestate-phone.webp 2x" width="408"><source media="(min-width: 1012px)" srcset="assets/realestate.webp 3x" width="33.33%"><img src="assets/realestate.webp" alt="Real estate SaaS: many companies on one platform, built with a partner. Isolation is written once, for twelve models. Read the case study."></picture></a><a href="https://abdalaziz-almufti.is-a.dev/work/ai-expense-manager"><picture><source media="(max-width: 1011px)" srcset="assets/expense-phone.webp 2x" width="408"><source media="(min-width: 1012px)" srcset="assets/expense.webp 3x" width="33.33%"><img src="assets/expense.webp" alt="AI expense manager: budget advice from OpenAI, requested as strict JSON and checked before the app uses it. Read the case study."></picture></a><a href="https://abdalaziz-almufti.is-a.dev/work/university-platform"><picture><source media="(max-width: 1011px)" srcset="assets/university-phone.webp 2x" width="408"><source media="(min-width: 1012px)" srcset="assets/university.webp 3x" width="33.33%"><img src="assets/university.webp" alt="University platform: every student request reaches the right staff. Graduation project, defended with distinction. Read the case study."></picture></a></p>

<table>
<tr><th width="560" align="left">Project and stack</th><th width="286" align="left">Open it</th></tr>
<tr><td><b>HealthyLife AI:</b> Laravel 13, Next.js 16, MySQL 8, Flutter</td><td><a href="https://healthylifecoach.app/en">Platform</a> · <a href="https://github.com/HealthyLife-AI/Backend-Laravel">Backend</a> · <a href="https://github.com/HealthyLife-AI/Frontend-Nextjs">Dashboard</a></td></tr>
<tr><td><b>Real estate SaaS:</b> Laravel 12, Filament 3, Next.js 16, MySQL, Stripe</td><td><a href="https://real-state-frontend-with-nextjs-meo.vercel.app/">Live demo</a> · <a href="https://github.com/abd-alaziz-almufti/real-estate-system">Backend</a> · <a href="https://github.com/abd-alaziz-almufti/real_state_frontend_with_nextjs">Frontend</a></td></tr>
<tr><td><b>AI expense manager:</b> Laravel 12, Filament 4, OpenAI API, MySQL</td><td><a href="https://expense-manager-project-production.up.railway.app/user/login">Live demo</a> · <a href="https://github.com/abd-alaziz-almufti/Expense-Manager-Project">Code</a></td></tr>
<tr><td><b>University platform:</b> Laravel 12, Livewire 3, Filament 4, PostgreSQL</td><td><a href="https://uup-iug.onrender.com/">Live demo</a> · <a href="https://github.com/abd-alaziz-almufti/uup-iug">Code</a></td></tr>
<tr><td><b>Dental clinic backend:</b> Laravel, role-based access, several branches</td><td><a href="https://github.com/abd-alaziz-almufti/DentalClinicManagementSystem">Code</a></td></tr>
<tr><td><b>Expense microservices:</b> Java, Spring Boot, event-driven</td><td><a href="https://github.com/abd-alaziz-almufti/Expense-Management-SpringBoot">Code</a></td></tr>
</table>

## What happens behind one tap

The three doorways in the banner are real. In HealthyLife AI, a request walks through them before it may touch a patient's file:

<p align="center"><picture><source media="(max-width: 1011px) and (prefers-reduced-motion: reduce)" srcset="assets/request-phone-still.svg" width="360"><source media="(prefers-reduced-motion: reduce)" srcset="assets/request-still.svg"><source media="(max-width: 1011px)" srcset="assets/request-phone.svg" width="360"><img src="assets/request.svg" width="846" alt="A request leaves the clinic dashboard or the patient app and passes three doorways: a token valid for 15 minutes, permissions by role, and a clinic scope on every query. A nutritionist opening one of their own patients gets 200 OK from MySQL 8. The same account asking for another clinic's patient is stopped at the third doorway with 404 Not Found."></picture></p>

The backend has more than 1,500 automated tests. One set signs in as one nutritionist and tries to open another's patients, plans, summaries and alerts. [The case study](https://abdalaziz-almufti.is-a.dev/work/healthylife-ai#data-isolation) shows the code behind the third doorway.

## What I work with

**Backend**<br>
<kbd><picture><img src="assets/icons/laravel.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Laravel</kbd>
<kbd><picture><img src="assets/icons/php.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;PHP</kbd>
<kbd><picture><img src="assets/icons/rest-api.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;REST&nbsp;APIs</kbd>
<kbd><picture><img src="assets/icons/livewire.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Livewire</kbd>
<kbd><picture><img src="assets/icons/filament.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Filament</kbd>
<kbd><picture><img src="assets/icons/queues.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Queues&nbsp;and&nbsp;events</kbd>
<kbd><picture><img src="assets/icons/java.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Java</kbd>
<kbd><picture><img src="assets/icons/spring-boot.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Spring&nbsp;Boot</kbd>

**Data and tools**<br>
<kbd><picture><img src="assets/icons/mysql.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;MySQL</kbd>
<kbd><picture><img src="assets/icons/postgresql.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;PostgreSQL</kbd>
<kbd><picture><img src="assets/icons/rabbitmq.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;RabbitMQ</kbd>
<kbd><picture><img src="assets/icons/docker.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Docker</kbd>
<kbd><picture><img src="assets/icons/phpunit.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;PHPUnit</kbd>
<kbd><picture><img src="assets/icons/postman.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Postman</kbd>
<kbd><picture><img src="assets/icons/git.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Git</kbd>

**Frontend and AI**<br>
<kbd><picture><img src="assets/icons/nextjs.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Next.js</kbd>
<kbd><picture><img src="assets/icons/react.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;React</kbd>
<kbd><picture><img src="assets/icons/typescript.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;TypeScript</kbd>
<kbd><picture><img src="assets/icons/javascript.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;JavaScript</kbd>
<kbd><picture><img src="assets/icons/tailwindcss.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Tailwind&nbsp;CSS</kbd>
<kbd><picture><img src="assets/icons/claude.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;Claude&nbsp;API</kbd>
<kbd><picture><img src="assets/icons/openai-api.svg" width="14" height="14" align="absmiddle" alt=""></picture>&nbsp;OpenAI&nbsp;API</kbd>

**Architecture**<br>
Multi-tenant isolation, role-based access, maker–checker approvals, API contracts, event-driven design, query tuning and caching.

## Certifications and background

- **Anthropic Education:** [Building with the Claude API](https://verify.skilljar.com/c/7nz2rcvvsxtz), [AI Fluency: Framework & Foundations](https://verify.skilljar.com/c/a2uyixvqek63), [Claude Code 101](https://verify.skilljar.com/c/h9unvpzxc9mu)
- **CodeMap Accelerator 2026, Taqat:** programming track, selected through a competitive interview
- **B.Sc. in Software Development:** Islamic University of Gaza, 2026

<details>
<summary><b>بالعربية</b></summary>
<br>
<div dir="rtl" lang="ar">

أنا [**عبدالعزيز المفتي**](https://abdalaziz-almufti.is-a.dev/ar)، مطوّر Backend بـ Laravel من غزة ولديّ خبرة عملية في الواجهات الأمامية بـ Next.js. أصمّم واجهات API آمنة وأنظمة SaaS متعددة المستأجرين وميزات ذكاء اصطناعي، وأسّست وأقود [**HealthyLife AI**](https://healthylifecoach.app/ar)، منصة عربية لأخصائيي التغذية وهي تعمل اليوم لدى مستخدميها.

متاح لوظائف Backend عن بُعد، ومنها الدوام الكامل، ولمشاريع مستقلة. [كل الأعمال ودراسات الحالة بالعربية](https://abdalaziz-almufti.is-a.dev/ar#work).

</div>
</details>

<br>

**Need a backend for your product?** Write to [abedalmufti@gmail.com](mailto:abedalmufti@gmail.com), or [see how I work](https://abdalaziz-almufti.is-a.dev/#services).
