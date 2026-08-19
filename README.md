# Social Profile Card Generator

A frontend tool that generates realistic, platform-styled profile cards for mockups, portfolios, landing pages, and demos — no real accounts or APIs involved.

![Social Profile Card Generator Screenshot](screenshot.png)

## Why I built this

I needed placeholder social profile cards for a mockup and got tired of hunting for fake screenshots online. So I built a tool that generates them on the fly — styled to match the real look of each platform, fully customizable, and exportable in multiple formats.

## Features

- **10 platforms supported** — Instagram, Twitter/X, Facebook, LinkedIn, TikTok, YouTube, GitHub, Discord, Snapchat, Spotify
- **Authentic platform styling** — each card matches the real design language (colors, layout, fonts, icons) of its platform
- **Customizable fields** — display name, username, bio, follower/following counts, avatar
- **Verified badge toggle**
- **Multiple card sizes** — Card, Square, Story, Banner
- **Custom accent color** — override platform defaults
- **Random data generator** — instantly fill realistic demo content
- **Export options:**
  - Download as PNG
  - Download as PDF
  - Copy the card's HTML + CSS code directly (for developers who want to reuse it)
- **Dark/light theme toggle**
- **Fully responsive**

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (no frameworks)
- [html2canvas](https://html2canvas.hertzen.com/) for PNG export
- [jsPDF](https://github.com/parallax/jsPDF) for PDF export

## Getting Started

No build step required — this is a static frontend project.

```bash
git clone https://github.com/Salmanking78600/social-profile-card-generator.git
cd social-profile-card-generator
```

Then just open `index.html` in your browser.

## Usage

1. Select a platform from the sidebar
2. Fill in the profile details (or hit "Random Data" for instant demo content)
3. Customize size, accent color, and badges as needed
4. Export as PNG, PDF, or copy the code directly into your own project

## Roadmap

- [ ] Banner/cover image upload
- [ ] Persona presets (Tech Influencer, Founder, Gamer, etc.)
- [ ] Location and website fields
- [ ] Toast notifications on export

## Contributing

Found a bug or want to add a platform? Feel free to fork this repo and submit a pull request, or open an issue.

## License

MIT — free to use, modify, and build on.

## Author

Built by [Salman](https://github.com/Salmanking78600) — CS student and full-stack developer.