<p align="center">
  <img src="assets/header.svg" width="100%" alt="Stefan Petrović, Founder and CEO of Anstrive Digital Studio. I design and build websites for startups and brands, and fast, reliable software for Windows.">
</p>

<p align="center">
  <a href="https://anstrive.com"><img alt="Website: anstrive.com" src="https://img.shields.io/badge/Website-anstrive.com-19E3FF?style=for-the-badge&labelColor=0B0E1A"></a>
  <a href="https://www.linkedin.com/in/stefan-petrovi%C4%87-6b6500236/"><img alt="LinkedIn: Stefan Petrović" src="https://img.shields.io/badge/LinkedIn-Stefan%20Petrovi%C4%87-6FB8FF?style=for-the-badge&labelColor=0B0E1A"></a>
  <a href="mailto:team@anstrive.com"><img alt="Email: team@anstrive.com" src="https://img.shields.io/badge/Email-team%40anstrive.com-2EE59D?style=for-the-badge&labelColor=0B0E1A"></a>
</p>

## About

I'm Stefan Petrović, founder and CEO of **[Anstrive Digital Studio](https://anstrive.com)**, a web design and development studio. We help startups and brands go from the first conversation to a launched website. That covers strategy, UI/UX and design systems, the build itself, and a complete setup with domain, business email, hosting and security, so every site goes live optimized, secure and ready to grow.

Alongside client work, I build software of my own. **[avgstef Control Center](https://github.com/avgstef/control-center)** is my open-source Windows app for tuning, updating and maintaining a PC, written in C# and .NET, where every change can be previewed and undone.

## What I do

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Web design &amp; development</b><br>
      <sub>Anstrive Digital Studio · Founder &amp; CEO</sub>
      <ul>
        <li>Websites for startups, brands and growing businesses</li>
        <li>Strategy, research, UI/UX, prototyping and design systems</li>
        <li>Custom design and motion, optimized for mobile</li>
        <li>Domain, business email, SEO basics, hosting and security, ready for launch</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>Software development</b><br>
      <sub>Independent · open source on GitHub</sub>
      <ul>
        <li>Windows desktop apps in C#, .NET 10 and WPF</li>
        <li>Deep system integration: WMI, registry, Win32, COM, WinGet and Windows Update</li>
        <li>Safe by design: every change previewed, verified and undoable</li>
        <li>Tested and documented: 309 automated tests and 18 documents</li>
      </ul>
    </td>
  </tr>
</table>

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## Selected work

### Anstrive Digital Studio

<a href="https://anstrive.com">
  <img src="assets/card-anstrive.svg" width="100%" alt="Anstrive Digital Studio, my company. Websites for startups and brands, from first call to launch: strategy and research, UI/UX and prototyping, design systems, and a launch-ready setup with domain, business email, hosting and security.">
</a>

A web design and development studio for startups and brands that want a professional site without the usual friction. A project runs in three steps: a call, your details, your launch.

<p align="center">
  <b>Recent work:</b>&nbsp;
  <a href="https://aurionservice.framer.website/">Aurion</a> &nbsp;·&nbsp;
  <a href="https://humant.framer.website/">Humant</a> &nbsp;·&nbsp;
  <a href="https://pixelstd.framer.website/">Pixel Studio</a> &nbsp;·&nbsp;
  <a href="https://anstrive.com"><b>anstrive.com</b></a>
</p>

### avgstef Control Center

<a href="https://github.com/avgstef/control-center">
  <img src="assets/card-control-center.svg" width="100%" alt="avgstef Control Center, my open-source Windows app: 105 tweaks in 17 categories, 9 modules, 309 tests, 33.6k lines of C#. Every change is previewed, backed up, confirmed, verified and undoable.">
</a>

One app that replaces the many separate tools people use to look after a Windows PC: optimization, gaming, apps and updates, drivers, maintenance, debloating, hardware monitoring, recovery and personalization. Every change is previewed, confirmed and can be undone.

<p align="center">
  <a href="https://github.com/avgstef/control-center"><b>Repository</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/avgstef/control-center/releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/avgstef/control-center/blob/main/CHANGELOG.md"><b>Changelog</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/avgstef/control-center/tree/main/documentation"><b>Documentation</b></a>
</p>

<details>
<summary><b>Modules, architecture and release history</b></summary>
<br>

<table>
  <tr>
    <td width="33%" valign="top"><b>Optimization</b><br><sub>105 tweaks in 17 categories with Power Saver, Balanced, Gaming and Extreme Performance presets.</sub></td>
    <td width="33%" valign="top"><b>Gaming</b><br><sub>Finds games from 8 launchers. Game Boost, display, network and controller checks, session reports.</sub></td>
    <td width="33%" valign="top"><b>Apps &amp; Updates</b><br><sub>WinGet install and updates with pinning, plus Windows and driver updates, a queue and full history.</sub></td>
  </tr>
  <tr>
    <td valign="top"><b>Drivers</b><br><sub>Versions, dates and hardware IDs, problem devices explained, one-click backup.</sub></td>
    <td valign="top"><b>Maintenance</b><br><sub>Preview-first cleanup, startup apps, a large-file finder and cleanup reminders.</sub></td>
    <td valign="top"><b>Debloating</b><br><sub>Remove preinstalled apps safely; protected system apps can't be picked, removed apps can be restored.</sub></td>
  </tr>
  <tr>
    <td valign="top"><b>Hardware Monitor</b><br><sub>Live CPU, memory, GPU and network graphs, drive health and alerts.</sub></td>
    <td valign="top"><b>Recovery</b><br><sub>Restore points, registry and driver backups, configuration snapshots, one place to undo everything.</sub></td>
    <td valign="top"><b>Personalization</b><br><sub>Theme, taskbar, Start, File Explorer and wallpaper as profiles you can export.</sub></td>
  </tr>
</table>

Six projects with a clear direction of dependencies. The core targets plain .NET 10 with no WPF or Windows APIs, so its rules can be tested on their own.

```mermaid
flowchart TB
    app["<b>avgstef.App</b><br/>WPF · MVVM · 21 views"]
    modules["<b>avgstef.Modules</b><br/>tweak engine · gaming · cleanup · debloat · recovery"]
    infra["<b>avgstef.Infrastructure</b><br/>SQLite change journal · settings · logging"]
    win["<b>avgstef.WindowsIntegration</b><br/>WMI · registry · WinGet · Windows Update"]
    res["<b>avgstef.Resources</b><br/>themes · custom controls"]
    core["<b>avgstef.Core</b><br/>models and rules · platform-neutral"]
    tests["<b>309 xUnit tests</b><br/>unit + integration"]

    app --> modules & infra & win & res
    modules --> core
    infra --> core
    win --> core
    tests -.-> app

    classDef orange fill:#1a1208,stroke:#FF7A1A,color:#ffffff
    classDef cyan fill:#071a1f,stroke:#19E3FF,color:#ffffff
    classDef purple fill:#130e22,stroke:#9B6BFF,color:#ffffff
    classDef green fill:#08190f,stroke:#2EE59D,color:#ffffff
    class app orange
    class modules,infra,win,res cyan
    class core purple
    class tests green
```

| Release | What shipped |
|---|---|
| **Phase 1–4** | Foundation, system detection, software manager, optimization and debloating |
| **Phase 5–8** | Recovery, Personalization, Updates and monitoring, Maintenance *(written, verification pending)* |
| **v1.0** | 52 expert tweaks, each with its own caution |
| **v1.1** | The Gaming page, and Apps &amp; Updates in one place |
| **v1.2** | Glass redesign and a true full screen |
| **v1.3** | Cleaner, simpler pages |

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## How I work

<table>
  <tr>
    <td width="33%" valign="top"><b>Clear, hassle-free delivery</b><br><sub>A simple three-step process: a call, your details, your launch.</sub></td>
    <td width="33%" valign="top"><b>Launch-ready, not just designed</b><br><sub>Domain, business email, hosting and security are part of the job, not an afterthought.</sub></td>
    <td width="33%" valign="top"><b>Built to grow</b><br><sub>Sites that go live optimized, secure and mobile-ready, with room to grow with the brand.</sub></td>
  </tr>
  <tr>
    <td valign="top"><b>Preview, confirm, undo</b><br><sub>In my software nothing changes without being shown first, and everything can be rolled back.</sub></td>
    <td valign="top"><b>No made-up numbers</b><br><sub>If a value can't be measured, the software says so instead of guessing.</sub></td>
    <td valign="top"><b>Tested before it ships</b><br><sub>Every phase has to build, pass its tests and launch before the next one starts.</sub></td>
  </tr>
</table>

## Toolbox

<p align="center">
  <img src="assets/toolbox.svg" width="100%" alt="Design: strategy and research, UI/UX and prototyping, design systems, motion and animation. Web: Framer, mobile-optimized builds, SEO basics, domains, email and hosting. Software: C# and .NET 10, WPF and XAML with MVVM, SQLite, xUnit testing. Windows: WMI hardware queries, Win32 and P/Invoke, WinGet and AppX, PowerShell.">
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## Contact

<p align="center">
  <a href="https://anstrive.com"><img src="assets/btn-website.svg" width="195" alt="anstrive.com"></a>
  <a href="https://www.linkedin.com/in/stefan-petrovi%C4%87-6b6500236/"><img src="assets/btn-linkedin.svg" width="195" alt="LinkedIn"></a>
  <a href="mailto:team@anstrive.com"><img src="assets/btn-email.svg" width="195" alt="Email team@anstrive.com"></a>
  <a href="https://www.instagram.com/p_ssteff"><img src="assets/btn-instagram.svg" width="195" alt="Instagram"></a>
</p>

<a href="mailto:team@anstrive.com">
  <img src="assets/footer.svg" width="100%" alt="Have a project in mind? Let's talk. team@anstrive.com · anstrive.com">
</a>
