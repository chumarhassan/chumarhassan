<a name="start"></a>

<p align="center">
  <a href="#user-content-testing-and-devops">
    <picture>
      <source media="(max-width: 640px)" srcset="./assets/profile-mobile.svg" />
      <img src="./assets/profile.svg" width="100%" alt="Umar Hassan · Full-stack developer · Test automation and DevOps. Explore my pipeline." />
    </picture>
  </a>
</p>

<p align="center">
  <strong><a href="#user-content-projects">Projects</a> &nbsp;·&nbsp; <a href="#user-content-testing-and-devops">Testing &amp; DevOps</a> &nbsp;·&nbsp; <a href="#user-content-client-work">Client work</a> &nbsp;·&nbsp; <a href="#user-content-toolkit">Toolkit</a> &nbsp;·&nbsp; <a href="#user-content-activity">Activity</a> &nbsp;·&nbsp; <a href="#user-content-contact">Contact</a></strong>
</p>

I build web and mobile apps, test them at the API and browser level, and automate releases with Docker and Jenkins. Right now I’m working on [**AgileMate**](https://github.com/chumarhassan/AgileMate), a Scrum assistant that turns daily updates into a summary of progress and blockers.

<p align="center">
  <a href="https://linkedin.com/in/umar-hassan-ba35b2305"><img src="./assets/linkedin.svg" height="25" alt="LinkedIn" /></a>
  <a href="https://instagram.com/chaudhary_umar_hassan_"><img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=&color=E4405F&logoColor=white&style=for-the-badge" height="25" alt="Instagram" /></a>
  <a href="mailto:chumarhassan999@gmail.com"><img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&style=for-the-badge" height="25" alt="Gmail" /></a>
  <a href="https://github.com/chumarhassan"><img src="https://img.shields.io/static/v1?message=GitHub&logo=github&label=&color=181717&logoColor=white&style=for-the-badge" height="25" alt="GitHub" /></a>
</p>

## Projects

<table>
  <tr>
    <td width="46%" align="center">
      <a href="https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/docs/call-module.png"><img src="https://raw.githubusercontent.com/chumarhassan/restaurant-voice-ordering-system/main/docs/call-module.png" width="100%" alt="Enlarge the restaurant voice ordering screen" /></a>
    </td>
    <td width="54%" valign="middle">
      <strong><a href="https://github.com/chumarhassan/restaurant-voice-ordering-system">Restaurant Voice Ordering System ↗</a></strong>
      <p>Order by voice or chat, confirm the details, and follow the order on the kitchen dashboard.</p>
      <sub>React · Node.js · ElevenLabs · GitHub Models</sub>
      <p><a href="https://github.com/chumarhassan/restaurant-voice-ordering-system#demo-flow">Try the local demo</a> &nbsp;·&nbsp; <a href="https://github.com/chumarhassan/restaurant-voice-ordering-system#api-overview">Explore the API</a></p>
    </td>
  </tr>
</table>

<details>
<summary><strong>Voice ordering</strong> &nbsp;·&nbsp; How does a spoken order reach the kitchen?</summary>

1. The [voice hook](https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/frontend/src/hooks/useVoice.js#L50-L74) turns speech into text. The [assistant](https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/backend/services/aiService.js) asks for missing details.
2. After confirmation, the [order service](https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/backend/services/orderService.js#L30-L64) records the order.
3. Staff use the [kitchen dashboard](https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/frontend/src/pages/AdminPage.jsx#L82-L154) to move it from pending to preparing, ready, and completed.

</details>

<details>
<summary><strong>AgileMate</strong> &nbsp;·&nbsp; How do daily updates become a standup summary?</summary>

Team members enter yesterday’s work, today’s plan, and blockers in a [React form](https://github.com/chumarhassan/AgileMate/blob/master/frontend/src/components/DailyStandupForm.jsx). The [Node.js endpoint](https://github.com/chumarhassan/AgileMate/blob/master/backend/server.js#L161-L209) reads that project’s updates from Firestore and asks GitHub Models to summarize them. The [summary view](https://github.com/chumarhassan/AgileMate/blob/master/frontend/src/components/DailyStandupSummary.jsx) lets the team pick a date.

[Explore AgileMate →](https://github.com/chumarhassan/AgileMate)

</details>

<details>
<summary><strong>FinanceFlow AI</strong> &nbsp;·&nbsp; Who decides where a transaction belongs?</summary>

A manual category takes priority in the [Flutter app](https://github.com/chumarhassan/Finance_Flow_Ai/blob/main/lib/providers/transaction_provider.dart#L91-L116). When the field is blank, the [Dart service](https://github.com/chumarhassan/Finance_Flow_Ai/blob/main/lib/services/ai_service.dart#L81-L119) asks Groq to pick from a fixed list. If it can’t match the answer, it uses `Other`.

[Explore the Firebase app](https://github.com/chumarhassan/Finance_Flow_Ai) · [See spending analysis](https://github.com/chumarhassan/Finance_Flow_Ai/blob/main/lib/services/ai_service.dart#L123) · [See the chatbot](https://github.com/chumarhassan/Finance_Flow_Ai/blob/main/lib/services/ai_service.dart#L371)

</details>

<details>
<summary><strong>Five more apps</strong> &nbsp;·&nbsp; Agriculture, machine learning, food, travel and healthcare</summary>

| Project | What you can do |
| --- | --- |
| [Smart Agriculture Market Tracker](https://github.com/chumarhassan/Web_Agriculture_Sector_Solution) | Compare crop prices, check weather forecasts, get farming advice and join a farmer forum. Built with React, Node.js and MongoDB. |
| [AI Income Predictor](https://github.com/chumarhassan/Ai-Income-Predictor) | Explore income classifications in a Python desktop app built with scikit-learn and Tkinter. |
| [FeastFleet](https://github.com/chumarhassan/FeastFleet) | Browse food, add items to a cart and check out. Team project using React, Express, MongoDB and JWT. |
| **SkyVoyager** | Explore flights and book tickets with live flight data, 3D and AR views, and Stripe payments. Built with React, Node.js and MongoDB. |
| [HospitaliaCare](https://github.com/chumarhassan/HospitaliaCare-Hospital-Appointment-Management-System) | Manage appointments with role-based access in a MERN app built with Material UI. |

</details>

<details>
<summary><strong>Academic and team projects</strong> &nbsp;·&nbsp; Five projects from COMSATS and coursework</summary>

- [COMSATS LMS](https://github.com/chumarhassan/CUI-ISB-SP23-BSE-6) — a MERN learning platform built with my software engineering class.
- [Bank Management System](https://github.com/chumarhassan/Bank-Management-System) — Java ATM simulator with PIN lockout and file storage.
- [SpendWise Sentinel](https://github.com/chumarhassan/Oop-DataBase-Project-Expense-Tracker-) — Java Swing expense tracker with MySQL, JDBC and category reports.
- [Savior of Princess](https://github.com/chumarhassan/Console-Based-RPG-A-DSA-Project-) — a C++ console RPG with combat, puzzles and linked-list level progression.
- [Customer Order Management System](https://github.com/chumarhassan/CLI-Based-Order-Management-System-using-Python-and-sqlite-database) — a Python and SQLite command-line app with pandas CSV reports.

</details>

## Testing and DevOps

In my [**Student DevOps App**](https://github.com/chumarhassan/student-devops-app), Jenkins checks the API before deployment and runs browser tests against the deployed container. Follow the pipeline through the actual files.

**[Express API](https://github.com/chumarhassan/student-devops-app/blob/main/app.js)** → **[Jest & Supertest](https://github.com/chumarhassan/student-devops-app/blob/main/tests/app.test.js)** → **[Docker](https://github.com/chumarhassan/student-devops-app/blob/main/Dockerfile)** → **[Selenium](https://github.com/chumarhassan/student-devops-app/blob/main/selenium/selenium.runner.js)** &nbsp; · &nbsp; [View Jenkinsfile ↗](https://github.com/chumarhassan/student-devops-app/blob/main/Jenkinsfile)

### What happens when the database pod restarts?

You post a message on my [Kubernetes Message Board](https://github.com/chumarhassan/kubernetes-message-board). Kubernetes replaces the MongoDB pod while its storage stays intact. **Pick an answer to check it.**

<details>
<summary>A &nbsp;·&nbsp; The message disappears with the old pod.</summary>

That would happen with storage tied to the pod. Here the [MongoDB deployment](https://github.com/chumarhassan/kubernetes-message-board/blob/main/k8s/mongo-deployment.yaml#L22-L35) mounts a separate volume at `/data/db`.

</details>

<details>
<summary>B &nbsp;·&nbsp; The replacement pod reads the same message.</summary>

**Correct.** The new pod mounts the same [persistent volume claim](https://github.com/chumarhassan/kubernetes-message-board/blob/main/k8s/mongo-pvc.yaml). MongoDB can read the saved message once it starts up.

</details>

<details>
<summary>C &nbsp;·&nbsp; The autoscaler restores the message from a backup.</summary>

The [autoscaler](https://github.com/chumarhassan/kubernetes-message-board/blob/main/k8s/web-hpa.yaml) adjusts the number of web pods from 1 to 7 based on memory use. The database volume holds the messages.

</details>

<details>
<summary><strong>More automation projects</strong> &nbsp;·&nbsp; Browser tests, visual regression and Jenkins jobs</summary>

- [IMDb Selenium suite](https://github.com/chumarhassan/IMDb-Selenium-Testing) — 15 Python tests covering search, movie details, rankings, actor navigation and advanced filters.
- [DEV.to Cypress framework](https://github.com/chumarhassan/dev.to-Cypress-Automation) — [mock API responses](https://github.com/chumarhassan/dev.to-Cypress-Automation/blob/main/cypress/e2e/04_api.cy.js), [compare screenshots](https://github.com/chumarhassan/dev.to-Cypress-Automation/blob/main/cypress/e2e/05_visual.cy.js), run CSV-driven tests and review Allure reports.
- [Declarative Jenkins pipeline](https://github.com/chumarhassan/jenkins-pipeline) — build, test and deploy a Python project.
- [Jenkins freestyle job](https://github.com/chumarhassan/jenkins-freestylepipeline) — check out code from Git, archive artifacts and publish test reports.

</details>

## Client work

Select a screenshot to visit the site, or [browse the frontend code](https://github.com/chumarhassan/frontend-portfolio-projects).

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://scoopieandco.com/"><img src="https://raw.githubusercontent.com/chumarhassan/frontend-portfolio-projects/main/screenshots/scoopieandco.png" width="100%" alt="Scoopie &amp; Co homepage" /></a><br>
      <a href="https://scoopieandco.com/"><strong>Scoopie &amp; Co ↗</strong></a><br>
      <sub>Cake menus, gift boxes and custom orders</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://okaab.nl/"><img src="https://raw.githubusercontent.com/chumarhassan/frontend-portfolio-projects/main/screenshots/okaab.png" width="100%" alt="OKAAB homepage" /></a><br>
      <a href="https://okaab.nl/"><strong>OKAAB ↗</strong></a><br>
      <sub>Bilingual site with GSAP animations</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://friendscleaning.nl/"><img src="https://raw.githubusercontent.com/chumarhassan/frontend-portfolio-projects/main/screenshots/friendscleaning.png" width="100%" alt="FriendsCleaning homepage" /></a><br>
      <a href="https://friendscleaning.nl/"><strong>FriendsCleaning ↗</strong></a><br>
      <sub>Service pages, portfolio and WhatsApp booking enquiries</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://nabservices.nl/"><img src="https://raw.githubusercontent.com/chumarhassan/frontend-portfolio-projects/main/screenshots/nabservices.png" width="100%" alt="NAB Services homepage" /></a><br>
      <a href="https://nabservices.nl/"><strong>NAB Services ↗</strong></a><br>
      <sub>A second brand built on the same cleaning site layout</sub>
    </td>
  </tr>
</table>

## Toolkit

Choose an icon to see where I’ve used that tool.

<p align="center">
  <a href="https://github.com/chumarhassan/AgileMate/blob/master/frontend/src/components/DailyStandupForm.jsx" title="React · Daily standup form"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/React-Dark.svg" width="48" height="48" alt="React" /></a>
  <a href="https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/backend/services/orderService.js" title="JavaScript · Order service"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/JavaScript.svg" width="48" height="48" alt="JavaScript" /></a>
  <a href="https://github.com/chumarhassan/frontend-portfolio-projects/blob/main/friends_cleaning_up/index.html" title="HTML · FriendsCleaning"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/HTML.svg" width="48" height="48" alt="HTML" /></a>
  <a href="https://github.com/chumarhassan/frontend-portfolio-projects" title="CSS · Client websites"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/CSS.svg" width="48" height="48" alt="CSS" /></a>
  <a href="https://github.com/chumarhassan/restaurant-voice-ordering-system/blob/main/frontend/src/pages/CallPage.jsx" title="Tailwind CSS · Phone interface"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/TailwindCSS-Dark.svg" width="48" height="48" alt="Tailwind CSS" /></a>
  <a href="https://github.com/chumarhassan/AgileMate/blob/master/backend/server.js#L161-L209" title="Node.js · Standup summaries"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/NodeJS-Dark.svg" width="48" height="48" alt="Node.js" /></a>
  <a href="https://github.com/chumarhassan/student-devops-app/blob/main/app.js" title="Express · Student API"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/ExpressJS-Dark.svg" width="48" height="48" alt="Express" /></a>
  <a href="https://github.com/chumarhassan/kubernetes-message-board/blob/main/k8s/mongo-deployment.yaml" title="MongoDB · Database deployment"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/MongoDB.svg" width="48" height="48" alt="MongoDB" /></a>
  <a href="https://github.com/chumarhassan/Finance_Flow_Ai" title="Flutter · FinanceFlow AI"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Flutter-Dark.svg" width="48" height="48" alt="Flutter" /></a>
  <a href="https://github.com/chumarhassan/Finance_Flow_Ai/blob/main/lib/services/ai_service.dart#L81-L119" title="Dart · Transaction categories"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Dart-Dark.svg" width="48" height="48" alt="Dart" /></a>
  <a href="https://github.com/chumarhassan/AgileMate/blob/master/backend/server.js#L129-L158" title="Firebase · Standup updates"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Firebase-Dark.svg" width="48" height="48" alt="Firebase" /></a>
  <a href="https://github.com/chumarhassan/Ai-Income-Predictor" title="Python · Income predictor"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Python-Dark.svg" width="48" height="48" alt="Python" /></a>
  <br>
  <a href="https://github.com/chumarhassan/Bank-Management-System" title="Java · Bank management"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Java-Dark.svg" width="48" height="48" alt="Java" /></a>
  <a href="https://github.com/chumarhassan/Console-Based-RPG-A-DSA-Project-" title="C++ · Console RPG"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/CPP.svg" width="48" height="48" alt="C++" /></a>
  <a href="https://github.com/chumarhassan/Oop-DataBase-Project-Expense-Tracker-" title="MySQL · Expense tracker"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/MySQL-Dark.svg" width="48" height="48" alt="MySQL" /></a>
  <a href="https://github.com/chumarhassan/student-devops-app/blob/main/selenium/selenium.runner.js" title="Selenium · Browser checks"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Selenium.svg" width="48" height="48" alt="Selenium" /></a>
  <a href="https://github.com/chumarhassan/dev.to-Cypress-Automation/blob/main/cypress/e2e/05_visual.cy.js" title="Cypress · Visual tests"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Cypress-Light.svg" width="48" height="48" alt="Cypress" /></a>
  <a href="https://github.com/chumarhassan/student-devops-app/blob/main/tests/app.test.js" title="Jest · API tests"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Jest.svg" width="48" height="48" alt="Jest" /></a>
  <a href="https://github.com/chumarhassan/chumarhassan/commits/main/" title="Git · Profile changes"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Git.svg" width="48" height="48" alt="Git" /></a>
  <a href="https://github.com/chumarhassan?tab=repositories" title="GitHub · Public repositories"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Github-Dark.svg" width="48" height="48" alt="GitHub" /></a>
  <a href="https://github.com/chumarhassan/chumarhassan/blob/main/.github/workflows/snake.yml" title="GitHub Actions · Contribution snake"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/GithubActions-Dark.svg" width="48" height="48" alt="GitHub Actions" /></a>
  <a href="https://github.com/chumarhassan/student-devops-app/blob/main/Dockerfile" title="Docker · Container image"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Docker.svg" width="48" height="48" alt="Docker" /></a>
  <a href="https://github.com/chumarhassan/student-devops-app/blob/main/Jenkinsfile" title="Jenkins · Delivery pipeline"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Jenkins-Dark.svg" width="48" height="48" alt="Jenkins" /></a>
  <a href="https://github.com/chumarhassan/kubernetes-message-board/blob/main/k8s/web-hpa.yaml" title="Kubernetes · Autoscaling"><img src="https://raw.githubusercontent.com/tandpfun/skill-icons/7f7e691e71aec64e8354bf697835e009d1ad80f8/icons/Kubernetes.svg" width="48" height="48" alt="Kubernetes" /></a>
</p>

<details>
<summary>More tools and integrations</summary>

- **Design and development** · Next.js, Bootstrap, Figma, VS Code and Postman
- **Deployment** · Vercel and Render
- **AI integrations** · OpenAI, GitHub Models, Groq and ElevenLabs

[Icon credits](https://github.com/tandpfun/skill-icons)

</details>

## Activity

<p align="center">
  <a href="https://github.com/chumarhassan#js-contribution-activity-description"><img src="https://github-readme-stats-fast.vercel.app/api/streak?username=chumarhassan&theme=radical&disable_animations=true" width="495" alt="Umar Hassan’s GitHub streaks and total contributions. View the contribution calendar." /></a>
</p>

<p align="center">
  <a href="https://github.com/chumarhassan?achievement=pull-shark&tab=achievements"><img src="https://github.githubassets.com/assets/pull-shark-default-498c279a747d.png" height="60" alt="Pull Shark" /></a>
  <a href="https://github.com/chumarhassan?achievement=quickdraw&tab=achievements"><img src="https://github.githubassets.com/assets/quickdraw-default--medium-0bdca502f5b4.png" height="60" alt="Quickdraw" /></a>
  <a href="https://github.com/chumarhassan?achievement=yolo&tab=achievements"><img src="https://github.githubassets.com/assets/yolo-default-be0bbff04951.png" height="60" alt="YOLO" /></a>
</p>

<p align="center">
  <a href="https://github.com/chumarhassan#js-contribution-activity-description"><img src="https://github-readme-activity-graph.vercel.app/graph?username=chumarhassan&bg_color=141321&color=ffffff&line=79ff97&point=ffffff&area=true&hide_border=true" width="100%" alt="GitHub Activity Graph" /></a>
</p>

<p align="center">
  <a href="https://github.com/chumarhassan/chumarhassan/actions/workflows/snake.yml">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/chumarhassan/chumarhassan/output/github-contribution-grid-snake-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/chumarhassan/chumarhassan/output/github-contribution-grid-snake.svg" />
      <img alt="github contribution snake" src="https://raw.githubusercontent.com/chumarhassan/chumarhassan/output/github-contribution-grid-snake.svg" />
    </picture>
  </a>
  <br>
  <sub><a href="https://github.com/chumarhassan/chumarhassan/blob/main/.github/workflows/snake.yml">How the snake is generated</a> &nbsp; · &nbsp; <a href="https://github.com/chumarhassan/chumarhassan/actions/workflows/snake.yml">Latest runs</a></sub>
</p>

## Contact

I’m open to collaborating on full-stack apps, test automation and DevOps. [Email me](mailto:chumarhassan999@gmail.com) or [connect on LinkedIn](https://linkedin.com/in/umar-hassan-ba35b2305).

<p align="center">
  <a href="#user-content-start">↑ Back to top</a> &nbsp; · &nbsp; <a href="https://github.com/chumarhassan?tab=repositories">All repositories ↗</a>
</p>
