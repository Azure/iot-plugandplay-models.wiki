# Migrating to the Device Model Repo (DMR). Frequently Asked Questions

The Device Model Repository enable device and solution builders to share device models. This document highlights the most common questions when migrating to the new Model Repository based on GitHub, available in [https://github.com/Azure/device-models](https://github.com/Azure/device-models)

## Why a new Device Model Repo (DMR)?

The previous Model Repository [https://devicemodels.azureiotsolutions.com](https://devicemodels.azureiotsolutions.com) was a custom service optimized for Public and Company models. To create a company repo, users must configure a repository associated to an AAD tenant, models in the company repo can be promoted to the Public repo only if the AAD account was registered as a Microsoft Partner Account (MPN)

These two requirements added friction to users who wanted to publish their models without AAD or MPN requirements. Additionally, we want to include a review mechanism to keep the quality of all models available in the public repository. 

The new design will enable the creation of custom repositories, independent of the transport protocol, that can be shared without the need to publish to the Public Model Repo.

## How can I migrate my models from the previous version?

You can download the models from your company repository using the [Azure CLI](https://docs.microsoft.com/cli/azure/) and the [azure-iot-cli-extension](https://github.com/Azure/azure-iot-cli-extension) to download the interfaces to a local file.

To list all the unpublished models in your repo

```bash
az iot pnp model list --query "[?modelState=='Created'].modelId"
az iot pnp model show --model-id <model id>
```

The new Device Model Repo includes [instructions]() and utilities to add these files to the new folder structure described in the [Resolution Convention Spec](https://github.com/Azure/device-models-tools/wiki/Resolution-Convention)

## What happens with my Company Repositories from the previous version?

## How the migration will impact model-consumers?

## How the migration will impact model-publishers?

## When can I use this repo to complete the Device Certification process?

## Which tools are available to interact with the new DMR?

## Is there any Roadmap available?

## I started the certification process for IoT Plug and Play. What should I do?

## I completed the certification process for IoT Plug and Play already. What should I do?

## Must I use the new Device Model Repo to share the device model with solution builders?