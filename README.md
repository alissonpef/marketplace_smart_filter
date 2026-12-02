<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Marketplace Smart Filter</h1>

  <p>
    <strong>Chrome Manifest V3 extension that filters, scores, and highlights Facebook Marketplace search results client-side.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

Marketplace Smart Filter injects content scripts into `facebook.com/marketplace/*` pages to evaluate listing cards against keyword rules, price thresholds, and listing history stored in `chrome.storage`. It flags newly seen listings, hides irrelevant or outlier-priced items, and fetches listing descriptions on demand with an internal cache.

The codebase has no runtime build step or external dependencies; pure domain logic (`matcher`, `price`, `history`, `parser`) is decoupled from DOM manipulation so it can be tested directly under Node.js with `jsdom`. Architecture details are documented in [`docs/architecture.md`](docs/architecture.md).

### Built With

- [![JavaScript][javascript-shield]][javascript-url]
- [![Chrome Extensions][chrome-shield]][chrome-url]
- [![Node.js][nodejs-shield]][nodejs-url]
- [![Prettier][prettier-shield]][prettier-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Google Chrome 105+ (or any Chromium-based browser supporting Manifest V3)
- Node.js 18+ (for running tests and linters)

### Installation

```bash
git clone https://github.com/alissonpef/marketplace_smart_filter.git
cd marketplace_smart_filter

# Install dev dependencies for tests and formatting
npm install
```

To load the extension in Chrome:

1. Open `chrome://extensions/`
2. Enable **Developer mode**
3. Click **Load unpacked** and select the cloned `marketplace_smart_filter` directory

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

```bash
# Run unit and DOM tests using Node test runner
npm test

# Check formatting and comment rules
npm run lint

# Format code with Prettier
npm run format
```

Use `Alt+Shift+F` (or the extension popup) on any Facebook Marketplace search page to toggle the filter panel and configure rules via the options page.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── docs/                   # Architecture documentation and ADRs
├── icons/                  # Extension icons (16px, 48px, 128px)
├── options/                # Extension options page
├── popup/                  # Toolbar popup UI
├── src/
│   ├── content/            # DOM observer, sorter, highlighter, and overlay panel
│   ├── core/               # Pure filtering, pricing, and history logic
│   ├── descriptions/       # Listing description fetcher, parser, and cache
│   └── background.js       # Manifest V3 service worker
├── tests/                  # Node test runner suites with jsdom
├── tools/                  # Custom no-comments lint script
├── ui/                     # Shared CSS tokens, components, and data binding
├── manifest.json           # Chrome Extension Manifest V3 configuration
├── package.json            # Test and lint scripts
└── README.md               # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/marketplace_smart_filter/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/marketplace_smart_filter" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/marketplace_smart_filter](https://github.com/alissonpef/marketplace_smart_filter)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/marketplace_smart_filter.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/marketplace_smart_filter/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/marketplace_smart_filter.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/marketplace_smart_filter/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/marketplace_smart_filter.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/marketplace_smart_filter/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/marketplace_smart_filter.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/marketplace_smart_filter/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[javascript-shield]: https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[javascript-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[chrome-shield]: https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white
[chrome-url]: https://developer.chrome.com/docs/extensions/mv3/
[nodejs-shield]: https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[nodejs-url]: https://nodejs.org/
[prettier-shield]: https://img.shields.io/badge/Formatter-Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black
[prettier-url]: https://prettier.io/
