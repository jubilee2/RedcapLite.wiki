Welcome to the RedCapLite getting started guide! This page provides a step-by-step guide to installing, setting up, and using RedCapLite.

## Installation instructions
To install RedCapLite, follow these steps:
Install using pip: RedCapLite can be installed using pip, the Python package manager. To install, run the following command:

```bash
pip install redcaplite
```

Install from source: Alternatively, you can install RedCapLite from source by cloning the GitHub repository and running the following command:

```bash
pip install .
```

## Example usage and tutorials

Here are some examples and tutorials to help you get started with RedCapLite:

Exporting data: To export data to a REDCap database, use the redcaplite.export_data() function:
```
import redcaplite

redcap_db = redcaplite.RedcapClient('https://redcap.example.com/api/', 'your_token')
redcap_db.export_records()
```
