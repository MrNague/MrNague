# Pascal Nague

**Computer Science Student @ RPTU Kaiserslautern-Landau**  
**Aspiring AI Solutions Consultant | Generative AI · Machine Learning · Intelligent Systems**

*Bridging AI Technology and Business Value.*

I am a Computer Science student at **RPTU Kaiserslautern-Landau**, with a strong interest in **AI Consulting, Generative AI, and the practical application of intelligent systems**.

What motivates me most is understanding how artificial intelligence can solve real problems: identifying opportunities, exploring technological options, evaluating feasibility, and turning complex AI concepts into clear, actionable solutions.

My technical background spans **machine learning systems, data engineering, model evaluation, and AI application development**. Through academic and independent projects, I have gained hands-on experience with the capabilities, limitations, and engineering challenges of AI technologies.

My long-term goal is to work as an **AI Solutions Consultant**, combining technical understanding, solution design, analytical thinking, and communication to help organizations make informed decisions about AI.

**[Portfolio](https://portfolio.naguepc.de/)** · **[LinkedIn](https://www.linkedin.com/in/pascal-nague/)** · **[GitHub Projects](https://github.com/MrNague?tab=repositories)**

---

## 🎯 Professional Direction

### AI Consulting & Intelligent Solutions

I am particularly interested in the intersection of **artificial intelligence, business challenges, and technology strategy**.

My areas of interest include:

- **AI Use Case Discovery** — identifying business problems where AI could create measurable value
- **AI Solution Design** — exploring suitable technologies, architectures, and implementation approaches
- **Generative AI & LLMs** — understanding applications involving language models, document retrieval, and intelligent automation
- **AI Evaluation & Feasibility** — assessing performance, reliability, limitations, and practical constraints
- **AI Transformation** — exploring how organizations can integrate AI into existing processes
- **Technical Communication** — translating complex technological concepts into understandable recommendations

I believe successful AI adoption requires more than selecting a powerful model. It requires understanding the problem, evaluating alternatives, considering risks, and communicating realistic expectations.

**My guiding approach: Understand → Evaluate → Design → Validate → Communicate.**

---

## 🧪 Selected Technical Projects

My projects provide the technical foundation for my interest in AI Consulting.

They allow me to explore not only what AI technologies can do, but also **where they work, where they fail, and which trade-offs matter when considering practical applications**.

### ImmoLens — Real Estate Price Prediction Application

**Applied Machine Learning | AI Application Design | Active Development**

ImmoLens explores how machine learning can be integrated into an application for estimating residential property prices.

The project covers:

- Data preparation and feature engineering
- Random Forest regression and model evaluation
- Model artifact management and prediction workflows
- REST API development with FastAPI
- React-based user interface
- Input validation and automated testing
- Prediction history and model methodology features under development

**Important limitation:** The current system uses synthetic training data. Its results support engineering experimentation and application validation, not reliable real-world property valuation.

**What this project demonstrates**

The project provides practical experience with the components involved in an AI-enabled application, from data preparation and prediction to user interaction.

It also illustrates an important consulting consideration: **a working AI prototype is not automatically a validated business solution**.

**Technologies:** `Python` · `Scikit-learn` · `FastAPI` · `React` · `Pandas` · `pytest`

[View repository](https://github.com/MrNague/Immobilien-Vorhersage-projekt)

---

### Minimal Dependency Dataset Library for PyTorch

**Machine Learning Systems | Performance Evaluation | Completed Bachelor Project at DFKI**

Developed during my completed Bachelor Project at the **German Research Center for Artificial Intelligence (DFKI)**.

The project investigates a lightweight, Parquet-backed data-loading architecture for PyTorch training workflows.

My work included:

- Designing a Parquet-backed dataset implementation
- Developing concurrent data-loading and batching components
- Implementing performance measurements
- Conducting scalability experiments with 1–32 workers
- Comparing results against the standard PyTorch DataLoader
- Investigating bottlenecks and architectural trade-offs

The original benchmark reached approximately **3,245 samples/second with 16 workers** under the tested configuration.

To examine whether the results generalized, I subsequently conducted an independent validation experiment using a reproducible **10,000-image subset of Food-101**.

This experiment revealed an important limitation: the custom loader remained competitive at low worker counts, while PyTorch scaled more effectively under the new workload.

**What this project demonstrates**

This experience strengthened my ability to evaluate technologies through measurable evidence rather than assumptions.

A central lesson was that **a solution performing well in one environment may not be the best choice under different conditions**.

That principle is especially relevant when comparing AI technologies or recommending technical approaches.

**Technologies:** `Python` · `PyTorch` · `PyArrow` · `Parquet` · `Concurrency` · `Benchmarking` · `SLURM`

[Main repository](https://github.com/MrNague/minimal-dataset-pytorch) · [Food-101 validation](https://github.com/MrNague/food101-dataloader-benchmark)

---

### Speech & LLM Quality Lab

**AI Quality & Evaluation | Active Development**

An ongoing project focused on evaluating speech recognition systems and improving the reliability of AI evaluation workflows.

The project distinguishes three essential dimensions of AI quality:

**Data Quality**  
Are the input samples, reference data, and metadata trustworthy?

**Model Quality**  
What errors does the model produce, and how can those errors be measured?

**Software Quality**  
Can the evaluation workflow validate inputs, reproduce measurements, and generate reliable reports?

Implemented components include:

- Modular Python package and command-line interface
- Audio manifest and JSON Schema validation
- ASR pilot tooling
- Word Error Rate (WER) and Character Error Rate (CER) computation
- Automated tests and validation workflows
- Reporting utilities
- Reference-review and provenance workflows
- Local model preparation and hardware checks

A revised peer beta and additional evaluation features remain under development.

**What this project demonstrates**

The project explores a fundamental question in applied AI:

**How can we determine whether an AI system is reliable enough for its intended purpose?**

Understanding evaluation, data quality, and limitations is essential when assessing the suitability of AI solutions.

**Technologies:** `Python` · `ASR` · `pytest` · `JSON Schema` · `WER/CER` · `Data Validation` · `Model Evaluation`

[View repository](https://github.com/MrNague/speech-llm-quality-lab)

---

### YOLO Webcam Detection

**Computer Vision | AI Application Integration**

A modular real-time object detection application using a pretrained YOLOv8 model and OpenCV.

The application includes:

- Webcam capture and real-time processing
- YOLO inference integration
- Person detection and filtering
- Configurable alert conditions
- Automated screenshot capture
- FPS and runtime statistics
- Modular application components

**What this project demonstrates**

This project explores the difference between running an AI model and integrating that model into a usable application.

It provided practical experience with real-time inference, application behavior, and operational considerations.

**Technologies:** `Python` · `YOLOv8` · `OpenCV` · `Computer Vision`

[View repository](https://github.com/MrNague/yolo-webcam-detection)

---

## 🛠 Technical Foundation

My technical background helps me understand AI solutions beyond their user interfaces, including the data, models, infrastructure, and evaluation processes behind them.

| Area | Technologies & Practices |
|---|---|
| **Programming** | Python, JavaScript, SQL |
| **Machine Learning** | PyTorch, Scikit-learn, YOLOv8 |
| **Data & ML Systems** | Pandas, PyArrow, Parquet, Data Pipelines |
| **Backend & APIs** | FastAPI, REST APIs, Pydantic |
| **Frontend** | React, HTML, CSS, JavaScript |
| **AI Evaluation** | Model Metrics, WER/CER, Benchmarking, Data Validation |
| **Testing & Quality** | pytest, Automated Testing, JSON Schema |
| **Development Tools** | Git, GitHub, Docker, Linux, Windows |
| **Performance & Research** | Concurrency, Profiling, SLURM, Reproducible Experiments |

These technologies represent my technical foundation, not a claim of professional expertise in every area.

---

## 🎓 Academic Background

### B.Sc. Computer Science — RPTU Kaiserslautern-Landau

**Expected graduation: 2027**

My academic studies provide a foundation in computer science, algorithms, software systems, and intelligent technologies.

Current areas of study include:

- **Engineering with GenAI**
- **Algorithms and Data Structures**
- **Data Visualization**
- **Computational Geometry**
- **Secure Systems**

### Bachelor Project — DFKI

**Completed**

Developed and evaluated an experimental PyTorch data-loading architecture, including concurrency, performance benchmarks, and external validation.

### Bachelor Seminar — LLM-Based Document Retrieval

**Literature-Based Research**

*Survey of LLMs for Retrieval from Long, Multi-page Documents*

Studying and comparing research approaches to information retrieval from long documents, including the challenges of document representation, context length, retrieval strategies, and evaluation.

This seminar is a **literature survey**, not an implemented retrieval system.

### Technical Mentoring — JustCode-KL

Supporting student project development, collaborative engineering practices, and foundational programming skills.

---

## 💼 Career Direction & Opportunities

I am working toward a career in **AI Consulting and AI Solutions**, where I can combine my computer science background with my interests in problem-solving, solution design, and communication.

I am particularly interested in **Werkstudent opportunities** involving:

- AI Consulting and AI Solutions
- Generative AI and LLM Applications
- AI-Driven Digital Transformation
- AI Use Case Analysis and Feasibility Assessment
- Intelligent Automation and AI Prototyping
- AI Evaluation and Technology Assessment

I am especially motivated by environments where I can learn how organizations identify AI opportunities, evaluate technological alternatives, design solutions, and communicate recommendations to stakeholders.

My objective is to develop into a consultant who can **understand both the technology and the business problem it is intended to solve**.

---

## 🌐 Let's Connect

I welcome opportunities to exchange ideas about **AI applications, Generative AI, intelligent systems, and practical AI adoption**.

**[Explore my portfolio](https://portfolio.naguepc.de/)** · **[Connect on LinkedIn](https://www.linkedin.com/in/pascal-nague/)**

---

*Understand the problem. Evaluate the technology. Design the solution. Create meaningful value.*
