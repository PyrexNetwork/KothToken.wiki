<html>
<body>
<p><img src="https://cdn.discordapp.com/attachments/1206908041912385536/1341870518675963975/WikiForGithub.png?ex=67b791ce&amp;is=67b6404e&amp;hm=e1a06dc2048b79d1adaafa7441b9aea07f3678bd552d41d59ae34a8b320d389b&amp;" alt="pyrextoken Wiki"></p>
<h2>📌 Introduction</h2>
<p><strong>pyrextoken</strong> is a custom plugin designed for Minecraft servers running version <strong>1.18.2</strong>. This plugin introduces a <strong>Koth Token System</strong>, allowing players to earn and use tokens. These tokens can be used in shops or as a currency alternative. The plugin is <strong>fully open-source</strong> and <strong>free to use</strong>.</p>
<p>🌍 <strong>Spigot Resource Page:</strong> <a href="https://www.spigotmc.org/resources/pyrextoken.122685/">PyrexToken on Spigot</a></p>
<p>🔗 <strong>GitHub Repository:</strong> <a href="https://github.com/PyrexNetwork/pyrextoken">PyrexToken on GitHub</a></p>
<h2>📥 Installation</h2>
<ol>
<li>Download the latest <strong>pyrextoken.jar</strong> from the <a href="https://www.spigotmc.org/resources/pyrextoken.122685/">Spigot</a> page.</li>
<li>Place the <strong>pyrextoken.jar</strong> file into your server's <code inline="">plugins/</code> folder.</li>
<li>Restart your server to generate the <strong>config.yml</strong> file.</li>
<li>(Dependency) Install <strong>PlaceholderAPI</strong> to enable placeholders.</li>
<li>Configure the plugin by editing the <code inline="">config.yml</code> in <code inline="">plugins/pyrextoken/</code>.</li>
<li>Use /pyrextoken reload for changes to take effect.</li>
</ol>
<h2>⚙️ Features</h2>
<p>✅ <strong>Token System</strong> – Players can earn, check, and spend Koth Tokens.
✅ <strong>PlaceholderAPI Support</strong> – Use placeholders in scoreboards and other plugins.
✅ <strong>Multiple Storage Options</strong> – File-based storage with <strong>MySQL support coming soon</strong>.
✅ <strong>Admin Commands &amp; Permissions</strong> – Granular control over who can modify tokens.
✅ <strong>Reload Command</strong> – Quickly apply changes from <code inline="">config.yml</code> without restarting.
✅ <strong>Help Menu</strong> – Players get a structured help menu when using <code inline="">/pyrextoken</code>.
✅ <strong>Open Source</strong> – Community contributions are welcome!</p>
<h2>🔧 Commands &amp; Usage</h2>

Command | Description | Permission
-- | -- | --
/pyrextoken help | Displays the help menu | N/A
/pyrextoken balance | Check your current token balance | N/A
/pyrextoken add <player> <amount> | Add tokens to a player | pyrextoken.admin.manage
/pyrextoken remove <player> <amount> | Remove tokens from a player | pyrextoken.admin.manage
/pyrextoken set <player> <amount> | Set a player’s token balance | pyrextoken.admin.manage
/pyrextoken reload | Reloads the plugin configuration | pyrextoken.admin.reload
/pyrextoken version | Shows the plugin version | N/A


## 🛠 Configuration (config.yml)

The plugin provides customizable settings in **config.yml** located at `plugins/pyrextoken/`.

### Storage Mode

```yaml
storage_mode: "file" # Options: file, mysql
file_storage:
  directory: "plugins/PyrexToken/data"
  file_name: "saveddata.dat"
mysql:
  host: "localhost"
  port: "3306"
  database: "pyrextoken_db"
  username: "root"
  password: "password"
```

## 📌 PlaceholderAPI Support

The plugin integrates with **PlaceholderAPI**, allowing placeholders in scoreboards, holograms, and other compatible plugins.

| Placeholder                    | Description                            |
| ------------------------------ | -------------------------------------- |
| `%pyrextoken_koth_token_value%` | Displays a player’s Koth Token balance |

### Example Usage (Scoreboard)

```yaml
scoreboard:
  title: "&6Koth Stats"
  lines:
    - "&eTokens: %pyrextoken_token_value%"
```

## 📌 Permissions

| Permission               | Description                                            |
| -----------------        | ------------------------------------------------------ |
| `pyrextoken.admin.manage` | Allows access to all admin commands (add, remove, set) |
| `pyrextoken.admin.reload` | Allows to reload the plugin without an issue.          |

## 📌 Future Updates

- ✅ **MySQL Support** (Coming soon)
- ✅ **Multi-language Support** (Coming soon)
- ✅ **More Customization Options**

## ❓ Support & Contributions

Have questions or suggestions? Feel free to **open an issue** on [[GitHub](https://github.com/PyrexNetwork/PyrexToken/issues)](https://github.com/PyrexNetwork/PyrexToken/issues) or join the **Spigot discussion**.

👨‍💻 Contributions are welcome! Fork the repository and submit a pull request.

---

📢 *Stay tuned for updates! 🚀*































































































