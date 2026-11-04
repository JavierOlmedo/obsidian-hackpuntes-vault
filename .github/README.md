<div align="center">

# 🛡️ Hackpuntes pentest vault

**An Obsidian vault for pentest, red team and CTF notes, ready to use.**

Templates for boxes and findings, an example box worked from recon to report, and the [Hackpuntes theme](https://github.com/JavierOlmedo/obsidian-hackpuntes-theme) already installed.

[![Stars](https://img.shields.io/github/stars/JavierOlmedo/obsidian-hackpuntes-vault?style=flat-square&color=00e5be)](https://github.com/JavierOlmedo/obsidian-hackpuntes-vault/stargazers)
[![Theme](https://img.shields.io/badge/theme-Hackpuntes-00e5be?style=flat-square&logo=obsidian&logoColor=white)](https://github.com/JavierOlmedo/obsidian-hackpuntes-theme)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/JavierOlmedo/obsidian-hackpuntes-vault/blob/main/LICENSE)

</div>

![The vault open in Obsidian: numbered folders, the Start here note and its outline](assets/vault.png)

## 🚀 Use it

1. Click **Use this template** (or **Code → Download ZIP**) and get the folder on your computer.
2. In Obsidian: *Open folder as vault* and pick that folder.
3. Open **Start here**, then **Theme tour** to see every element of the theme on one page.

The theme is already in `.obsidian/themes/Hackpuntes`. For the palettes and the other options, install the free **Style Settings** plugin (*Settings → Community plugins → Browse*) and open *Style Settings → Hackpuntes*.

## 🗂️ What's inside

```text
├── Start here.md            How the vault works
├── Theme tour.md            Every element of the theme on one page
├── 00_inbox/                Quick notes to sort later
├── 01_recon/                Kraken - recon
├── 02_enum/                 Kraken - web
├── 03_exploit/              Kraken - foothold
├── 04_privesc/              Kraken - root
├── 05_report/               Kraken - findings
├── 06_cheatsheets/          Linux privesc, Active Directory
├── 90_templates/            Box, Finding, Engagement log
└── 99_archive/              Old boxes and attachments
```

**Kraken** is a fictional Linux box that walks through a full engagement: SQL injection in a login, a PHP upload, reused credentials and a wildcard injection in a root backup script. Each note uses the theme the way you would on a real job:

- **Callouts** for each step: `[!recon]`, `[!vuln]`, `[!exploit]`, `[!shell]`, `[!creds]`, `[!flag]`, `[!loot]` and `[!opsec]`.
- **Severity tags** (`#critical`, `#high`, `#medium`, `#low`, `#info`) in the findings table.
- **Checklists** with states like `[!]` important, `[?]` to check, `[/]` in progress and `[-]` out of scope.
- An **attack path** diagram from the first request to root.

The numbered folders get their own color with *Style Settings → Hackpuntes → Color numbered folders*.

## 🧩 Templates

The **Templates** core plugin points to `90_templates`. Create a note and run *Templates: Insert template* from the command palette:

| Template | For |
| -------- | --- |
| **Box** | A new machine: ports, checklist, foothold, privesc, flags and credentials |
| **Finding** | A vulnerability for the report: description, proof of concept and recommendation |
| **Engagement log** | What you did each day, findings and the scans you ran |

## 🎨 Every palette

![The same note in every Hackpuntes palette](https://raw.githubusercontent.com/JavierOlmedo/obsidian-hackpuntes-theme/main/images/palettes.gif)

## ⭐ Like it?

A star on this repo or on the [theme](https://github.com/JavierOlmedo/obsidian-hackpuntes-theme) helps other people find them. Ideas and bugs are welcome in the issues.

## 📜 License

[MIT](https://github.com/JavierOlmedo/obsidian-hackpuntes-vault/blob/main/LICENSE). The theme keeps its own license and the JetBrains Mono font inside it is under the SIL Open Font License 1.1.

<div align="center">
    Made with ❤️ in Spain
</div>
