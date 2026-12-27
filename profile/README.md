<div align="center">

<img src="icon.png" width="140" alt="Patrolon">

<h1>Patrolon</h1>

<h3>Your infrastructure. Always on patrol.</h3>

<p><b>The premium monitoring tool you have been dreaming of.</b><br>Self hosted, beautifully designed, and entirely yours.</p>

<p>
  <a href="https://patrolon.dev"><img src="https://img.shields.io/badge/🌐_patrolon.dev-3DD6A3?style=for-the-badge" alt="patrolon.dev"></a>
  <img src="https://img.shields.io/badge/self_hosted-0B0F14?style=for-the-badge" alt="self hosted">
  <img src="https://img.shields.io/badge/read_only_by_design-0B0F14?style=for-the-badge" alt="read only by design">
</p>

<img src="panel.png" width="260" alt="Patrolon dashboard">&nbsp;&nbsp;&nbsp;<img src="ups.png" width="260" alt="Patrolon UPS details">

</div>

## ✨ Why Patrolon

| | |
|---|---|
| 📱 **Your homelab in your pocket** | Arrange widgets into your own dashboard: health rings, availability, containers, disks, UPS and more |
| 🚨 **Know before your family does** | Incidents open and close on their own and reach you through ntfy, webhook, Telegram or native push |
| 🔒 **Watch only** | No start, stop, restart or deploy. The Docker socket sits behind a read only proxy |
| 🏠 **Yours** | Runs on your own hardware. No account, no cloud dashboard, your data stays with you |
| 🔐 **Paired, not logged in** | Scan a QR code. Each phone gets its own key and can be revoked at any time |
| 🔋 **Power aware** | Battery, load, runtime and voltage from any UPS that speaks NUT |

## 🧭 How it fits together

```mermaid
flowchart LR
    A["🐧 Agent"] --> C["🧠 Core"]
    D["🛡️ Docker proxy"] --> A
    T["🗄️ TrueNAS agent"] --> C
    U["🔋 UPS via NUT"] --> C
    C --> M["📱 Mobile app"]
    C --> W["🖥️ Admin page"]
    C -. "encrypted push" .-> M
```

## 📦 Repositories

| Repository | What it is |
|---|---|
| 🧠 [core](https://github.com/patrolon/patrolon-core) | The server: collects, evaluates, notifies |
| 🐧 [agent linux](https://github.com/patrolon/patrolon-agent-linux) | Reads your Linux machines |
| 🛡️ [dockerproxy](https://github.com/patrolon/patrolon-dockerproxy) | Read only gate in front of the Docker socket |
| 🗄️ [agent truenas](https://github.com/patrolon/patrolon-agent-truenas) | Reads TrueNAS pools and disks |
| 📱 mobile | The app with your widgets. Closed source |
| 🖥️ [admin](https://github.com/patrolon/patrolon-admin) | Pair devices and manage connections |
| 📜 [protocol](https://github.com/patrolon/patrolon-protocol) | The shared contract |

Core, the admin page, the agents and the Docker proxy are AGPL-3.0-or-later, the protocol is Apache-2.0. The mobile app and the push relay (coming soon) are closed source.

The "Patrolon" name and logo belong to Orkun KARAKUŞ. Derived products must use a different name and logo.

<br>

## 👨‍💻 Author

<div align="center">

<a href="https://orkunkarakus.com">
  <img src="author.svg" width="100%" alt="Designed and built by Orkun KARAKUŞ">
</a>

<br/>

<p>
  <a href="https://orkunkarakus.com"><img src="https://img.shields.io/badge/🌍_orkunkarakus.com-3DD6A3?style=for-the-badge" alt="orkunkarakus.com"></a>
</p>

</div>
