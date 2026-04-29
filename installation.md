# Installation Guide 🛠

Setting up Aetherium is a fast and seamless process. This guide covers the step-by-step deployment using the Aetherium Setup Wizard.

## Prerequisites
* **Operating System:** Windows 10 / Windows 11 (64-bit).
* **Framework:** .NET Framework (Ensure your system is up to date).
* **Permissions:** Administrator privileges are recommended for a smooth installation.

---

## Setup Steps

### 1. Welcome Screen
Launch the `AetheriumSetup.msi`. The wizard will greet you and prepare the environment for installation.

![Step 1 - Welcome Screen](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/Installation%20Step%201.png)

### 2. Select Installation Folder
Choose the destination folder for Aetherium. We recommend the default path. You can also choose whether to install the actuator for all users or just for yourself.

![Step 2 - Folder Selection](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/Installation%20Step%202.png)

### 3. Confirm Installation
The installer is now ready to deploy the automation engine and spatial mapping components to your machine. Click **Next** to begin.

![Step 3 - Confirmation](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/Installation%20Step%203.png)

### 4. Installation Complete
Once the progress bar finishes, Aetherium is successfully installed. You can now close the wizard and launch the application.

![Step 4 - Success](https://raw.githubusercontent.com/aetherium-ui-automation/aetherium/main/docs/images/Installation%20Step%204.png)

---

## Final Configuration
Upon the first launch, Aetherium will initialize its **Local Database Environment**. This internal DB securely stores your blueprints and spatial maps locally.

> **Security Note:** Aetherium requires write permissions to its installation directory to maintain the local database and execution logs. If you encounter any issues, ensure your security software allows these operations.