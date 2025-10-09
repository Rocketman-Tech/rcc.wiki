# Creating a Managed Login Item for Rocketman Management LLC

Rocketman Command Center has many different LaunchAgents and LaunchDaemons that run on the computer during the process of managing different items. Because of this, Rocketman Management LLC's Team Identifier needs to be whitelisted, or users will be able to turn off the Managed Login Item, removing the ability for RCC to manage the different tools that are deployed. 

<img width="827" height="737" alt="Screenshot 2025-08-03 at 2 24 27 PM" src="https://github.com/user-attachments/assets/1694796a-ba6f-4140-92da-cc6e5e122541" />


In order to enforce the Login Item, create a **Configuration Profile** with the **Managed Login Item** payload enabled, utilizing the Team Identifier of **538U58ZTWN**, like shown below: 

<img width="995" height="848" alt="Screenshot 2025-08-13 at 12 04 28 PM" src="https://github.com/user-attachments/assets/7c8109f0-b1d3-4b4b-ac9b-e093210696a7" />
