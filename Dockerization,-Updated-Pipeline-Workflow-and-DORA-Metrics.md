# Dockerization
This document outlines the process of Dockerizing our existing applications, setting up environment-specific configurations, and refactoring our Continuous Integration/Continuous Deployment (CI/CD) pipeline to meet our new deployment needs.

We created a Dockerfile to build our application into an image and environment-specific docker compose files to deploy the container in various environments. The docker compose files build a container for our code's backend and database. The containers are then mapped to the nginx server we have running in our server

# Updated Pipeline Workflow
## Old Pipeline Workflow
Our old pipeline involved two workflows to build and test our application on pull requests made to the repo and then deploy the application to our server once the PR is merged and the build and test workflow is successful. We had environment-specific workflows for the dev, staging, and main branch (which is our production branch)

## New Pipeline Workflow
Our new pipeline workflow involves three workflows. The first is to test the application to ensure it meets standards, then a pr-deploy workflow is ran to deploy our application as a docker container in an isolated environment. Once these workflows pass and the PR is merged, the last worklow runs which builds our application image on the pipeline and uses `docker save` and `gzip` to compress the image. The image is then securely copied into our server and `docker load` is used to load the image and `docker-compose up` starts the container

