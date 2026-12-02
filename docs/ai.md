# AI Integration

## Enabling the feature

To enable the feature you need to activate the spring boot profiles: prod, api-docs and ai-integration.
Using the environment variable:
```properties
SPRING_PROFILES_ACTIVE=prod,api-docs,ai-integration
```
More information how to set up environment variables can be found in the [Setting up environment variables](deployment.md#setting-up-environment-variables) section.

To run this profile correctly more environment variables need to be set:
```properties
AST_CONTROL_PANEL_INTEGRATION_FASTAPI_CHAT_URL=https://url-to-keystone.com

```

| Property                                             | Description                                                          |
|------------------------------------------------------|----------------------------------------------------------------------|
| AST_CONTROL_PANEL_INTEGRATION_FASTAPI_CHAT_URL       | URL of the AI service endpoint                                       |

## Changes to application behavior

After the activation of the AI profile there are only a handful of changes to the UI.

The most prominent is the new modal when creating a testcase. Here you can choose between the classic way or create the testcase via AI.


![ai-create-new.png](assets/UserDocumentationM/ai-create-new.png)
<figcaption>The create new test case dialog showing two options of creating a testcase</figcaption>

After clicking on the `Continue with AI` button another dialog is shown.
In this dialog you are able to upload the screenshot/pdf of the audit trail from your computer.
You can choose different AI models and also an example audit trail is shown.

![ai-create-new-audit-trail.png](assets/UserDocumentationM/ai-create-new-audit-trail.png)
<figcaption>Dialog for uploading of the audit trail screenshot.</figcaption>

After pressing the create button the screenshot will be sent to the AI and a loading icon is displayed. During the generation you can freely use the solution.
After the generation is over the testcase will be shown in the `Tests` view.
The testcase will be open at creation.

## AI assistant

With the AI assistant you can explain or change an open test case through a chat with the AI.

The AI assistant is part of the right panel of the `Tests` view. When the AI profile is active and a test case is open, the right panel shows two tabs at the top:

- **Details**: the [version information and details](test_case_repository.md#version-information-and-details-panel) of the test case.
- **AI Assistant**: the chat with the AI.

Click **AI Assistant** to open the chat and **Details** to go back. The name of the test case stays visible above the tabs.

!!! info
    The AI Assistant tab is shown only for test cases, not for methods. For methods the right panel shows the details only.

![ai-assistant-tabs.png](assets/UserDocumentationM/ai-assistant-tabs.png)
<figcaption>The Details and AI Assistant tabs in the right panel of an open test case</figcaption>

!!! tip
    The right panel can be resized. Drag its left edge to make the chat wider, for example when you work with longer answers.

### Starting a chat

When you open the AI Assistant tab for a test case for the first time, it shows the question *What do you want to change?* and three quick actions:

| Quick action         | What it does                                                          |
|----------------------|-----------------------------------------------------------------------|
| Explain this script  | The AI explains what the open test case does.                         |
| Edit this script     | The AI suggests a changed version of the test case.                   |
| Generate test data   | Not available yet. Selecting it shows an error message in the chat.   |

Instead of a quick action, you can also describe the change in your own words in the text field at the bottom of the panel.
Press `Enter` to send the message, or press `Shift + Enter` to start a new line. You can also click the send button next to the model selection.

Below the text field you can choose the AI model that answers your messages. The first available model is selected by default.


![ai-assistant-empty-state.png](assets/UserDocumentationM/ai-assistant-empty-state.png)
<figcaption>The AI Assistant tab before the first message, with the quick actions, the text field and the model selection</figcaption>

The AI always works with the current content of the editor, including changes that are not saved yet.
While the AI is working, *Generating…* is shown in the chat and you cannot send another message.

### Applying a suggestion

Every answer of the AI has an **Apply** button below it.
Click **Apply** to replace the content of the test case in the editor with the answer. After that the button changes to **Applied**.

!!! warning
    **Apply** replaces the whole content of the editor, but it does not save the test case.
    Check the change in the editor and [save](test_case_repository.md) the test case to keep it.
    If you do not want the change, close the test case without saving.

![ai-assistant-suggestion.png](assets/UserDocumentationM/ai-assistant-suggestion.png)
<figcaption>An answer of the AI with the Apply button</figcaption>

### Chat history

Each test case has its own chat. When you switch to another open test case, the AI Assistant tab shows the chat of that test case, and when you come back, the earlier messages are still there.

!!! info
    The chat history is kept only in your browser. It is lost when you reload the page or sign out.

### When something goes wrong

If the AI cannot answer, for example because of a problem with the AI service, an error message with the title *Something went wrong* is shown in the chat. The error message tells you that the test case was not changed.

From the error message you can:

- Click **Try again** to send the same request again.
- Click **Change the request** to put the request back into the text field, so you can change it and send it again.
- Click **Show technical details** to see the error code and message. Click **Copy details for support** to copy them, for example to send them to your support team.

When the last message of the chat is an error, an exclamation mark is shown on the **AI Assistant** tab. This way you see the error also when the **Details** tab is open.

![ai-assistant-error.png](assets/UserDocumentationM/ai-assistant-error.png)
<figcaption>Error message in the AI assistant chat with the technical details shown</figcaption>

