# n8n Workflows Repository

This repository is used to store and version control n8n workflows.

## Directory Structure

- `workflows/`: Contains the exported JSON files of the workflows.

## Usage

### Saving a Workflow
1. In your n8n editor, open the workflow you want to save.
2. Click on the **Menu** (top right corner) or the **Workflow** menu.
3. Select **Export** -> **Download**.
4. Save the JSON file into the `workflows/` directory of this repository.
5. Rename the file to something descriptive if needed (e.g., `my-automation-flow.json`).

### Importing a Workflow
1. In the n8n editor, create a new workflow or open an existing one.
2. Click on the **Menu** -> **Import** -> **Import from File**.
3. Select the desired JSON file from the `workflows/` directory.

## ⚠️ Security Warning

**DO NOT commit credentials or secrets to this repository.**

- n8n workflows often contain references to credentials (by ID), which is safe.
- However, avoid hardcoding API keys, passwords, or tokens directly in the nodes (e.g., in HTTP Request nodes or Function nodes). Use n8n Credentials or environment variables instead.

