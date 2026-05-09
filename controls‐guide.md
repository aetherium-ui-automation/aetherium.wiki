# 📖 Detailed Control Manual

This manual provides an in-depth explanation of every configuration setting and control within Aetherium.

---

## 🖥️ Main Execution Screen
The primary operational interface for running automated flows.

![Main Screen](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/main%20screen.png)

| Control | Description |
| :--- | :--- |
| **Execution / Stop** | Toggle button to start or terminate the current automation flow (allows picking GUI / CLI mode). |
| **URL Bar** | Displays the current address and allows manual navigation to a target site. |
| **Settings Button** | Opens the configuration panel (General, DOM, Prompts, etc.). |
| **Prompts Dropdown** | Select from your library of pre-defined AI flows to execute against the page. |

---

## 🛠️ Step Editor (Blueprint)
Refine deterministic steps within a Blueprint.

![Step Editor](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/edit%20step%20blueprint.png)

| Control | Description |
| :--- | :--- |
| **Prompt (Step Key)** | The unique identifier or prompt key for this specific step. |
| **Action Type** | Defines the interaction: **Click** or **Type**. |
| **Value** | The text payload to be entered (applicable only for **Type** actions). |
| **Selector** | The XPath identifier for the target element (customizable via DOM settings). |
| **Wait Time (ms)** | The duration to wait *after* this step is performed. Aetherium measures initial execution time in AI mode to optimize this value for Blueprint runs. |

---

## 🌐 DOM & Actuator Settings
Advanced protocols for web page interaction and element discovery.

![DOM Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/dom%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Actuator Protocol** | Custom scripts used by Aetherium for clicking, scrolling elements into view, and finding elements. |
| **Spatial Map Script** | The core script used to produce a map of all "interesting" elements on the web page. |

---

## 🧠 Prompt Settings
Manage the library of AI-driven test flows.

![Prompts Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/prompt%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Prompt Management** | Interface to **Add, Edit, or Delete** prompts for various flows. Saved prompts will automatically appear in the Main Screen dropdown. |

---

## ⚙️ General Settings
Global configuration for AI providers and execution behavior.

![General Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/general%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Provider** | Select the AI service provider (e.g., Gemini, OpenAI). |
| **Model ID** | The specific model version to be used for processing prompts. |
| **API Key** | Your authentication key for the selected AI provider. |
| **Execution Strategy** | **BlueprintOnly:** Uses recorded steps. **AiOnly:** Dynamic AI execution. **Hybrid:** Smart combination of both. |
| **Height Limit** | Sets the vertical scan limit. A value of **-1** captures only the visible viewport (no scrolling). Positive values define the scroll depth in pixels. |
| **Quality** | Adjusts the resolution of data sent for AI analysis. |
| **Dump page snapshots** | (Debug) Automatically saves page states to the file system for troubleshooting. |

---

## 👤 Account Settings
Manage software licensing and organizational identity.

![Account Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/account%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **License Status** | Indicator of current license validity and expiration state. |
| **Hardware ID** | Unique machine identifier for license binding. |
| **Properties Grid** | A dynamic display of internal license metadata, representing the specific attributes and organizational identity associated with the active license. |
| **Extend / Purchase** | Opens a pre-filled email to request a license renewal or upgrade. |
| **Contact Support** | Links directly to the GitHub Issues page for bug reports. |
| **View Pricing** | Links to the Official Wiki for detailed licensing and pricing information. |

---

## ℹ️ About Settings
Technical build information and system paths.

![About Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/about%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Product Version** | Current version of the Aetherium application. |
| **Installation Path** | The local directory containing the application binaries. |
| **User Data Path** | The AppData folder containing local databases, logs, and screenshots. |
| **Third-Party Licenses** | Credits and legal notices for open-source components. |

---