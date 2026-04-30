# 📖 Detailed Control Manual

This manual provides an in-depth explanation of every configuration setting and control within Aetherium.

---

## 🖥️ Main Execution Screen
The primary operational interface for running automated flows.

![Main Screen](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/main%20screen.png)

| Control | Description |
| :--- | :--- |
| **Execution / Stop** | Toggle button to start or abruptly terminate the current automation flow. |
| **URL Bar** | Displays the current address and allows manual navigation to a target site. |
| **Settings Button** | Opens the configuration panel (DOM, Prompts, Account, etc.). |
| **Prompts Dropdown** | Select from your library of pre-defined AI flows to execute against the page. |

---

## 🛠️ Step Editor (Blueprint)
Granular control over individual steps in a deterministic Blueprint.

![Step Editor](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/edit%20step%20blueprint.png)

| Control | Description |
| :--- | :--- |
| **Description** | A friendly name for the step (e.g., "Click Search"). |
| **Action Type** | The interaction method (Click, Type, Clear, etc.). |
| **Value** | The text or value to be used in the action. |
| **Selector** | The CSS or XPath identifier for the target element. |
| **Element Wait** | If enabled, the engine ensures the element is ready before acting. |
| **Timeout / Retries** | Configures time limits and re-attempt logic for stability. |
| **Delay (ms)** | A micro-pause applied specifically before this step executes. |

---

## 🌐 DOM & Actuator Settings
Advanced settings for how Aetherium interacts with and maps the web page.

![DOM Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/dom%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Actuator Protocol** | Allows customization of internal scripts used for clicking, scrolling, and finding elements. |
| **Spatial Map Script** | The script used to generate a contextual map of all "interesting" elements on the page. |
| **Attributes to Include** | White-list of HTML attributes (id, title, etc.) used for element identification. |
| **Max Depth / Ignored Tags** | Performance tuning for the DOM scanning engine. |

---

## 🧠 Prompts Settings
Manage the library of AI-driven test flows.

![Prompts Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/prompts%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Prompt Management** | Add, Edit, or Delete custom prompts for specific testing flows. |
| **Model Selection** | Choose the AI provider (e.g., Gemini) for the current prompt. |
| **System Prompt** | The high-level instructions that guide the AI's logic. |

---

## ⚙️ General, Account & About
System-wide configuration and metadata.

| Category | Key Controls |
| :--- | :--- |
| **General** | Log Level selection and "Screenshot on Fail" toggle. |
| **Account** | License Key activation and Organization details. |
| **About** | View Version, Engine Build, and critical **Installation/User Data paths**. |

---