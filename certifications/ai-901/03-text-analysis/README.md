# Get Started with Text Analysis in Microsoft Foundry

## Overview

This lab explores two approaches to text analysis in Microsoft Foundry: a general-purpose generative AI model used to summarize text, and the purpose-built Azure Language tools used to detect the language of a text and to find personally identifiable information (PII). It uses the services Microsoft Foundry, Azure Language in Foundry Tools, and Resource groups.

Based on the official exercise: [Get started with text analysis in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html).

> **Note:** the Azure Language tools (language detection and PII redaction) could not be verified in this environment because of API errors. The attempts made are documented in steps 4 and 5.

Region used: Spain Central.

Model used: `gpt-4.1-mini`. The model suggested by the exercise could not be deployed, so a different chat-enabled `gpt` model was used, as the exercise allows.


## Steps

### 1. Create a Foundry project and deploy a model

1. Open [Microsoft Foundry](https://ai.azure.com) and create a project with a unique name. In **Advanced options**, set the Foundry resource name, the subscription, a new resource group named `TODO resource group`, and a recommended region.
2. In the **Catalog**, search for the model and select **Deploy** with the default settings.
3. When the deployment finishes, the chat playground opens.

The model deployed:

![Model deployed](assets/screenshots/01-model-deployed.png)

### 2. Summarize text with a general-purpose model

1. In the playground, change the **Instructions** so the model acts as an assistant that analyzes and summarizes text.
2. Send a prompt asking for a single short paragraph that summarizes a short review of a fictional home computer.

The instructions, the prompt, and the summary generated:

![Text summary](assets/screenshots/02-text-summary.png)

### 3. Explore the Azure Language tools

1. In the Foundry portal, open the **Build** page and select **Services**, without saving the model configuration if prompted.
2. Review the available services, which include Language services for language detection and PII redaction.

The services available:

![Foundry AI services](assets/screenshots/03-foundry-ai-services.png)

### 4. Detect the language of a text (not verified)

1. In Foundry **Services**, select **Language** and open the **Language detection** playground.
2. Select a sample document and select **Detect**.

The playground returned this error:

`API called Language-2025-05-15-preview not matching any APIs in resource.`

![Language API error](assets/screenshots/04-language-api-error.png)

The following troubleshooting steps were tried:

1. Reviewed the playground configuration, including the API version and the model version.
2. Tested the detection with manually entered text instead of the sample documents.
3. Tried to create a separate Azure Language resource in the same resource group from Azure Marketplace. The creation failed with this validation error: `Validation failed. Required information is missing or not valid.`
4. Checked the resources in the resource group. It contained the Microsoft Foundry resource, Application Insights, and Log Analytics, but no separate Azure Language resource.
5. Signed out of Microsoft Foundry and started a new session from the XtremeLabs training environment.

The validation error when creating the Language resource:

![Language resource validation error](assets/screenshots/05-language-resource-validation-error.png)

The error persisted after these steps, so the language detection could not be verified. The cause was not confirmed.

### 5. Identify PII in a text (not verified)

1. On the same playground, change the type to **Text PII Redaction**.
2. Select a sample document and select **Detect**.

The playground returned a similar error, this time for another API version:

`API called Language-2026-05-01 not matching any APIs in resource.`

![PII redaction error](assets/screenshots/06-pii-redaction-error.png)

The PII redaction could not be verified either.

### 6. Clean up

1. In the Azure portal, open the resource group used for the lab.
2. Select **Delete resource group**.
3. Type the resource group name to confirm and select **Delete**.

Deleting the resource group removes the Foundry resource, the project, and the model deployment, which avoids unnecessary charges.

![Resource group deleted](assets/screenshots/07-resource-group-deleted.png)

## Result

The lab was partially completed.

- **Text summary:** the general-purpose model summarized the review in a single paragraph through a natural language prompt.
- **Language detection:** not verified, because of the API error described in step 4.
- **PII redaction:** not verified, because the playground returned a similar API error.

## Lessons Learned

- General-purpose language models can perform text analysis tasks, such as summarizing text, using natural language prompts, and instructions tell the model which task to perform.
- The exercise presents Azure Language in Foundry Tools as a set of purpose-built analyzers that return structured results, such as language detection and PII redaction.
- Both Language playgrounds returned the error `not matching any APIs in resource`, with different API versions, which suggests that the Language APIs used by the playgrounds were not available in this resource. The cause was not confirmed.
- Creating a separate Language resource from Azure Marketplace was not a workaround in this environment.
- When a tool fails, it is worth keeping the error message and a screenshot, recording what was tried, and stating clearly what could not be verified.
- Deleting the resource group removes the project and everything it contains.

## References

- [Official AI-901 lab instructions - Get started with text analysis in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html)
- [Exercise - Get started with text analysis in Microsoft Foundry (Microsoft Learn)](https://learn.microsoft.com/training/modules/get-started-text-analysis-azure/5-exercise)
- [PII entity categories supported by Azure Language](https://learn.microsoft.com/azure/ai-services/language-service/personally-identifiable-information/concepts/entity-categories-list)
