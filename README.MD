# Bypassing Bot and CAPTCHA Detection

## Overview
`sealth.js` is a lightweight JavaScript library designed to modify browser properties to emulate a specific browser environment, aiding in bypassing bot and CAPTCHA detection mechanisms for testing and research purposes. It is intended for ethical use in web development, automated testing, and studying browser fingerprinting techniques.

⚠️ **Important**: This tool is meant for legitimate use cases, such as testing and development in controlled environments. Using it to bypass website security measures, scrape content without permission, or engage in other malicious activities is strictly discouraged and may violate legal or ethical guidelines.

## Features
- Overrides `navigator.webdriver` to prevent detection of automated browsers.
- Customizes `navigator.userAgent` to mimic a specific browser (e.g., Chrome 118 on Windows 10).
- Modifies WebGL parameters to return consistent vendor and renderer values.
- Adjusts `navigator.plugins`, `navigator.languages`, `hardwareConcurrency`, `deviceMemory`, and `maxTouchPoints` for controlled environment simulation.
- Proxies `navigator.permissions.query` to handle notification permissions gracefully.
- Preserves the original behavior of `HTMLCanvasElement.toDataURL` for consistent canvas rendering.
- Disables `navigator.connection` to avoid network-related fingerprinting.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/3aed/bypass-bot-captcha.git
   ```
2. Include the `sealth.js` file in your project:
   ```html
   <script src="path/to/sealth.js"></script>
   ```

## Usage
### Basic Usage
Include `sealth.js` in your HTML file or Node.js project to apply the browser spoofing configurations. The script runs automatically upon inclusion and modifies the specified browser properties.

#### Example
```html
<!DOCTYPE html>
<html>
<head>
  <title>sealth.js Example</title>
  <script src="sealth.js"></script>
</head>
<body>
  <script>
    console.log(navigator.userAgent); // Outputs: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ...
    console.log(navigator.webdriver); // Outputs: undefined
    console.log(navigator.hardwareConcurrency); // Outputs: 8
  </script>
</body>
</html>
```

### Using with Playwright
To integrate `sealth.js` with **Playwright** for automated browser testing, you can inject the script using `page.add_init_script`. This ensures the browser properties are modified before the page loads.

#### Example with Playwright
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=False)
   serv
    page = browser.new_page()

    # Inject stealth script
    page.add_init_script(path="sealth.js")

    page.goto("https://example.com")
    # Your automation logic here
    browser.close()
```

In this example, `sealth.js` is injected into the page to modify browser properties, making the Playwright browser instance appear more like a real user browser.

## Use Cases
- **Web Testing**: Simulate different browser environments to test web application compatibility.
- **Development**: Create consistent browser configurations for debugging or development purposes.
- **Research**: Study browser fingerprinting techniques and explore mitigation strategies.

## Ethical Considerations
This library should only be used in environments where you have explicit permission to modify or test browser behavior. Unauthorized use, such as bypassing security measures, scraping websites without consent, or engaging in deceptive practices, may violate website terms of service or applicable laws. Always ensure compliance with ethical and legal standards.


## Acknowledgments
- Inspired by techniques used in web testing and browser fingerprinting research.
- Thanks to the open-source community for providing resources and insights on browser property manipulation.

## Contact
For questions, feedback, or issues, please open an issue on GitHub or contact Aaed Hany at instagram @3aed.hf