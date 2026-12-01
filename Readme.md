<div align="center">

<img src="images/social-preview.png" alt="The Eternal Clock" width="100%">

<br>

**An analog clock whose light, shadows and sound follow your day.**

<br>

[![Live demo](https://img.shields.io/badge/Live_demo-open_the_clock-d6f32f?style=for-the-badge&logo=githubpages&logoColor=1a1a1a)](https://mc-mc88.github.io/ETERNAL-CLOCK-MC88/)
[![HTML5](https://img.shields.io/badge/HTML5-ff8b8b?style=for-the-badge&logo=html5&logoColor=1a1a1a)](#)
[![CSS3](https://img.shields.io/badge/CSS3-7bc4ff?style=for-the-badge&logo=css3&logoColor=1a1a1a)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-fbd24c?style=for-the-badge&logo=javascript&logoColor=1a1a1a)](#)
[![Dependencies](https://img.shields.io/badge/Dependencies-0-d6f32f?style=for-the-badge)](#)
[![PWA](https://img.shields.io/badge/PWA-installable-7bc4ff?style=for-the-badge&logo=pwa&logoColor=1a1a1a)](#-quick-start)
[![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-1a1a1a?style=for-the-badge)](LICENSE)

</div>

<img src="images/divider.svg" alt="" width="100%">

## 📸 Preview

<table>
<tr>
<td align="center" width="33%"><img src="images/placeholder.svg" alt="Day" width="100%"><br><sub><b>Day</b></sub></td>
<td align="center" width="33%"><img src="images/placeholder.svg" alt="Golden hour" width="100%"><br><sub><b>Golden hour</b></sub></td>
<td align="center" width="33%"><img src="images/placeholder.svg" alt="Night" width="100%"><br><sub><b>Night</b></sub></td>
</tr>
</table>

<img src="images/divider.svg" alt="" width="100%">

## ✨ Features

| | |
|---|---|
| 🕰️ **Analog clock** | Drawn on canvas. The second hand ticks with a small bounce, like a quartz movement. |
| ☀️ **Light that follows the sun** | Warm light and shadows move across the clock from 6:00 to 18:00, and the room dims at night. |
| 📅 **Days counter** | Counts the days since any date. Change it with a link, no code editing. |
| 🔔 **Real chimes** | Strikes the hour like an old clock, with a deeper bell at noon and midnight. It is scheduled on the audio clock, so it still rings from a background tab. |
| 🔇 **Sound control** | One tap to mute. Your choice is remembered. |
| 🖥️ **Desk mode** | Fullscreen with the screen kept awake. Ideal for a spare phone or tablet. |
| 📱 **Installable** | Add it to your home screen and use it offline. |
| ♿ **Accessible** | Announces the time to screen readers and respects reduced motion. |

<img src="images/divider.svg" alt="" width="100%">

## 🚀 Quick start

1. **Try it locally.** Open `index.html` in any modern browser.
2. **Make it yours.** Add parameters to the address:

| Parameter | Example | Effect |
|---|---|---|
| `start` | `?start=2026-08-21` | Date to count from, as `YYYY-MM-DD` |
| `label` | `&label=Days+since+we+met` | Text above the counter |
| `name` | `&name=Our+Clock` | Replaces the script name on the dial |

3. **Install it.** Host the folder over HTTPS (GitHub Pages works), open the link on your phone, then choose *Add to Home screen*.
4. **Use it as a desk clock.** Tap the corner button for fullscreen with the screen kept awake.

```
Eternal-Clock/
├── index.html
├── manifest.json
├── sw.js
└── images/
```

<img src="images/divider.svg" alt="" width="100%">

## ❓ FAQ

<details>
<summary><b>Why is there no sound at first?</b></summary>
<br>
Browsers block audio until you interact with the page. Tap anywhere once, and use the speaker button to mute.
</details>

<details>
<summary><b>Which time does it use?</b></summary>
<br>
Your device's local time. The sun model is simplified: light rises at 6:00 and sets at 18:00 everywhere, whatever the season.
</details>

<details>
<summary><b>Does it work offline?</b></summary>
<br>
Yes. After your first visit to the hosted or installed app, it runs without a connection, and the fonts are cached once loaded.
</details>

<details>
<summary><b>Does it collect any data?</b></summary>
<br>
No. Nothing is sent anywhere. Only your sound preference is stored on your device.
</details>

<img src="images/divider.svg" alt="" width="100%">

## 🤝 Contributing

Ideas and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started, and see what changed in the [CHANGELOG](CHANGELOG.md).

<img src="images/divider.svg" alt="" width="100%">

## 📞 Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-mohamed005cheikh@gmail.com-d14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamed005cheikh@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-+222_30_72_64_75-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/22230726475)
[![GitHub](https://img.shields.io/badge/GitHub-MC--MC88-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MC-MC88)

<br>

*Simple. Quiet. Precise.*

## 📄 License

<sub>CC BY-NC-SA 4.0 · © 2026 Mohamed Cheikh, MC88 · <a href="LICENSE">License</a></sub>

</div>
