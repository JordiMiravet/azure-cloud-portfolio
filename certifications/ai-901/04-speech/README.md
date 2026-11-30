# Get Started with Speech in Microsoft Foundry

## Overview

This lab creates an agent in Microsoft Foundry and adds speech capabilities to it with Azure Speech Voice Live, so it can be used through speech recognition (speech to text) and speech synthesis (text to speech). It uses the services Microsoft Foundry, Foundry Agent Service, Azure Speech Voice Live, and Resource groups.

Based on the official exercise: [Get started with speech in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html).

Region used: Spain Central.

Model used: GPT-4.1-mini

## Steps

### 1. Create a Foundry project and an agent

1. Open [Microsoft Foundry](https://ai.azure.com) and create a project with a unique name. In **Advanced options**, set the Foundry resource name, the subscription, a new resource group named `TODO resource group name`, and a recommended region.
2. On the **Home** page, create an agent named `speech-agent` with the **Text** interaction mode.
3. Deploy a model from **Browse more models** and select it for the agent.
4. Set these instructions and save: the agent provides information about AI and related topics and answers concisely and precisely.

The agent created:

![Agent created](assets/screenshots/01-agent-created.png)

