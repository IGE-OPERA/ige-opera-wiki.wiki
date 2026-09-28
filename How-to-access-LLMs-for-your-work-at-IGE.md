Group members can find below some information on how to access LLMs for accelerating their work at IGE. A range of different options are available and we are still elaborating our group policy in this area. 

The information below may become obsolete soon as LLM services are evolving very fast.  Do not hesitate to report any change. 

We also would like to raise your attention on the environmental impact of using LLMs for writing code, here is an entry point for learning more about these questions : https://treyhunner.com/2026/02/on-the-enviromental-impact-of-llms-for-coding/ 

We have also set up a simple way to estimate the footprint of our own usage of LLMs, see the section [Monitoring the footprint of our LLM usage](#monitoring-the-footprint-of-our-llm-usage) at the end of this page.


 ## Chatbots 

... that can be used in replacement for chatgpt.com
 
  - Alan :  https://alan.univ-grenoble-alpes.fr/
  - Emmy (available to CNRS agents) https://emmy.cnrs.fr


## LLM provider with programmatic API  

... that can be used for coding and for agentic AI

- Cortecs (available through our paid plan, see below) https://cortecs.ai

- iLaaS (available upon request, after screening) https://www.ilaas.fr

- Albert API (available to all French civil servant) : https://ia.numerique.gouv.fr/outils-ia/albert-api

- Mistral Studio (available to CNRS agents) : https://console.mistral.ai/

Each of the above providers allows you to access LLMs through a service accessible with a API key following OpenAI API protocol. 

## How to use our paid plan with Cortecs. 

Cortecs is an LLM router and provider that complies with the GDPR regulation, allows users to opt for cloud instances that are run in Europe and do not share your data for training. 

Group members interested to test this solution should create an account on cortecs.ai and share their login with Julien, who will invite them to our paid plan. 

Once registered, you will need to create an API key [here](https://cortecs.ai/userArea/console?tab=credentials) and connect cortecs to your preferred coding tool following these [instructions](https://docs.cortecs.ai/integration-examples/coding). 

The list of available models can be found [here](https://cortecs.ai/serverlessModels). 

Be mindful that this is a shared resource, which means that we can run out of credit fairly easily. A good compromise is to use the most powerful models for large planning tasks only, and use intermediate complexity models for actual implementing the plans. 

We will learn good practices as we go. Good Luck ! 

## How to configure Albert and Alan as custom [`opencode`](https://opencode.ai/docs/fr) providers

Albert and Alan can be added as custom [`opencode`](https://opencode.ai/docs/fr) providers using the following `opencode.jsonc` configuration file (working as of 2026-07-24, might be subject to changes, in particular for the provided models):
```
{
  "plugin": ["oh-my-openagent@latest"],
  "$schema": "https://opencode.ai/config.json",
  "disabled_providers": [],
  "provider": {
    "albert": {
      "name": "Albert",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://albert.api.etalab.gouv.fr/v1"
      },
      "models": {
        "openai/gpt-oss-120b": {
          "name": "GPT-OSS 120B (large)"
        },
        "mistralai/Mistral-Small-3.2-24B-Instruct-2506": {
          "name": "Mistral Small 3.2 24B (medium)"
        },
        "mistralai/Ministral-3-8B-Instruct-2512": {
          "name": "Ministral 3 8B (small)"
        },
        "Qwen/Qwen3-Coder-30B-A3B-Instruct": {
          "name": "Qwen3 Coder 30B (code)"
        }
      }
    },
    "alan": {
      "name": "Alan",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://alan.univ-grenoble-alpes.fr/api/v1"
      },
      "models": {
        "ILAAS/.mistral-medium-latest": {
          "name": "Mistral Medium 3.5 128B (large)"
        },
        "ILAAS/.gpt-oss-120b": {
          "name": "GPT-OSS 120B (large)"
        },
        "ILAAS/.mistral-small-4-119b": {
          "name": "Mistral Small 4 119b (large)"
        },
        "ILAAS/.qwen-3.6-35b-instruct": {
          "name": "Qwen 3.6 35b instruct (medium)"
        },
        "ILAAS/.gemma-4-31b": {
          "name": "Gemma 4 31b (medium)"
        },
        "ILAAS/.mistral-small-3.2-24b": {
          "name": "Mistral Small 3.2 24b (medium)"
        },
        "ILAAS/.llama-3.1-8b": {
          "name": "Llama 3.1 8b (small)"
        },
      }
    }
  }
}
```
You will then need to provide your API key when connecting to the provider via `opencode`.

Note that the available LLM from Albert and Alan are not on par (to say the least) with SOTA LLM from OpenAI or Anthropic (for example), and that long / deep reasoning tasks should not be expected to give very helpful results.

## Monitoring the footprint of our LLM usage

We can now estimate the environmental footprint of the LLM requests we make
through OpenCode. A small tool developed in the group does this by reading the
usage data that OpenCode stores locally and computing the estimates with the
open-source EcoLogits library (by the CodeCarbon non-profit):

- repository with the scripts and documentation:
  https://github.com/lesommer/opencode-footprint-monitor
- guide for group members: `docs/opera-guide.md` in the repository

Each member can run it on their own machine; the results are aggregate numbers
per month (energy, greenhouse gas emissions, water). Members who wish to can
share a monthly snapshot so that the group keeps a collective estimate of the
footprint of its AI-assisted work. Participation is voluntary.

The estimates come with methodological caveats (generic datacenter
assumptions, model architectures partly unpublished); they are meant as
orders of magnitude to raise awareness and follow trends, not as precise
accounting. The assumptions are documented in `docs/methodology.md`.

For reference, six months of intensive OpenCode use (April–September 2026,
one member, ~22,000 requests) were estimated at about 32 kWh of energy,
3.5 kgCO2eq of greenhouse gas emissions and 122 L of water.

To put this figure in perspective: using the emission factor published by GENCI for CPU computing (1.1 gCO2eq per core-hour, covering IT equipment together with power supply and cooling, see the [eDARI documentation, annexe 6.1.4](https://www.edari.fr/documentation/index.php/Documentation_compl%C3%A8te#Calcul_des_.C3.A9missions_de_Gaz_.C3.A0_Effet_de_Serre)), 3.5 kgCO2eq corresponds to about 3,200 core-hours on Jean Zay — roughly 80 hours on a full 40-core node.