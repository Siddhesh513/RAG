# Retrieval-Augmented Generation (RAG) Project

This project implements a Retrieval-Augmented Generation (RAG) pipeline. The system ingests data from various sources, processes it, creates vector embeddings, and stores them in a vector database. This allows for efficient retrieval of relevant information to be used in conjunction with a large language model (LLM) to generate informed responses.

## Project Structure

The project is organized into the following main components:

-   `DataIngestParsing/`: Contains notebooks and scripts for ingesting and parsing data from different file formats (PDF, DOCX, CSV, JSON) and databases.
-   `vectorembeddinganddb/`: Includes the logic for generating vector embeddings from the processed data.
-   `Vector_Stores/`: Manages the storage and retrieval of vector embeddings using ChromaDB.
-   `main.py`: The main script to orchestrate the entire RAG pipeline.
-   `requirements.txt`: A list of Python dependencies required for this project.

## RAG Pipeline

The RAG pipeline consists of the following key stages:

1.  **Data Ingestion and Parsing**: Data is collected from a variety of sources located in the `DataIngestParsing/data/` directory. The notebooks in `DataIngestParsing/` handle the parsing of these files into a clean format.

2.  **Vector Embedding**: The parsed data is then converted into numerical representations called vector embeddings. The `vectorembeddinganddb/embedding.ipynb` notebook is responsible for this process.

3.  **Vector Storage**: The generated embeddings are stored in a specialized vector database, ChromaDB, for efficient similarity search and retrieval. The `Vector_Stores/chromadb.ipynb` notebook manages the interaction with the vector store.

## How to Use

1.  **Install Dependencies**:
    Install the required Python packages using the `requirements.txt` file:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Run the Pipeline**:
    Execute the main script to run the entire RAG pipeline:
    ```bash
    python main.py
    ```

## Dependencies

The project's dependencies are listed in the `requirements.txt` file. These can be installed using pip.
