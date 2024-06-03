# Knowledge Graph Masters (AMOS SS 2024) 

## Navigation

- [Features 🚀](#features-🚀)
- [Included Packages and Tools 🛠️](#included-packages-and-tools-🛠️)
- [Requirements 📋](#requirements-📋)
- [Getting Started 🏁](https://github.com/amosproj/amos2024ss05-knowledge-graph-extractor/wiki/Deploy-the-Application#getting-started)
- [Initial Setup ⚙️](#initial-setup-⚙️)
- [Shortcuts 🔑](#shortcuts-🔑)
- [Product Overview](#product-overview)
- [Uploading a PDF](#uploading-a-pdf)
- [Generating a Knowledge Graph](#generating-a-knowledge-graph)

## Features 🚀

- **Document upload (PDFs)**
- **Knowledge Graph Creation** from the uploaded document.
- **Graph Data** with nodes & edges for visualization.

## Included Packages and Tools 🛠️

- **Pytest**
- **Pytest Sugar**
- **FastAPI**

## Requirements 📋

- Docker & Docker Compose
- Python 3.11 or higher
- Make (optional for shortcuts)

## Getting Started 🏁

1. Clone the repository
2. Change directory into the project
3. Copy the `.env.example` file to `.env`

## Initial Setup ⚙️

- Create and activate a virtual environment
- Install development requirements
- Build the image and run the container

## Shortcuts 🔑

- Build and run the development environment: `make build-dev`
- Stop the development environment: `make stop-dev`
- Start components separately: `make frontend-build-dev` or `make backend-build-dev`
- Run backend tests: `make backend-tests`
- Show help: `make help`

## Product Overview

Visual tool to generate knowledge graphs from documents, showing core concepts and their relationships.

### Supported Document Formats

- PDF

## Uploading a PDF

- Drag and drop the document or click the "Browse" button to select the document from your computer.

## Generating a Knowledge Graph

- Click the “Generate Graph” button to create a knowledge graph from the uploaded document.
