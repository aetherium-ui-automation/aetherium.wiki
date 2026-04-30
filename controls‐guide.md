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
Refine deterministic steps within a Blueprint.

![Step Editor](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/edit%20step%20blueprint.png)

| Control | Description |
| :--- | :--- |
| **Prompt (Step Key)** | The unique identifier or prompt key for this specific step. |
| **Action Type** | Defines the interaction: **Click** or **Type**. |
| **Value** | The text payload to be entered (applicable only for **Type** actions). |
| **Selector** | The XPath identifier for the target element (customizable via DOM settings). |
| **Wait Time (ms)** | The duration to wait after this step is performed. *Note: In AI mode, Aetherium measures initial execution time to optimize this value for subsequent Blueprint runs.* |

---

## 🌐 DOM & Actuator Settings
Advanced protocols for web page interaction and element discovery.

![DOM Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/dom%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Actuator Protocol** | Custom scripts used by Aetherium for clicking, scrolling elements into view, and finding elements. |
| **Spatial Map Script** | The core script used to produce a map of all "interesting" elements on the web page. |

---

## 🧠 Prompts Settings
Management of the AI-driven flow library.

![Prompts Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/prompts%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Prompt Management** | Interface to **Add, Edit, or Delete** prompts for various test flows. |
| **Selection** | Saved prompts will appear in the Main Screen dropdown for execution. |

---

## ⚙️ General Settings
Global application behavior and system diagnostics.

![General Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/general%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Log Level** | Adjusts the verbosity of logs (Info, Debug, Error). |
| **Screenshot on Fail** | Capture the browser state automatically when an execution error occurs. |

---

## 👤 Account Settings
Manage organizational identity and software licensing.

![Account Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/account%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Organization** | The name of the department or company registered for the license. |
| **License Key** | The encrypted key used to activate your instance of Aetherium. |
| **Contact Support** | Direct link to report issues or seek technical assistance. |
| **Extend / Purchase** | Link to manage subscription renewals or upgrades. |

---

## ℹ️ About Settings
Technical build metadata and file path information.

![About Settings](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/about%20settings%20screen.png)

| Control | Description |
| :--- | :--- |
| **Product Version** | Public version of the Aetherium application. |
| **Engine Build** | Internal version of the core automation engine. |
| **Installation Path** | The local directory containing the application binaries. |
| **User Data Path** | The AppData folder used for local databases, Blueprints, and logs. |
| **Third-Party Licenses** | Credits and legal notices for open-source components. |

---