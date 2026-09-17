Welcome to the internal documentation of the Unipept API. This wiki provides an overview of all private API endpoints available in the Unipept API, including their functionality, configuration options, and usage examples. The documentation is structured to offer a detailed reference for developers integrating with the API or configuring its behavior.

# Private API endpoints

## How to use this documentation
Each API endpoint has its own dedicated page, accessible from the list below. These pages include:
* Endpoint Description: A high-level explanation of what the endpoint does.
* Configuration Options: An overview of all available configuration options, including their possible values and default settings.
* Request and Response Examples: Sample API requests and corresponding responses to help illustrate usage.
* Additional Notes: Relevant details or caveats to consider when using the endpoint.

## Available endpoints
Below is a list of all private API endpoints. Click on an endpoint name to navigate to its detailed documentation page.

* [`/private_api/goterms`](Private-API-‐-Retrieve-GO-terms)
* [`/private_api/ecnumbers`](Private-API-‐-Retrieve-EC-numbers)
* [`/private_api/interpros`](Private-API-‐-Retrieve-InterPro-entries)
* [`/private_api/taxa2rank`](Private-API-‐-Map-taxa-to-rank)
* [`/mpa/pept2data`](Analyse-peptides-with-pept2data)

# Deploying and setting up Unipept API

How a release reaches the servers, written as run sheets to follow step by step.

* [Deploying the Unipept API](Deploying-the-Unipept-API) — cut a release, roll out to the fleet,
  deploy one server by hand, roll back, switch to a new index
* [Setting up an API server](Setting-up-an-API-server) — once per host, before its first deploy
* [Migrating a server to the new deploy](Migrating-a-server-to-the-new-deploy) — a host that is
  already serving, moved off the old setup
* [Setting up the load balancer](Setting-up-the-load-balancer) — once, on the HAProxy host
* [When a deploy goes wrong](When-a-deploy-goes-wrong) — symptom, cause, what to do
