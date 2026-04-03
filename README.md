# HUGO and Codespaces issue

This repository is a proof-of-concept (POC) for running a [Hugo](https://gohugo.io/) static site inside [GitHub Codespaces](https://github.com/features/codespaces). It investigates an issue where Hugo, when served from a Codespace with port forwarding, renders a blank page — whereas running the same site locally works as expected.

The repo contains a minimal Hugo site (using the [Ananke](https://github.com/theNewDynamic/gohugo-theme-ananke) theme) and a pre-configured Dev Container so the environment can be reproduced exactly in Codespaces.

> ⚠️ Do not use this repo for any of your work — this is a debugging/investigation repo only.

## The issue

Step 1. Opening this repo in codespaces

Step 2. Run the hugo server command from the console

`hugo serve -D --baseURL="https://paulustm-hugo-poc-64cq-1313.githubpreview.dev/" --appendPort=false`

Step 3. Going to the port-forward page

`https://paulustm-hugo-poc-64cq-1313.githubpreview.dev/`

returns a blank page

![alt](pictures/blank-page.png)

## Local dev

Step 2. Run the hugo server command from the console

`hugo serve -D`

![alt](pictures/vscode-terminal.png)

Step 3. Going to the port-forward page

`http://localhost:1313`

![alt](pictures/local.png)