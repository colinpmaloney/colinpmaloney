# 👋 Hi, I'm Colin Maloney

I'm an AI engineer who builds LLM apps and the data systems behind them, then tests them until I know where they break. I'm a Solution Analyst at Deloitte and an Anthropic Certified Claude Developer, and I graduated in computer science from Florida State in May 2026.

**[See my portfolio](https://resume-site-peach-eight.vercel.app)** · **[Message me on LinkedIn](https://www.linkedin.com/in/colinpmaloney)**

## 🚀 Projects you can try

### 📚 RAG from scratch
A question-answering app over 25 Wikipedia articles about AI, built without a RAG framework. Adding keyword search and reranking raised the share of test questions where search found the right facts from 91% to 98%. The app answered 51 of 56 correctly. It also declined all 11 questions it couldn't answer. An AI assistant graded the answers, and I haven't checked the grades by hand yet.

**[Open the live app](https://rag-visualization-gules.vercel.app/)** · [Code and write-up](https://github.com/colinpmaloney/RAG)
<br>`Python` `Embeddings` `BM25` `Cross-encoder reranking` `AWS Bedrock`

### 💬 ReceptaDesk
An AI receptionist designed for chiropractic clinics, which I built as a solo startup. When the front desk misses a call, it texts the caller back, answers their questions and books the visit. My safety tests caught it offering to book a test patient with chest pain, so I fixed the prompt and it then passed all 56 checks. Try to throw it off, but use made-up details.

**[Text the live demo](https://recepta-desk-website.vercel.app/chat)** · [Clinic dashboard](https://recepta-desk-website.vercel.app/demo/dashboard)
<br>`Gemini on Vertex AI` `Tool calling` `Next.js` `TypeScript` `Postgres` `AWS Lambda`

### 📉 Telco Churn
Which phone customers are about to leave? I compared logistic regression written by hand in NumPy, a neural network and XGBoost on about 7,000 customer records. XGBoost scored best (F1 of 0.66) and trained about 57 times faster than the neural network.

**[Try the model](https://telco-customer-churn-kappa.vercel.app/)** · [Code and results](https://github.com/colinpmaloney/Telco-Customer-Churn)
<br>`Python` `NumPy` `TensorFlow` `scikit-learn` `XGBoost`

## 💼 Experience

- **Deloitte**, Solution Analyst (Sep 2026 to present): I build Power Apps dashboards that show leaders the health of their projects, fed by Power Automate flows.
- **Recepta Desk**, Founder and Software Engineer (May to Aug 2026): I built and deployed the AI receptionist above on my own, with 1,000+ automated tests.
- **Scratch Odds**, Software Engineer Intern (Jan to Apr 2026): I used Claude to pull data from lottery images and PDFs. About 90% passed validation on the cheaper Haiku model, and the rest went to Sonnet.

## 🛠 More projects

- **Track Tracker** looks for rising songs before they chart, using Spotify and SoundCloud signals. Built with Airflow, AWS, PostgreSQL, FastAPI and Next.js. [Backend](https://github.com/colinpmaloney/Track-Tracker-Backend) · [Frontend](https://github.com/colinpmaloney/Track-Tracker-Frontend)
- **[House of Representatives Stock Tracker](https://github.com/colinpmaloney/HouseRep-Trades)** is a Python desktop app that pulls congressional stock trades from official filings into a searchable SQLite database.
- **Parallel Prisoner's Dilemma** is a grid simulation in Python that runs 7.8 times faster across 16 processes.

## 🧰 What I work with

- **AI and ML:** LLM agents, tool calling, RAG, hybrid search, reranking, embeddings, LLM evaluation, Amazon Bedrock, Anthropic API, Gemini (Vertex AI), TensorFlow/Keras, scikit-learn, NumPy, Pandas
- **Languages:** Python, TypeScript, JavaScript, SQL, C#
- **Cloud and DevOps:** AWS (Lambda, S3, RDS, EC2, App Runner), Docker, GitHub Actions, Claude Code
- **Frameworks and data:** FastAPI, Next.js, React, Node.js, PostgreSQL, Playwright, BeautifulSoup, ETL

## 🎓 Certifications and courses

- **Certifications:** Anthropic Certified Claude Developer (Foundations), Certified Claude Associate (Foundations)
- **Courses:** [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) (DeepLearning.AI and Stanford), AWS Cloud Practitioner Essentials
- **Learning now:** AI engineering

---

Away from the keyboard I produce music, climb and ski. I also earned my private pilot license in 2022. ✈️
