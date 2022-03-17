# Deployment of the DQA Tool

- [Deployment of the DQA Tool](#deployment-of-the-dqa-tool)
  - [Docker](#docker)
    - [DQAstats (Command line version of the DQA Tool)](#dqastats-command-line-version-of-the-dqa-tool)
    - [DQAgui (Browser based GUI version of the DQA Tool)](#dqagui-browser-based-gui-version-of-the-dqa-tool)
    - [Advanced dockerized usage](#advanced-dockerized-usage)
    - [Debugging](#debugging)
  - [Kubernetes](#kubernetes)
    - [Background](#background)
    - [How to use](#how-to-use)
    - [Thanks](#thanks)

## Docker

### DQAstats (Command line version of the DQA Tool)

You can test the package without needing to install anything except docker. To try out the package follow these instructions:

1. Make sure you have [docker](https://docs.docker.com/get-docker/) installed
2. Clone the `DQAstats` repo:

   ```bash
   git clone https://gitlab.miracum.org/miracum/dqa/dqastats.git dqastats
   cd dqastats
   ```

3. Run the containerized setup using

   ```bash
   docker-compose -f ./docker/docker-compose.yml up
   ```

4. Go to `./docker/output/` and see the created report.

### DQAgui (Browser based GUI version of the DQA Tool)

You can test the package without needing to install anything except docker. To try out the package follow these instructions:

1. Make sure you have [docker](https://docs.docker.com/get-docker/) installed
2. Clone the `DQAgui` repo:

   <!-- git clone https://gitlab.miracum.org/miracum/dqa/dqagui.git dqagui -->
   ```bash
   git clone --depth 1 -b development --single-branch https://gitlab.miracum.org/miracum/dqa/dqagui.git dqagui
   cd dqagui/docker
   ```

3. Run the containerized setup using

   ```bash
   docker-compose up -d
   ```

4. Access the GUI under [`localhost:3839`](http://localhost:3839/). For a quick intro into the GUI using the Demo Data, see the [DQAgui Intro](https://github.com/miracum/dqa-dqastats/wiki/DQAgui_intro).

5. To stop, run

   ```bash
   docker-compose down
   cd ../..
   ```

### Advanced dockerized usage

If you want to use your own docker-compose and .env file(s) you can do this simply by using them in this command:

```bash
docker-compose \
  -f docker-compose_miracum.yml \
  --env-file ../dqastats.env \
  up --build
```

### Debugging

Maybe these snippets might be helpful to debug if something goes wrong:

```bash
## Open an console inside the container:
docker run -it ghcr.io/miracum/dqastats:latest //bin//bash

## Installed R packages are stored in:
## "/usr/local/lib/R/site-library" and
## "/usr/local/lib/R/library"
```

```r
## Run example data:
Sys.setenv("EXAMPLECSV_SOURCE_PATH" = system.file("demo_data", package = "DQAstats"));
Sys.setenv("EXAMPLECSV_TARGET_PATH" = system.file("demo_data", package = "DQAstats"));
tmp <- DQAstats::dqa(
                     source_system_name = "exampleCSV_source",
                     target_system_name = "exampleCSV_target",
                     utils_path = "/usr/local/lib/R/site-library/DQAstats/demo_data/utilities",
                     mdr_filename = "mdr_example_data.csv",
                     output_dir = "/data/output",
                     logfile_dir = "/data/logs"
                     )
```

## Kubernetes

### Background

The manifest [`./docker/dqastats-workflow.yaml`](https://github.com/miracum/dqa-dqastats/blob/master/docker/dqastats-workflow.yaml) uses [Argo Workflows](https://argoproj.github.io/argo-workflows/) to shedule the dockerized version of DQAstats to run a data quality (DQ) analysis on a regular basis.

### How to use

1. Install [KinD](https://kind.sigs.k8s.io/) (Kubernetes in Docker).
1. Create a local cluster for testing:

   ```sh
   kind create cluster
   ```

1. Install [Argo Workflows](https://argoproj.github.io/argo-workflows/):

   ```sh
   ## Add the HELM repo for Argo:
   helm repo add bitnami https://charts.bitnami.com/bitnami

   ## Install Argo Workflow with own presets:
   helm install argo-wf bitnami/argo-workflows \
       --set server.serviceAccount.name=argo-wf-san
   ```

1. Follow the instructions in the console to obtain the Bearer token, these might be similar to the following:

   ```sh
   ## Note: If you changed the name `arg-wf` of the deployment
   ## in the `helm install ...` command above,
   ## you also need to change it here:
   SECRET=$(kubectl get sa argo-wf-san -o=jsonpath='{.secrets[0].name}')
   ARGO_TOKEN="Bearer $(kubectl get secret $SECRET -o=jsonpath='{.data.token}' | base64 --decode)"
   echo "$ARGO_TOKEN"
   ```

1. Change the manifest [`./docker/dqastats-workflow.yaml`](https://github.com/miracum/dqa-dqastats/blob/master/docker/dqastats-workflow.yaml) to your needs or keep the current one for demo purpose.
1. Send the secret and the workflow to the cluster:

   ```sh
   kubectl apply -f ./docker/dqastats-secret.yaml
   kubectl apply -f ./docker/dqastats-workflow.yaml
   ```

### Thanks

:tada: Big thanks to @christian.gulden / [@chgl](https://github.com/chgl/) for all Kubernetes Support! The draft of this "How to ..." section is borrowed from him, originally from here: <https://gitlab.miracum.org/miracum/charts/-/blob/master/README.md>.
