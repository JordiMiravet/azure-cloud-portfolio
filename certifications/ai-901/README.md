# AI-901 Labs

Hands-on labs for **AI-901: Microsoft Azure AI Fundamentals**, based on the official [AI-901 exercises](https://microsoftlearning.github.io/mslearn-ai-fundamentals/) from Microsoft Learning. All of them use Microsoft Foundry and require an Azure subscription, and each lab documents the cleanup of the resources it creates.

## Labs

| Lab | Official exercise | My documentation | Status |
| --- | --- | --- | --- |
| Get started with Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/00-explore-foundry.html) | [Documentation](01-explore-foundry/README.md) | Completed |
| Generative AI and agents in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/02a-generative-ai.html) | [Documentation](02-generative-ai-and-agents/README.md) | Completed |
| Text analysis in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/03b-text-analysis.html) | [Documentation](03-text-analysis/README.md) | Completed |
| Speech in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/04a-speech.html) | [Documentation](04-speech/README.md) | Completed |
| Computer vision in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/05a-image-analysis.html) | - | Pending |
| Information extraction in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/06a-content-understanding.html) | - | Pending |
| Foundry IQ in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/07-foundry-iq.html) | - | Pending |
| Voice agents in Microsoft Foundry | [Exercise](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/08-configure-voice-agent.html) | - | Pending |

## Adding a New Lab

1. Copy the shared [`lab-template/`](../lab-template/) folder into this directory and rename it with the lab number followed by a `kebab-case` name, for example `01-explore-foundry/`.
2. Fill in its `README.md` following the [Documentation Guide](../../docs/documentation-guide.md).
3. Update the lab's row in the table above with a link to its documentation and its new status.
