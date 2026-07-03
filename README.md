# Modern-CGIT Theme
A clean, high-density CSS theme for self-hosted cgit repositories.

## Why I Built This
This project started because I wanted to learn how to build a clean,
modern web interface.
I spent time studying the design patterns of different websites,
looking at how they structure modern dashboards, handle system fonts,
and balance high data density with soft-contrast colors. 

cgit is a great, lightweight tool, but its default look is very dated to me.
Applying modern design lessons like soft rounded panels, subtle drop shadows,
and refined interface components to a dev tool was a great way for me
to practice CSS layouts and UI design.

---

## Previews
![index_preview](./previews/index_preview.png "index_preview")

![commit_preview](./previews/commit_preview.png "commit_preview")

---

## Features
- **System UI Fonts:** Uses defaults like `-apple-system` and `SF Mono`
- **Light Syntax Colors:** Soft, IDE-inspired code highlighting configs
  made for pygments and GNU highlight.
- **Segmented Menu Tabs:** Converts raw navigation tables into neat,
  grouped button strips with active selection states.
- **Minimalist Panel Depth:** Uses soft gray borders and light drop
  shadows to organize containers.
- **Optimized Density:** Preserves the compact index look while tuning
  line heights and padding for better readability.

---

## Installation
Copy the `custom.css` file to your server’s public directory 
(e.g., `/var/www/htdocs/cgit/` or `/usr/share/cgit/`):

```bash
cp custom.css /usr/share/cgit/cgit.css
