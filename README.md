# store-platform

The clusters and shared tooling that services run on. `clusters/` holds one file
per environment. Only dev exists so far; QA, production and Terraform come later.

    kind create cluster --config clusters/dev.yaml
