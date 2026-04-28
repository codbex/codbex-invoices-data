# <img src="https://www.codbex.com/icon.svg" width="32" style="vertical-align: middle;"> codbex-invoices-data

## 📖 Table of Contents
* [📦 Data](#-data)
* [🐳 Local Development with Docker](#-local-development-with-docker)

## 📦 Data 

* [Purchase Invoice Type](https://github.com/codbex/codbex-invoices-data/tree/main/codbex-invoices-data/purchase-invoice-type)
* [Purchase Invoice Status](https://github.com/codbex/codbex-invoices-data/tree/main/codbex-invoices-data/purchase-invoice-status)
* [Sales Invoice Type](https://github.com/codbex/codbex-invoices-data/tree/main/codbex-invoices-data/sales-invoice-type)
* [Sales Invoice Status](https://github.com/codbex/codbex-invoices-data/tree/main/codbex-invoices-data/sales-invoice-status) 

## 🐳 Local Development with Docker

When running this project inside the codbex Atlas Docker image, you must provide authentication for installing dependencies from GitHub Packages.
1. Create a GitHub Personal Access Token (PAT) with `read:packages` scope.
2. Pass `NPM_TOKEN` to the Docker container:

    ```
    docker run \
    -e NPM_TOKEN=<your_github_token> \
    --rm -p 80:80 \
    ghcr.io/codbex/codbex-atlas:latest
    ```

⚠️ **Notes**
- The `NPM_TOKEN` must be available at container runtime.
- This is required even for public packages hosted on GitHub Packages.
- Never bake the token into the Docker image or commit it to source control.
