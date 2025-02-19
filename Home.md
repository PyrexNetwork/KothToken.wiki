<html>
<body>
<!--StartFragment--><html><head></head><body><h1>KothToken Wiki</h1>
<h1>![](https://cdn.discordapp.com/attachments/1206908041912385536/1341870518675963975/WikiForGithub.png?ex=67b791ce&is=67b6404e&hm=e1a06dc2048b79d1adaafa7441b9aea07f3678bd552d41d59ae34a8b320d389b&)</h1>
<h2>📌 Introduction</h2>
<p><strong>KothToken</strong> is a custom plugin designed for Minecraft servers running version <strong>1.18.2</strong>. This plugin introduces a <strong>Koth Token System</strong>, allowing players to earn and use tokens. These tokens can be used in shops or as a currency alternative. The plugin is <strong>fully open-source</strong> and <strong>free to use</strong>.</p>
<p>🌍 <strong>Spigot Resource Page:</strong> <a href="https://www.spigotmc.org/resources/kothtoken.122685/">KothToken on Spigot</a></p>
<p>🔗 <strong>GitHub Repository:</strong> <a href="https://github.com/PyrexNetwork/KothToken">KothToken on GitHub</a></p>
<h2>📥 Installation</h2>
<ol>
<li>Download the latest <strong>KothToken.jar</strong> from the <a href="https://github.com/PyrexNetwork/KothToken/releases">Releases</a> page.</li>
<li>Place the <strong>KothToken.jar</strong> file into your server's <code inline="">plugins/</code> folder.</li>
<li>Restart your server to generate the <strong>config.yml</strong> file.</li>
<li>(Optional) Install <strong>PlaceholderAPI</strong> to enable placeholders.</li>
<li>Configure the plugin by editing the <code inline="">config.yml</code> in <code inline="">plugins/KothToken/</code>.</li>
<li>Reload or restart your server for changes to take effect.</li>
</ol>
<h2>⚙️ Features</h2>
<p>✅ <strong>Token System</strong> – Players can earn, check, and spend Koth Tokens.
✅ <strong>PlaceholderAPI Support</strong> – Use placeholders in scoreboards and other plugins.
✅ <strong>Multiple Storage Options</strong> – File-based storage with <strong>MySQL support coming soon</strong>.
✅ <strong>Admin Commands &amp; Permissions</strong> – Granular control over who can modify tokens.
✅ <strong>Reload Command</strong> – Quickly apply changes from <code inline="">config.yml</code> without restarting.
✅ <strong>Help Menu</strong> – Players get a structured help menu when using <code inline="">/kothtoken</code>.
✅ <strong>Open Source</strong> – Community contributions are welcome!</p>
<h2>🔧 Commands &amp; Usage</h2>

Command | Description | Permission
-- | -- | --
/kothtoken | Displays the help menu | N/A
/kothtoken balance | Check your current token balance | N/A
/kothtoken add <player> <amount> | Add tokens to a player | kothtoken.admin
/kothtoken remove <player> <amount> | Remove tokens from a player | kothtoken.admin
/kothtoken set <player> <amount> | Set a player’s token balance | kothtoken.admin
/kothtoken reload | Reloads the plugin configuration | kothtoken.admin
/kothtoken version | Shows the plugin version | N/A


<h2>📌 Future Updates</h2>
<ul>
<li>✅ <strong>MySQL Support</strong> (Coming soon)</li>
<li>✅ <strong>Multi-language Support</strong> (Coming soon)</li>
<li>✅ <strong>More Customization Options</strong></li>
</ul>
<h2>❓ Support &amp; Contributions</h2>
<p>Have questions or suggestions? Feel free to <strong>open an issue</strong> on <a href="https://github.com/PyrexNetwork/KothToken/issues">GitHub</a> or join the <strong>Spigot discussion</strong>.</p>
<p>👨‍💻 Contributions are welcome! Fork the repository and submit a pull request.</p>
<hr>
<p>📢 <em>Stay tuned for updates! 🚀</em></p></body></html><!--EndFragment-->
</body>
</html># KothToken Wiki

## 📌 Introduction

**KothToken** is a custom plugin designed for Minecraft servers running version **1.18.2**. This plugin introduces a **Koth Token System**, allowing players to earn and use tokens. These tokens can be used in shops or as a currency alternative. The plugin is **fully open-source** and **free to use**.

🌍 **Spigot Resource Page:** [[KothToken on Spigot](https://www.spigotmc.org/resources/kothtoken.122685/)](https://www.spigotmc.org/resources/kothtoken.122685/)

🔗 **GitHub Repository:** [[KothToken on GitHub](https://github.com/PyrexNetwork/KothToken)](https://github.com/PyrexNetwork/KothToken)

## 📥 Installation

1. Download the latest **KothToken.jar** from the [[Releases](https://github.com/PyrexNetwork/KothToken/releases)](https://github.com/PyrexNetwork/KothToken/releases) page.
2. Place the **KothToken.jar** file into your server's `plugins/` folder.
3. Restart your server to generate the **config.yml** file.
4. (Optional) Install **PlaceholderAPI** to enable placeholders.
5. Configure the plugin by editing the `config.yml` in `plugins/KothToken/`.
6. Reload or restart your server for changes to take effect.

## ⚙️ Features

✅ **Token System** – Players can earn, check, and spend Koth Tokens.
✅ **PlaceholderAPI Support** – Use placeholders in scoreboards and other plugins.
✅ **Multiple Storage Options** – File-based storage with **MySQL support coming soon**.
✅ **Admin Commands & Permissions** – Granular control over who can modify tokens.
✅ **Reload Command** – Quickly apply changes from `config.yml` without restarting.
✅ **Help Menu** – Players get a structured help menu when using `/kothtoken`.
✅ **Open Source** – Community contributions are welcome!

## 🔧 Commands & Usage

| Command                               | Description                      | Permission        |
| ------------------------------------- | -------------------------------- | ----------------- |
| `/kothtoken help`                     | Displays the help menu           | N/A               |
| `/kothtoken balance`                  | Check your current token balance | N/A               |
| `/kothtoken add <player> <amount>`    | Add tokens to a player           | `kothtoken.admin` |
| `/kothtoken remove <player> <amount>` | Remove tokens from a player      | `kothtoken.admin` |
| `/kothtoken set <player> <amount>`    | Set a player’s token balance     | `kothtoken.admin` |
| `/kothtoken reload`                   | Reloads the plugin configuration | `kothtoken.admin` |
| `/kothtoken version`                  | Shows the plugin version         | N/A               |

## 🛠 Configuration (config.yml)

The plugin provides customizable settings in **config.yml** located at `plugins/KothToken/`.

### Storage Mode

```yaml
storage_mode: "file" # Options: file, mysql
file_storage:
  directory: "plugins/KothToken/data"
  file_name: "saveddata.dat"
mysql:
  host: "localhost"
  port: "3306"
  database: "kothtoken_db"
  username: "root"
  password: "password"
```

## 📌 PlaceholderAPI Support

The plugin integrates with **PlaceholderAPI**, allowing placeholders in scoreboards, holograms, and other compatible plugins.

| Placeholder                    | Description                            |
| ------------------------------ | -------------------------------------- |
| `%kothtoken_koth_token_value%` | Displays a player’s Koth Token balance |

### Example Usage (Scoreboard)

```yaml
scoreboard:
  title: "&6Koth Stats"
  lines:
    - "&eTokens: %kothtoken_koth_token_value%"
```

## 📌 Permissions

| Permission        | Description                                                    |
| ----------------- | -------------------------------------------------------------- |
| `kothtoken.admin` | Allows access to all admin commands (add, remove, set, reload) |

## 📌 Future Updates

- ✅ **MySQL Support** (Coming soon)
- ✅ **Multi-language Support** (Coming soon)
- ✅ **More Customization Options**

## ❓ Support & Contributions

Have questions or suggestions? Feel free to **open an issue** on [[GitHub](https://github.com/PyrexNetwork/KothToken/issues)](https://github.com/PyrexNetwork/KothToken/issues) or join the **Spigot discussion**.

👨‍💻 Contributions are welcome! Fork the repository and submit a pull request.

---

📢 *Stay tuned for updates! 🚀*