# Document Tracker - Issuu Analytics

A comprehensive Python application for analyzing Issuu document viewing behavior and user engagement patterns. This project provides both GUI and CLI interfaces for performing various analytics tasks on document metadata and user interaction data.

## Features

- **Multiple Analytics Tasks**: Perform 7 different analysis tasks on document viewing data
  - Task 2a, 2b, 3a, 3b, 4, 5d, 6
  - Identify avid readers (top 10 users by reading time)
  - View analytics by country
  - View analytics by browser
  - Find "also liked" relationships
  - Generate visualizations (histograms and graphs)

- **Dual Interface**:
  - **GUI Application** (main.py): User-friendly graphical interface for interactive analysis
  - **CLI Application** (CLI.py): Command-line interface for batch processing and automation

- **Data Visualization**: Generate histograms and network graphs for data insights

- **Flexible Data Input**: Load data from JSON files or provide file paths through the interface

## Usage

### GUI Mode

Run the graphical interface:

```bash
python main.py
```

The GUI provides:
- Input fields for Document UUID and User UUID
- Task selection dropdown (2a, 2b, 3a, 3b, 4, 5d, 6)
- File browser for loading JSON data
- Output display area for results

### CLI Mode

Run from command line with arguments:

```bash
python CLI.py -d <document_uuid> -u <user_uuid> -t <task_id> -f <json_file>
```

**Arguments:**
- `-d, --doc_uuid`: Document UUID to analyze
- `-u, --user_uuid`: Visitor/User UUID to analyze
- `-t, --task_id`: Task ID (2a, 2b, 3a, 3b, 4, 5d, 6, 7)
- `-f, --file_name`: Path to JSON data file

## Tasks Overview

- **2a, 2b**: Analysis by specific users/documents
- **3a, 3b**: Geographic and device-based analysis
- **4**: User engagement metrics
- **5d**: Related content discovery
- **6**: Advanced analytics and visualizations
