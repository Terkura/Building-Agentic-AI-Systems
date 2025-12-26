# Building Agentic Systems with Generative AI

Building Agentic AI Systems, published by Packt

Create intelligent, autonomous AI agents, that can reason, plan, adapt, and execute.

# Instructions to setup Environment

## Running the Notebooks

You can run the notebooks in this repository in two ways:

### Option 1: Google Colab

Each notebook can be opened directly in Google Colab by clicking on the "Open in Google Colab" badge in the notebook's header:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PacktPublishing/Building-Agentic-AI-Systems/blob/main/Chapter_02.ipynb)

This is the quickest way to get started as it requires no local setup.

### Option 2: Local Setup

You can run the notebooks locally using either a traditional Python virtual environment or Docker. Choose the method that best suits your needs.

#### Option 2.1: Local Jupyter Server with Virtual Environment

To run the notebooks locally with a Python virtual environment, follow these steps:

1. **Clone the repository**
   ```bash
   git clone https://github.com/PacktPublishing/Building-Agentic-AI-Systems.git agentic-systems
   cd agentic-systems
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

5. **Navigate to the chapter directories** in the Jupyter interface and select the notebook you want to run.

**Note:** Some notebooks may require additional dependencies or environment variables. Check the notebook header for specific requirements.

#### Option 2.2: Local Jupyter Server with Docker (Recommended)

This option uses Docker and Poetry for dependency management, providing a consistent environment across all platforms. **All dependencies are pre-installed**, so you won't need to run installation cells (`!pip install`) in the notebooks.

**Prerequisites:**
- Docker and Docker Compose installed on your system
- Git (to clone the repository)

**Setup Steps:**

1. **Clone the repository**
   ```bash
   git clone https://github.com/PacktPublishing/Building-Agentic-AI-Systems.git agentic-systems
   cd agentic-systems
   ```

2. **Build and start the Docker container**
   ```bash
   docker-compose up -d
   ```
   
   This command will:
   - Build a Docker image with Python 3.11
   - Install all dependencies using Poetry
   - Start Jupyter Lab on port 8888

3. **Access Jupyter Lab**
   
   Open your browser and navigate to:
   ```
   http://localhost:8888/lab
   ```
   
   No password or token is required (configured for development).

4. **Working with notebooks**
   
   All notebooks are available in their respective chapter directories. Any changes you make are automatically saved to your local filesystem.

**Useful Docker Commands:**

```bash
# View Jupyter logs
docker-compose logs -f jupyter

# Stop Jupyter
docker-compose down

# Restart Jupyter
docker-compose restart

# Rebuild the image (after updating dependencies)
docker-compose build
```

**Advantages of Docker Setup:**
- Consistent environment across all platforms (macOS, Linux, Windows)
- All dependencies pre-installed via Poetry
- No need to run `!pip install` cells in notebooks
- Isolated environment that doesn't affect your system Python
- Easy to reset or rebuild if needed
- Includes all frameworks: OpenAI, CrewAI, LangChain, LangGraph, AutoGen, PyTorch, etc.

**Managing Dependencies:**

Dependencies are managed with Poetry via `pyproject.toml`. To add new packages:

```bash
# Enter the running container
docker-compose exec jupyter bash

# Add a new package
poetry add package-name

# Exit the container
exit

# Rebuild to persist changes
docker-compose build
```


**Note:** Some notebooks in Chapter 7 use `langmem` which is installed from GitHub. If you encounter issues, you can install it manually in the container with `poetry add git+https://github.com/langchain-ai/langmem.git`.
