
# Pascal Nague

**Computer Science student at RPTU Kaiserslautern-Landau**  
**Interested in AI consulting, generative AI and applied machine learning**

I study computer science at RPTU Kaiserslautern-Landau. Most of my experience so far comes from university and independent projects involving machine learning, data processing, APIs and software testing.

These projects have also shaped what I want to do next. I am interested in how organizations choose AI use cases, compare possible solutions and decide whether a prototype is ready for practical use. I would like to work in AI consulting, bringing technical understanding to discussions about requirements, feasibility and implementation.

[Portfolio](https://portfolio.naguepc.de/) · [LinkedIn](https://www.linkedin.com/in/pascal-nague/) · [Repositories](https://github.com/MrNague?tab=repositories)

## Projects

### Minimal Dependency Dataset Library for PyTorch

**Completed Bachelor Project at DFKI**

I developed a lightweight image data-loading library built around Parquet files and compared its performance with the standard PyTorch DataLoader.

The project involved concurrent loading and batching, throughput measurement, profiling and experiments with 1 to 32 workers. In the original benchmark, the custom implementation reached approximately **3,245 samples per second with 16 workers**, under the tested configuration.

I later ran another comparison using a 10,000-image subset of Food-101. The custom loader was competitive at low worker counts, but PyTorch scaled better on that workload. I kept both results because the second experiment changed the interpretation of the first: performance depended on the dataset and test conditions.

`Python` · `PyTorch` · `PyArrow` · `Parquet` · `Concurrency` · `SLURM`

[Project code](https://github.com/MrNague/minimal-dataset-pytorch) · [Food-101 benchmark](https://github.com/MrNague/food101-dataloader-benchmark)

### Speech & LLM Quality Lab

**Ongoing project**

I am developing tools to evaluate speech-recognition results and check the quality of the data used for evaluation. The work is organized around three practical questions: Are the references trustworthy? How should recognition errors be measured? Can the measurements be reproduced?

The current implementation includes:

- A Python package and command-line interface
- Audio manifests and JSON Schema validation
- ASR pilot tooling and WER/CER calculations
- Automated tests and reporting utilities
- Data provenance and reference-review workflows

A revised peer beta and further evaluation features are still under development.

`Python` · `ASR` · `pytest` · `JSON Schema` · `WER/CER`

[Project code](https://github.com/MrNague/speech-llm-quality-lab)

### ImmoLens

**Real estate price prediction prototype · Ongoing**

ImmoLens is an application for experimenting with residential property price estimation. It combines a Random Forest regression model, a FastAPI backend and a React frontend.

I have worked on data preparation, model evaluation, prediction endpoints, input validation and automated tests. Prediction history and explanations of the model's methodology are still being developed.

**The model currently uses synthetic training data.** Its predictions are useful for testing the application workflow, not for estimating actual property values.

`Python` · `Scikit-learn` · `FastAPI` · `React` · `Pandas` · `pytest`

[Project code](https://github.com/MrNague/Immobilien-Vorhersage-projekt)

### YOLO Webcam Detection

**Computer vision application**

A webcam application using YOLOv8 and OpenCV for real-time object detection. It includes person filtering, configurable alert conditions, screenshot capture and FPS statistics. I built it to test how webcam capture, model inference and alerts work together in a modular application.

`Python` · `YOLOv8` · `OpenCV`

[Project code](https://github.com/MrNague/yolo-webcam-detection)

## University and community

- **B.Sc. Computer Science, RPTU Kaiserslautern-Landau.** My coursework includes algorithms, machine learning, software systems and data visualization.
- **Bachelor seminar: Survey of LLMs for Retrieval from Long, Multi-page Documents.** I am reviewing research on document representation, retrieval methods and evaluation. This is a literature survey, not an implemented retrieval system.
- **JustCode-KL.** I mentor students working on programming fundamentals and early software projects.

## Technical background

- **Languages:** Python, JavaScript, SQL
- **ML and data:** PyTorch, Scikit-learn, Pandas, PyArrow, Parquet, YOLOv8
- **Applications:** FastAPI, REST APIs, Pydantic, React, HTML, CSS
- **Testing and tools:** pytest, JSON Schema, Git, GitHub, Docker, Linux
- **Methods:** model evaluation, benchmarking, profiling, data validation

## What I'm looking for

I am seeking a **Werkstudent position in AI consulting, AI solutions or AI-related digital transformation**. I am particularly interested in work that involves understanding a business problem, assessing an AI use case, developing a prototype or evaluating possible technical approaches.

My projects give me a technical starting point. I want to learn how that work connects to client requirements, trade-offs and decisions in a professional consulting environment.

You can find more about my work on my [portfolio](https://portfolio.naguepc.de/) or reach me through [LinkedIn](https://www.linkedin.com/in/pascal-nague/).
