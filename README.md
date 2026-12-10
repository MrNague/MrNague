# Pascal Nague

**AI Consulting & Engineering with Generative AI**  
Computer Science student at RPTU Kaiserslautern-Landau

My work connects AI use-case assessment, technical implementation and evaluation. I am interested in understanding what an organization needs, identifying where AI can add value and building solutions that can be tested against clear requirements.

I approach generative AI with an engineering mindset: understand the problem before choosing a model, develop a practical prototype, measure its performance and document its limitations.

My technical foundation comes from machine learning, data engineering, software development and reproducible experimentation. I bring these disciplines together to explore reliable AI applications.

[Portfolio](https://portfolio.naguepc.de/) · [LinkedIn](https://www.linkedin.com/in/pascal-nague/) · [Repositories](https://github.com/MrNague?tab=repositories)

## Areas of focus

- **AI Consulting & Solution Design:** problem framing, use-case assessment, feasibility analysis and technical decision-making.
- **Generative AI & Evaluation:** LLM evaluation, speech recognition quality, test design, error analysis and AI-assisted development.
- **AI Engineering:** application prototyping, APIs, data pipelines, automation and model integration.
- **AI System Performance:** benchmarking, profiling, reproducibility and workload-dependent validation.

## Projects

### Speech & LLM Quality Lab

**AI Quality Engineering · Ongoing**

I am developing evaluation tools for speech and language AI, starting with French automatic speech recognition (ASR). The project addresses three practical questions: Are the references trustworthy? How should recognition errors be measured? Can the measurements be reproduced?

The current implementation includes:

- A Python package and command-line interface
- Audio manifests and JSON Schema validation
- ASR pilot tooling and WER/CER calculations
- Automated tests and reporting utilities
- Data provenance and reference-review workflows

A revised peer beta and further evaluation features, including LLM evaluation, are still under development.

`Python` · `ASR` · `pytest` · `JSON Schema` · `WER/CER`

[Project code](https://github.com/MrNague/speech-llm-quality-lab)

### Minimal Dependency Dataset Library for PyTorch

**AI Infrastructure & Performance Engineering · Completed Bachelor Project at DFKI**

I developed a lightweight image data-loading library built around Parquet files and compared its performance with the standard PyTorch DataLoader.

The project involved concurrent loading and batching, throughput measurement, profiling and experiments with 1 to 32 workers. In the original benchmark, the custom implementation reached approximately **3,245 samples per second with 16 workers**, under the tested configuration.

I later repeated the comparison on a 10,000-image subset of Food-101. The custom loader was competitive at low worker counts, while the standard PyTorch DataLoader scaled better on that workload. Both results are documented because engineering decisions must account for the dataset and test conditions, rather than a single benchmark.

`Python` · `PyTorch` · `PyArrow` · `Parquet` · `Concurrency` · `SLURM`

[Project code](https://github.com/MrNague/minimal-dataset-pytorch) · [Food-101 benchmark](https://github.com/MrNague/food101-dataloader-benchmark)

### LauternReach

**Data-driven Decision Support · Hackathon at 42 Kaiserslautern**

Our team developed an interactive mobility analysis tool that evaluates how many residents of Kaiserslautern can reach a bus departure on foot at different times of day.

The application combines public transport timetables, population data and OpenStreetMap walking paths to assess accessibility and explore improvements to bus service. It demonstrates how a practical question can be translated into measurable indicators and a decision-support application.

`Python` · `GeoPandas` · `GTFS` · `OpenStreetMap` · `Streamlit`

[Project code](https://github.com/MrNague/lauternreach) · [Live application](https://lauternreach.streamlit.app)

### ImmoLens

**End-to-End ML Engineering · Ongoing prototype**

ImmoLens is an application for experimenting with residential property price estimation. It combines a Random Forest regression model, a FastAPI backend and a React frontend.

My work covers data preparation, model evaluation, prediction endpoints, input validation and automated tests. Prediction history and explanations of the model's methodology are still being developed.

**The model currently uses synthetic training data.** Its predictions are intended to test the application workflow, not to estimate actual property values.

`Python` · `Scikit-learn` · `FastAPI` · `React` · `Pandas` · `pytest`

[Project code](https://github.com/MrNague/Immobilien-Vorhersage-projekt)

### YOLO Webcam Detection

**Computer Vision Engineering · Application prototype**

A modular webcam application using YOLOv8 and OpenCV for real-time object detection. It includes person filtering, configurable alert conditions, screenshot capture and FPS statistics.

The project explores how model inference, live data capture and application logic can be integrated into a functional AI system.

`Python` · `YOLOv8` · `OpenCV`

[Project code](https://github.com/MrNague/yolo-webcam-detection)

## University and community

- **B.Sc. Computer Science, RPTU Kaiserslautern-Landau.** Coursework includes algorithms, machine learning, software systems and data visualization.
- **Bachelor seminar: Survey of LLMs for Retrieval from Long, Multi-page Documents.** Literature research on document representation, retrieval methods and evaluation; not an implemented retrieval system.
- **University tutor, RPTU.** Tutorials in Logic and Semantics of Programming Languages, with an emphasis on formal reasoning and clear technical explanations.
- **JustCode-KL.** Technical mentoring, community coordination and support for students working on programming fundamentals and early software projects.

## Technical background

| Area | Technologies and methods |
| --- | --- |
| Generative AI & evaluation | LLM evaluation, ASR, WER/CER, test design, error analysis |
| Programming | Python, JavaScript, SQL |
| Machine learning & data | PyTorch, Scikit-learn, Pandas, PyArrow, Parquet, YOLOv8 |
| AI application engineering | FastAPI, REST APIs, Pydantic, React, HTML, CSS |
| Software quality & tools | pytest, JSON Schema, Git, GitHub, Docker, Linux |
| Performance & validation | Benchmarking, profiling, throughput measurement, data validation |

## Professional opportunities

I am open to **Werkstudent positions and technical collaborations in AI Consulting, AI Engineering, Generative AI and AI-related digital transformation**.

I am particularly interested in work that connects business requirements to technical decisions: assessing AI use cases, designing and implementing prototypes, evaluating model quality and communicating trade-offs.

My goal is to contribute to AI solutions that address real needs and whose results can be measured, understood and explained.

[Portfolio](https://portfolio.naguepc.de/) · [Connect on LinkedIn](https://www.linkedin.com/in/pascal-nague/)
