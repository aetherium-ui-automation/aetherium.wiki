# 📖 Detailed Control Manual

This manual provides an in-depth explanation of every setting, toggle, and input within Aetherium.

---

## 🛠️ Step Editor (Blueprints)
Refine specific interactions within a deterministic flow.

![Step Editor](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/edit%20step%20blueprint.png)

| Control | Description |
| :--- | :--- |
| **Description** | A unique, friendly name for the automation step. |
| **Action Type** | The specific interaction: Click, Type, Hover, Select, Clear, or KeyPress. |
| **Value** | The data payload (e.g., text to type or an option to select). |
| **Selector** | The CSS or XPath technical identifier for the target element. |
| **Wait for Element** | When enabled, the engine will poll the DOM until the element is ready. |
| **Timeout (sec)** | Maximum time to wait for a successful execution of this step. |
| **Retry Count** | How many times to re-attempt the step if an error occurs. |
| **Delay Before (ms)** | A micro-pause before executing the action (useful for UI transitions). |
| **Continue on Error** | If checked, a failure in this step will not stop the entire Blueprint. |

---

## 🌐 DOM Settings
Configure how Aetherium parses and interprets the web page structure.

![DOM Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/dom%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Enable Shadow DOM** | Allows the engine to find elements hidden inside Shadow Roots. |
| **Min. Visibility %** | Defines how much of an element must be on-screen to be "interactable." |
| **Attribute Filtering** | Controls which HTML attributes (ID, Class, etc.) are sent to the AI. |
| **DOM Sanitization** | Removes heavy tags like scripts/styles to save AI processing tokens. |

---

## 🧠 Prompts Settings
Fine-tune the AI's communication and decision-making logic.

![Prompts Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/prompts%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **System Prompt** | The core persona and rules used by the AI when interpreting your requests. |
| **Prompt Templates** | Pre-defined structures for different automation tasks (Login, Data Entry, etc.). |
| **Model Parameters** | Adjust temperature and Top P to control the AI's consistency. |

---

## ⚙️ General Settings
Global application behavior and logging.

![General Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/general%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Logging Level** | Set the verbosity of logs (Info, Debug, Trace). |
| **Screenshot on Fail** | Automatically saves a visual state of the browser if an error occurs. |

---

## 👤 Account & About
Organizational licensing and technical system metadata.

| Account Management | Technical Build Info |
| :---: | :---: |
| ![Account](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/account%20settings%20screen.png) | ![About](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/about%20settings%20screen.png) |

---