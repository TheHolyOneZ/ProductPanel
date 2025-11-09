# ProductPanel
**ProductPanel** is a Discord bot extension that allows you to create and manage panels for users to download products. It includes commands for posting panels, as well as importing and exporting configuration files.
> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)
# ProductPanel

**ProductPanel** is a Discord bot extension that allows you to create and manage panels for users to download products. It includes commands for posting panels, as well as importing and exporting configuration files.

---

## Features and Commands

### Panel Management

- `!productpanel <panelname>`:  
  Posts a specific product download panel into the channel. If no panel name is provided, it shows a list of all available panels and a help message.

- `/productpanel <panel>`:  
  A slash command equivalent to `!productpanel`.

- `!importproductpanel`:  
  Allows you to upload a new `config.yml` file to configure the product panels. The bot will check for missing product directories after the import and notify you.

- `!exportproductpanel`:  
  Sends the current `config.yml` file, allowing you to download and modify it.

---

## Functionality

- **Customizable Panels:**  
  Panels are configured via a `config.yml` file, which allows you to customize the title, description, footer, colors, and more.

- **Product Downloads:**  
  Users can download products by clicking buttons or selecting from a dropdown menu on a panel.

- **Role-Based Access:**  
  Access to download specific products can be restricted to users with a certain role.

- **Download Cooldowns:**  
  A cooldown period can be set to prevent users from downloading the same product too frequently.

- **Download Logging:**  
  The bot logs all downloads to a specified channel, including the user, product name, timestamp, and total download count for that user.

- **Automatic Configuration:**  
  If a `config.yml` file is missing or empty, the bot will automatically generate a template to get you started.
