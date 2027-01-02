<p align="center">
  <a href="https://jihan-portfolio-theta.vercel.app/">
    <img src="assets/banner.svg" width="100%" alt="Jihan Chowdhury, AI Engineer Intern at Hitachi, February to December 2026. Animated replay of a recorded AI SRE Agent test run: the alert blames payments, the agent finds that users is down and restarts it, and orders goes from 64% to 0% errors. 95% correct on 37 test incidents, averaged over 3 runs." />
  </a>
</p>

<h1 align="center">Jihan Chowdhury — Computer Software Engineering @ TMU</h1>

<p align="center">
  Previously AI Engineer Intern at Hitachi (February to December 2026). Looking for 2027 software, AI and automation engineering internships.
</p>

<p align="center">
  <a href="https://jihan-portfolio-theta.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/jihanchowdhury334/">LinkedIn</a>
</p>

---

## Tech Stack

<p align="center">
  <img src="assets/cards/stack-languages.svg" width="410" alt="Languages: Python, Java, TypeScript, JavaScript, SQL, C, C++, PHP, Bash, VBA" />
  <img src="assets/cards/stack-frameworks.svg" width="410" alt="Frameworks and Libraries: React, Next.js, Node.js, Express.js, Spring Boot, FastAPI, Flask, Tailwind CSS, Vite, Pydantic, SQLAlchemy, Drizzle ORM" />
  <img src="assets/cards/stack-ai.svg" width="410" alt="AI and Machine Learning: PyTorch, XGBoost, MLflow, scikit-learn, Pandas, Claude API, Claude Code, AWS Bedrock, Azure OpenAI, GitHub Copilot" />
  <img src="assets/cards/stack-testing.svg" width="410" alt="Testing and Monitoring: GitHub Actions, pytest, JUnit, Playwright, Trivy, Prometheus, Grafana, OpenTelemetry, k6" />
  <img src="assets/cards/stack-databases.svg" width="410" alt="Databases: PostgreSQL, MongoDB, Oracle SQL, SQLite, Supabase" />
  <img src="assets/cards/stack-cloud.svg" width="410" alt="Cloud and Infrastructure: Docker, Kubernetes, AWS, Kafka, Linux / Unix, Vercel, Git, Bitbucket" />
</p>

---

## Featured Projects

<p align="center">
  <a href="https://github.com/JihanChowdhury334/handoff"><img src="assets/cards/handoff.svg" width="410" alt="Handoff. A delivery app that matches orders to couriers on a live map, built to survive server crashes. 100 simulated orders a second in load tests" /></a>
  <a href="https://github.com/JihanChowdhury334/ai-sre-agent"><img src="assets/cards/ai-sre-agent.svg" width="410" alt="AI SRE Agent. An AI on-call engineer that finds why a system broke and suggests a fix for a person to approve. 95% correct on 37 test incidents (3-run average)" /></a>
  <a href="https://github.com/JihanChowdhury334/League-Insights-AI"><img src="assets/cards/league-insights.svg" width="410" alt="League Insights AI. Turns a year of League of Legends matches into stats and an AI season recap. I led a team of three. About 200 unique players analysed in one month" /></a>
  <a href="https://github.com/JihanChowdhury334/front-row-ticketing"><img src="assets/cards/front-row.svg" width="410" alt="Front Row. Event ticketing with limited seats and a waitlist. Formerly my Library Platform. 20 people race for the last seat, exactly 1 gets it" /></a>
  <a href="https://github.com/JihanChowdhury334/earnings-call-checker"><img src="assets/cards/spincheck.svg" width="410" alt="SpinCheck. Checks the numbers in NVIDIA&#x27;s written earnings commentary against its SEC filings. 204 of 214 planted errors caught, no false alarms" /></a>
  <a href="https://github.com/JihanChowdhury334/E-Commerce-DBMS"><img src="assets/cards/e-commerce.svg" width="410" alt="E-Commerce DBMS. A database course project: an online store with a PHP interface to add, edit and search records. 11 linked tables with reporting views" /></a>
</p>

<p align="center">
  <b>Live demo:</b> <a href="https://nextjs-university-library-ten.vercel.app">Front Row</a><br/>
  <b>Code:</b> <a href="https://github.com/JihanChowdhury334/handoff">Handoff</a> ·
  <a href="https://github.com/JihanChowdhury334/ai-sre-agent">AI SRE Agent</a> ·
  <a href="https://github.com/JihanChowdhury334/League-Insights-AI">League Insights AI</a> ·
  <a href="https://github.com/JihanChowdhury334/front-row-ticketing">Front Row</a> ·
  <a href="https://github.com/JihanChowdhury334/earnings-call-checker">SpinCheck</a> ·
  <a href="https://github.com/JihanChowdhury334/E-Commerce-DBMS">E-Commerce DBMS</a>
</p>

<details>
<summary><b>More about each project</b></summary>

### Handoff

A delivery app that matches orders to couriers on a live map. The city, orders and couriers are simulated.

<p align="center">
  <a href="https://github.com/JihanChowdhury334/handoff"><img src="https://raw.githubusercontent.com/JihanChowdhury334/handoff/main/docs/demo.gif" width="640" alt="Handoff demo: placing an order on the live map and watching a courier collect it" /></a>
</p>

- **Built for load:** handled **100 simulated orders per second** in tests with 2,000 simulated couriers.
- **Faster deliveries:** cut average dinner-rush delivery time from **64 to 27 minutes** in simulation, compared with always serving the oldest order first.
- **Survives a crash:** lost **none of 800 simulated orders** when a server crashed mid-test.

📂 **GitHub:** https://github.com/JihanChowdhury334/handoff

### AI SRE Agent

An AI on-call engineer, tested against a small online shop that breaks on purpose. It gets only the alert, reads the metrics, logs and recent deploys, finds the cause and suggests a fix for a person to approve.

- **Finds the real cause:** **95% correct on 37 test incidents**, averaged over 3 runs.
- **Checks before it acts:** each fix is checked against live system data before it can run.
- **Full app around it:** a REST API and a React dashboard for approving fixes, with GitHub Actions testing every change.

📂 **GitHub:** https://github.com/JihanChowdhury334/ai-sre-agent

### League Insights AI

Turns a year of a League of Legends player's matches into statistics, a playstyle analysis and an AI-written season recap.

- **Real match data:** about **200 unique players analysed in one month**.
- **Backend:** loads **1,000+ matches per player** from a rate-limited API, then fetches only new ones on later visits.
- **Team of three:** I led the project and built the backend and the AI recap.

📂 **GitHub:** https://github.com/JihanChowdhury334/League-Insights-AI

### Front Row, Event Ticketing Platform

> **Formerly my Library Platform.** It began as a library lending app in October 2025, and I redesigned it as event ticketing in December 2026.

Tickets for events with limited seats, with search, a waitlist and separate attendee, organizer and admin roles.

- **No double-booking:** when 20 people race for the last seat, **exactly one gets it**.
- **Faster search:** median time fell from **11.1 to 2.5 ms** on 5,000 sample events.

🌐 **Live:** https://nextjs-university-library-ten.vercel.app<br/>
📂 **GitHub:** https://github.com/JihanChowdhury334/front-row-ticketing

### SpinCheck

Checks the numbers in NVIDIA's written earnings commentary against what it filed with the SEC, and flags any that disagree.

- **Catches errors:** found **204 of 214 planted errors** on 4 quarters set aside for testing, with no false alarms on 158 real claims.

📂 **GitHub:** https://github.com/JihanChowdhury334/earnings-call-checker

### E-Commerce DBMS

A database course project: an **11-table** Oracle schema, a PHP interface to add, edit, search and delete records, and shell scripts that build and fill the database.

📂 **GitHub:** https://github.com/JihanChowdhury334/E-Commerce-DBMS

</details>
