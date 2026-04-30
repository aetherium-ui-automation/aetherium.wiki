# 📖 Detailed Control Manual

This manual provides an in-depth explanation of every setting, toggle, and input within Aetherium to help you maximize the engine's performance.

---

## 🛠️ Edit Step (Blueprint)
*Refer to the **Step Editor** screen for visual context.*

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
*Configuration for how Aetherium "perceives" the web page.*

| Control | Description |
| :--- | :--- |
| **Enable Shadow DOM** | Allows the engine to find elements hidden inside Shadow Roots. |
| **Min. Visibility %** | Defines how much of an element must be on-screen to be "interactable." |
| **Attribute Filtering** | Controls which HTML attributes (ID, Class, etc.) are sent to the AI. |
| **DOM Sanitization** | Removes heavy tags like scripts/styles to save AI processing tokens. |

---

## 🧠 Prompts Settings
*Fine-tuning the AI's communication and decision-making logic.*

| Control | Description |
| :--- | :--- |
| **System Prompt** | The core persona and rules used by the AI when interpreting your requests. |
| **Prompt Templates** | Pre-defined structures for different automation tasks (Login, Data Entry, etc.). |
| **Model Parameters** | Adjust temperature and Top P to control the AI's creativity vs. consistency. |

---

## ⚙️ General Settings
*Global application behavior and logging.*

| Control | Description |
| :--- | :--- |
| **Logging Level** | Set the verbosity of logs (Info, Debug, Trace). Important for troubleshooting. |
| **Screenshot on Fail** | Automatically saves a visual state of the browser if an error occurs. |
| **Startup Behavior** | Set whether the app launches with specific Blueprints or UI states. |

---

## 👤 Account & Licensing
*Managing your organizational identity.*

| Control | Description |
| :--- | :--- |
| **License Key** | Your unique encrypted key to unlock full Aetherium features. |
| **Organization** | The name of the department or company assigned to the license. |
| **Extend / Purchase** | Link to initiate license renewal or purchase additional seats. |

---

## ℹ️ About & System Info
*Technical metadata for support and compliance.*

| Control | Description |
| :--- | :--- |
| **Version Details** | Displays both the Product Version and the Engine (Core) Build. |
| **System Paths** | View the **Installation Path** (binaries) and **User Data Path** (logs/databases). |
| **Legal Credits** | Link to the mandatory third-party open-source license list. |

---
*For a high-level overview of these screens, see the [Visual Overview](https://github.com/aetherium-ui-automation/aetherium#%EF%B8%8F-visual-overview) in the README.*