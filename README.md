# Pascal Nague

**Applied AI Engineering: LLM Evaluation, RAG and Benchmarking**  
Computer Science student at RPTU Kaiserslautern-Landau

I build AI systems and measure whether they work. My work connects technical implementation, evaluation and AI use-case assessment: understand the problem before choosing a model, develop a practical prototype, measure its performance and document its limitations.

My technical foundation comes from machine learning, data engineering, software development and reproducible experimentation. I bring these disciplines together to explore reliable AI applications.

[Portfolio](https://portfolio.naguepc.de/) · [LinkedIn](https://www.linkedin.com/in/pascal-nague/) · [Repositories](https://github.com/MrNague?tab=repositories)

## Areas of focus

- **Generative AI & Evaluation:** LLM evaluation, speech recognition quality, test design, error analysis and AI-assisted development.
- **Retrieval & Document Question Answering:** evidence retrieval from long documents, comparison of retrieval strategies on quality and cost.
- **AI Engineering:** application prototyping, APIs, data pipelines, automation and model integration.
- **AI System Performance:** benchmarking, profiling, reproducibility and workload-dependent validation.
- **AI Use-Case Assessment:** problem framing, feasibility analysis and technical decision-making.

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

### JobRadar

**Retrieval & RAG Engineering · Prototype**

JobRadar helps students find working-student jobs. It checks whether a posting is still open, ranks postings against a profile and answers questions with the passages it used.

- Keyword, character n-gram and dense retrieval, combined with rank fusion
- Extractive answers with sources, or a prompt for a language model
- Retrieval evaluation with hit@k and MRR
- No application is sent without explicit confirmation

The test sets are small: 15 queries over 8 made-up postings. They show how the methods behave, not how well they work on real postings.

`Python` · `RAG` · `Hybrid search` · `FastAPI` · `pytest`

[Project code](https://github.com/MrNague/jobradar)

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

**Full-Stack & ML Engineering · Completed team project**

ImmoLens shows a reference price for apartments in Berlin. It multiplies the floor area by the official average price per square metre (€5,511 in 2025) and shows the source next to the result.

The first version used a machine-learning model trained on synthetic data. I took it off the valuation page because I found no open German dataset with enough detail on individual sales. **An official average that people can check is more honest than a precise-looking estimate based on invented data.**

The model stays available as a separate demo, clearly marked as synthetic. On the 1,200 most recent synthetic listings, held out from training, its mean error is 11.3%, compared with 16.6% for a simple price-per-m² calculation. This says nothing about real prices.

I lead the project and work on data selection, the model and the backend. Teammates designed the frontend and worked on data protection and security.

`Python` · `scikit-learn` · `FastAPI` · `React` · `TypeScript` · `Docker` · `GitHub Actions`

[Project code](https://github.com/MrNague/ImmoLens) · [Live application](https://immolens.naguepc.de/) · [Case study](https://portfolio.naguepc.de/immolens.html)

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

I am looking for a **Werkstudent position in AI Engineering, Generative AI and LLM evaluation**, and I am open to technical collaborations in these areas.

I am particularly interested in work where model quality has to be measured and explained: designing and implementing prototypes, evaluating retrieval and generation, and communicating trade-offs between quality, speed and cost.

My goal is to contribute to AI solutions that address real needs and whose results can be measured, understood and explained.

[Portfolio](https://portfolio.naguepc.de/) · [Connect on LinkedIn](https://www.linkedin.com/in/pascal-nague/)
