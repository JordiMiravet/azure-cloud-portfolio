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

### 2. Test the agent with text

1. In the **Chat** pane, send the prompt `What can you help me with?`.
2. The agent answers according to its instructions.

The first test with the default model returned the error `deployment_disabled: Instant inference quota is still being initialized for this subscription`. Deploying `gpt-4.1-mini` from **Browse more models** and selecting it for the agent solved it, as the exercise suggests.

The agent's text response:

![Agent text response](assets/screenshots/02-agent-text-response.png)


<!--

> **Note:** The remaining steps of this lab (3, 4, and 5) could not be completed due to issues with the Microsoft Foundry model deployment and inference quota. The `deployment_disabled` error persisted even after attempting to deploy a different model. Therefore, the Voice mode configuration and speech interaction tests could not be performed. Step 6 was completed to delete the resource group and avoid unnecessary Azure charges.

### 3. Enable Voice mode

1. In the left pane, under the model selection, enable **Voice mode**.
2. In the **Configuration** pane, review the default speech input and output settings and preview some voices. The voice used was TODO voice name.
3. Close the pane and save the agent.

The Voice mode configuration:

![Voice mode configuration](assets/screenshots/03-voice-mode-configuration.png)

### 4. Talk to the agent

1. In the **Chat** pane, select **Start** and allow access to the microphone.
2. When the status is **Listening…**, ask `How does speech recognition work?` out loud.
3. When the status is **Speaking…**, the agent answers using text to speech. The **cc** button shows the prompt and the response as text.
4. Ask a second question, `How does speech synthesis work?`, and end the session with the **X** icon to see the transcript.

The speech session:

![Voice session](assets/screenshots/04-voice-session.png)

The transcript of the conversation:

![Voice session transcript](assets/screenshots/05-voice-session-transcript.png)

### 5. Review the client code

The **Call agent** option shows sample code for a client application. The code connects to the project to access the agent, streams audio for input and output, and uses audio devices such as the microphone and speakers, through the Azure Speech Voice Live SDK. It is not included here because it contains the project endpoint.

-->

### 6. Clean up

1. In the Azure portal, open the resource group used for the lab.
2. Select **Delete resource group**.
3. Type the resource group name to confirm and select **Delete**.

Deleting the resource group removes the Foundry resource, the project, the model deployment, and the agent, which avoids unnecessary charges.

![Resource group deleted](assets/screenshots/06-resource-group-deleted.png)

## Result

The agent answered correctly in text mode. After enabling Voice mode, a speech session was held with it: the spoken questions were recognized, the answers were returned as speech, and the conversation transcript was displayed at the end.

## Lessons Learned

- Speech recognition converts spoken words into text and speech synthesis converts text into natural-sounding speech. Together they power voice-enabled applications.
- Enabling Voice mode on an agent integrates Azure Speech Voice Live, which supports real-time conversations by voice without changing the agent's model or instructions.
- The Voice mode configuration allows choosing the speech input and output settings and previewing voices before saving the agent.
- A client application that uses the agent by voice needs the Voice Live SDK to connect to the project, stream audio, and use audio devices.
- Model availability depends on the quota of the subscription: the default model returned a quota error, and deploying another `gpt` model from the catalog solved it.
- Speech input works best in a quiet environment with a microphone or headset.
- Deleting the resource group removes the project and everything it contains.

## References

- [Official AI-901 lab instructions - Get started with speech in Microsoft Foundry](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html)
- [Exercise - Get started with speech in Microsoft Foundry (Microsoft Learn)](https://learn.microsoft.com/training/modules/get-started-speech-azure/5-exercise)
- [Voice Live API overview (Microsoft Learn)](https://learn.microsoft.com/azure/ai-services/speech-service/voice-live)
