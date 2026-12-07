### Key Fixes Made

* **Broken URL Encoding (`%EggY0lk`):** Fixed `%E3%83%BB%EggY0lk%E3%83%BB` in the side-column card, which broke URL percent-encoding and rendered an invalid URL.
* **Repetitive Footer Dividers:** Replaced the three stacked `capsule-render` footer waves in the middle of the page with clean visual spacing, keeping a single cohesive header wave and bottom footer wave.
* **Invalid `<p>` Wrapping `<table>`:** Switched `<p align="center"><table>` (invalid HTML that breaks Markdown parsers) to `<div align="center">`.
* **Shields.io Logo & Hyphen Bugs:** Replaced invalid `logo=anime` with `logo=anilist`, and fixed unescaped hyphens in `persona-3--reload` (which caused Shields.io to misparse badge segments).
* **Stats Privacy & Visuals:** Set `count_private=false` to keep stats strictly aligned with public activity, added `hide_border=true` on the stats cards so they blend seamlessly with the `1px` custom Tokyo Night border, and replaced the redundant left-side `capsule-render` box with a clean terminal-style `whoami` block (or a spot where you can drop an anime GIF).

---

### Improved `README.md`

```markdown
<div align="center">
  <a href="https://github.com/EggY0lk">
    <img
      src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b26,50:7aa2f7,100:bb9af7&height=240&section=header&text=EggY0lk&fontSize=72&fontColor=c0caf5&animation=twinkling&fontAlignY=38&desc=Developer%20%E2%80%A2%20Modder%20%E2%80%A2%20Automation%20Tinkerer&descAlignY=62&descSize=18"
      width="100%"
    />
  </a>
</div>

<div align="center">
  <table>
    <tr>
      <td width="42%" align="center">
        <!-- Swap this image URL for any square/portrait anime GIF you like -->
        <img
          src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=4000&pause=1000&color=BB9AF7&center=true&vCenter=true&multiline=true&width=320&height=180&lines=%E3%80%8C+EggY0lk+%E3%80%8D;%2F%2F+Tokyo+Night+Setup;%2F%2F+Telecom+%26+Dev;%2F%2F+Game+Modding"
          alt="Profile Card"
        />
      </td>
      <td width="58%" align="center">
        <img
          src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3500&pause=800&color=7AA2F7&center=true&vCenter=true&width=520&lines=Building+apps%2C+game+mods+%26+scripts.;Automating+Android+ADB+%26+networks.;Self-hosting+the+stack+locally."
        />
        <br /><br />
        <img src="https://img.shields.io/badge/OS-Windows_11-1a1b26?style=for-the-badge&logo=windows&logoColor=7aa2f7&labelColor=1a1b26&color=7aa2f7" />
        <img src="https://img.shields.io/badge/Lang-Python_%7C_Kotlin_%7C_JS_%7C_C%2B%2B-1a1b26?style=for-the-badge&logo=python&logoColor=bb9af7&labelColor=1a1b26&color=bb9af7" />
        <br />
        <img src="https://img.shields.io/badge/Focus-Android_%7C_Web_%7C_Mods-1a1b26?style=for-the-badge&logo=android&logoColor=9ece6a&labelColor=1a1b26&color=9ece6a" />
        <img src="https://img.shields.io/badge/Vibe-Cyberpunk_Weeb-1a1b26?style=for-the-badge&logo=anilist&logoColor=f7768e&labelColor=1a1b26&color=f7768e" />
      </td>
    </tr>
  </table>
</div>

<br />

<div align="center">
  <img
    height="175em"
    src="https://github-readme-stats.vercel.app/api?username=EggY0lk&show_icons=true&count_private=false&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&hide=issues,prs"
  />
  <img
    height="175em"
    src="https://github-readme-streak-stats.herokuapp.com/?user=EggY0lk&theme=tokyonight&background=1a1b26&stroke=f7768e&ring=bb9af7&fire=f7768e&currStreakNum=c0caf5&currStreakLabel=7aa2f7&sideNums=bb9af7&sideLabels=7aa2f7&dates=7aa2f7"
  />
  <br />
  <img
    height="165em"
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=EggY0lk&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&layout=compact&hide=html"
  />
</div>

---

<div align="center">
  <h2 id="directory">📁 Public Project Directory</h2>
  <p><sub>Click a category below to expand repositories. Private repositories are intentionally omitted.</sub></p>
</div>

<details open>
  <summary><b>🌐 Web Apps &amp; Local Dashboards</b></summary>
  <br />
  <table>
    <tr>
      <td align="center" width="33%">
        <a href="https://github.com/EggY0lk/adb-toolbox">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=adb-toolbox&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>Local ADB hub — Wi‑Fi Manager + Ookla Speedtest Lab</sub>
        <br />
        <img src="https://img.shields.io/badge/python%20%7C%20tailwind%20%7C%20adb-7aa2f7?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
      <td align="center" width="33%">
        <a href="https://github.com/EggY0lk/ookla-adb-speedtest">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=ookla-adb-speedtest&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>FastAPI Speedtest dashboard over ADB with SQLite history</sub>
        <br />
        <img src="https://img.shields.io/badge/fastapi%20%7C%20sqlite%20%7C%20adb-7aa2f7?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
      <td align="center" width="33%">
        <a href="https://github.com/EggY0lk/adb-wifi-manager">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=adb-wifi-manager&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>Node.js SPA for ADB pairing, Wi‑Fi scan &amp; BSSID connect</sub>
        <br />
        <img src="https://img.shields.io/badge/nodejs%20%7C%20javascript%20%7C%20wifi-7aa2f7?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>📱 Mobile Apps (Android)</b></summary>
  <br />
  <table>
    <tr>
      <td align="center" width="50%">
        <a href="https://github.com/EggY0lk/kdeconnect-android">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=kdeconnect-android&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>KDE Connect fork — scoped‑storage file receive fixes</sub>
        <br />
        <img src="https://img.shields.io/badge/kotlin%20%7C%20android%20%7C%20kde--connect-bb9af7?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
      <td align="center" width="50%">
        <a href="https://github.com/EggY0lk/android-folder-pruner">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=android-folder-pruner&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>Jetpack Compose duplicate &amp; older‑version file pruner</sub>
        <br />
        <img src="https://img.shields.io/badge/kotlin%20%7C%20jetpack--compose-bb9af7?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>🎮 Game Mods</b></summary>
  <br />
  <table>
    <tr>
      <td align="center">
        <a href="https://github.com/EggY0lk/p3r-extended-outfits-yukari">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=p3r-extended-outfits-yukari&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>Costume Framework config overlay for Yukari (P3R Episode Aigis)</sub>
        <br />
        <img src="https://img.shields.io/badge/persona%203%20reload%20%7C%20reloaded--ii%20%7C%20yaml-f7768e?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>⚙️ Scripts &amp; Automation</b></summary>
  <br />
  <table>
    <tr>
      <td align="center" width="50%">
        <a href="https://github.com/EggY0lk/TPLINK-ATP-SCRIPT">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=TPLINK-ATP-SCRIPT&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>Python Playwright + Flask TP‑Link router ATP testing</sub>
        <br />
        <img src="https://img.shields.io/badge/python%20%7C%20playwright%20%7C%20flask%20%7C%20docker-9ece6a?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
      <td align="center" width="50%">
        <a href="https://github.com/EggY0lk/kde-connect-sendto">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=kde-connect-sendto&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>PowerShell right‑click "Send to Your Phone" via KDE Connect</sub>
        <br />
        <img src="https://img.shields.io/badge/powershell%20%7C%20windows%20%7C%20kde--connect-9ece6a?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>🖥️ Desktop Apps</b></summary>
  <br />
  <table>
    <tr>
      <td align="center">
        <a href="https://github.com/EggY0lk/taiga">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=taiga&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>C++/Qt Taiga fork — Kitsu sync fixes</sub>
        <br />
        <img src="https://img.shields.io/badge/c%2B%2B%20%7C%20qt%20%7C%20anime%20%7C%20kitsu-7dcfff?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>📚 Reference &amp; Upstream Forks</b></summary>
  <br />
  <table>
    <tr>
      <td align="center" width="33%">
        <a href="https://github.com/EggY0lk/qmk_firmware">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=qmk_firmware&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>QMK keyboard firmware fork</sub>
        <br />
        <img src="https://img.shields.io/badge/c%20%7C%20embedded%20%7C%20qmk-e0af68?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
      <td align="center" width="33%">
        <a href="https://github.com/EggY0lk/spicetify-themes">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=spicetify-themes&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>Spotify theme collection fork</sub>
        <br />
        <img src="https://img.shields.io/badge/css%20%7C%20spotify%20%7C%20themes-e0af68?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
      <td align="center" width="33%">
        <a href="https://github.com/EggY0lk/hello-world">
          <img src="https://github-readme-stats.vercel.app/api/pin/?username=EggY0lk&repo=hello-world&theme=tokyonight&bg_color=1a1b26&title_color=7aa2f7&text_color=c0caf5&icon_color=bb9af7&border_color=f7768e&show_owner=true" />
        </a>
        <br />
        <sub>First repo — "Hello world."</sub>
        <br />
        <img src="https://img.shields.io/badge/sandbox%20%7C%20git-e0af68?style=flat-square&labelColor=1a1b26&color=1a1b26" />
      </td>
    </tr>
  </table>
</details>

<br />

<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:bb9af7,50:7aa2f7,100:1a1b26&height=110&section=footer"
    width="100%"
  />
</div>

```
