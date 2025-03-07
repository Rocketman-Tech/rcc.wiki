# How to Configure Jamf Pro for RCC

Rocketman Command Center (RCC) is a CLI tool designed to work seamlessly with Jamf Pro. To get started, follow these steps to set up the necessary environment in Jamf Pro:

---

## 1. Upload the Package

Download the Rocketman Command Center package from [here](https://github.com/rcc-rocketman/rcc-beta/releases) and upload it to the **Packages** section in Jamf Pro.

---

## 2. Deploy the Package to Your Macs

Use a Jamf Policy to deploy the Rocketman Command Center package to your managed Macs.

---

## 3. Add the "Launch a Tool Script"

To streamline launching tools, RCC includes a script that utilizes policy parameters. This eliminates the need to create a new script for each tool. Add the following script to your Jamf Pro server:

[Launch a Tool Script](https://gist.github.com/rcc-rocketman/2b6421c34c00eefe55eed54c064b2c6d)

---

> **Pro Tip:** Configure parameter labels in Jamf Pro to make your script easier to understand and use.  
> - **Parameter 4**: `[optional flags] <toolName>`  
> - **Parameters 5–11**: `arg for <toolName>`  

Refer to the screenshot below for an example setup in the Jamf Pro interface:

<img width="524" alt="Parameter Labels Example" src="https://github.com/user-attachments/assets/1e0a5d8c-b2ad-45f3-85c6-2216b5146637" />

---

## 4. Launch a Tool!
➡️ [Learn how](https://github.com/rcc-rocketman/rcc-beta/wiki/How-to-Launch-a-Tool)
