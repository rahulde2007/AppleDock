<h1 align="center">AppleDock</h1>

<p align="center"><strong>An Apple macOS-Inspired Dock Navigation Menu</strong></p>

<p align="center">
  A lightweight, interactive dock interface that brings the familiar feel of the macOS app dock to the browser. Hover over an icon to see it magnify, watch nearby icons respond, and reveal the application name.
</p>

<div align="center">

 [![HTML5](https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-blue?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-yellow?logo=javascript&logoColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

</div>

## Project Preview

<div align="center">

![AppleDock - Apple macOS-inspired Dock Navigation Menu](Images/AppleDock.jpg)

</div>

## About the Project

AppleDock is an Apple macOS-inspired dock navigation interface built with HTML5, CSS3, and Vanilla JavaScript. Its dock responds to mouse hover with smooth icon magnification, subtle enlargement of neighboring icons, and application name tooltips.

The interface is a front-end demonstration. The icons currently use placeholder `href="#"` links and do not open the corresponding applications or websites.

## Key Features

- macOS-inspired dock navigation layout.
- Interactive application icons with hover-based magnification.
- Enlargement of the hovered icon's immediate and secondary neighboring icons.
- Smooth CSS transitions for dock sizing and tooltip changes.
- Application name tooltips shown on hover.
- JavaScript `mouseenter` and `mouseleave` event handling.
- Reusable `toggleSiblingClass()` helper for managing neighboring icon classes.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| HTML5 | Structure and navigation elements. |
| CSS3 | Layout, styling, hover effects, and animations. |
| Vanilla JavaScript | Interactive hover behavior and sibling class management. |

## Project Structure

```text
AppleDock/
├── Images/
│   ├── adobe-illustrator.png
│   ├── adobe-photoshop.png
│   ├── adobe-premierepro.png
│   ├── app-store.png
│   ├── AppleDock.jpg
│   ├── canva.png
│   ├── figma.png
│   ├── loom.png
│   ├── notion.png
│   ├── slack.png
│   ├── spotify.png
│   └── vs-code.png
├── LICENSE
├── README.md
├── index.html
├── script.js
└── style.css
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/rahulde2007/AppleDock.git
cd AppleDock
```

### Open in Visual Studio Code

```bash
code .
```

### Run with VS Code Live Server

1. Install the **Live Server** extension in Visual Studio Code if it is not already installed.
2. Open `index.html`.
3. Right-click in the editor and select **Open with Live Server**.

### Optional: Run a local Python server

From the project root, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## How It Works

The dock's application items are defined in `index.html`. CSS in `style.css` sizes the icons and animates the hovered item, its nearby siblings, and the tooltips.

When the page loads, `script.js` attaches `mouseenter` and `mouseleave` handlers to each dock item. The handlers add or remove the appropriate classes on the hovered item and its neighbors. The reusable `toggleSiblingClass()` helper checks that a sibling exists before changing its class, so items at the ends of the dock are handled safely.

Although `index.html` includes a GSAP CDN script, the dock interaction is implemented with native JavaScript event handling and CSS transitions.

## Current Limitations

- Interaction is mouse-hover based; keyboard and touch accessibility improvements are future enhancements.
- The icon links use `href="#"` placeholders and do not navigate to real applications or websites.
- The dock is a visual front-end demonstration and does not launch applications.

## Future Improvements

- Add keyboard-accessible focus interactions and appropriate accessibility semantics.
- Support touch-friendly interactions on mobile devices.
- Replace placeholder links with configurable destinations.
- Refine responsive behavior for a wider range of screen sizes.

<div align="center">

<h2 align="center">Author</h2>

<p align="center"><strong>RAHUL DE</strong></p>

<h2 align="center">License</h2>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a></p>

<p align="center">Volty is open source and can be used, modified, and distributed under the terms of the <a href="LICENSE">MIT License</a>.</p>

<p align="center"><strong>Created with ❤️ by RAHUL DE</strong></p>

</div>