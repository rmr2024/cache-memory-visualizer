# Cache Memory Visualizer

An interactive learning tool for cache memory mapping techniques, as taught in Computer Organization and Architecture. It simulates a sequence of memory accesses against a configurable cache and shows, step by step, how each access is mapped, whether it hits or misses, and which block is replaced.

## Features

- **Three mapping techniques:** direct mapping, fully associative and set associative.
- **Two replacement policies:** first-in, first-out (FIFO) and least recently used (LRU).
- **Step-by-step simulation:** manual stepping or automatic playback at a configurable speed.
- **Live statistics:** hit and miss counts, hit ratio and miss ratio as the simulation runs.
- **Explanations:** the address-mapping formulas and the reasoning behind each step.
- **Example sequences:** built-in access sequences, or enter your own.

## Prerequisites

- Python 3.9 or later

## Getting started

```bash
git clone https://github.com/rmr2024/cache-memory-visualizer.git
cd cache-memory-visualizer
pip install -r requirements.txt
streamlit run app.py
```

Streamlit opens the application in a browser, by default at `http://localhost:8501`.

## Usage

1. Select a mapping technique in the sidebar.
2. Configure the cache size and the associated parameters.
3. Enter a memory access sequence or choose an example.
4. Select **Start** to begin the simulation.
5. Step through the accesses or let the simulation run automatically.
6. Review the hit and miss statistics.

## Deployment

The application can be deployed to [Streamlit Community Cloud](https://share.streamlit.io) by connecting this repository and selecting `app.py` as the entry point.

## Project structure

```
app.py              Streamlit application and cache simulator
requirements.txt    Python dependencies
backend/, frontend/ Code from the separate Cognitia AI project (see the cognitia-ai-app repository)
```
