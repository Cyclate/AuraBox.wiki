# Prerequisites
AuraBox is a userscript, so you need a userscript manager to run it. We recommend Tampermonkey ([Chrome Web Store](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en)). See [Tampermonkey Installation](Tampermonkey-Installation).

# AuraBox Installation
1. Download the latest `aurabox.js` from the [AuraBox releases page](https://github.com/Cyclate/AuraBox/releases/).
2. Open `aurabox.js` in a text editor (such as Notepad) and replace `[SCHOOLBOX PAGE]` with **your** Schoolbox homepage URL:

```js
// ==UserScript==
// @name         AuraBox
// @namespace    [http://tampermonkey.net/](http://tampermonkey.net/)
// @version      v0.3.0
// @description  Theming Agent for SchoolBox
// @author       Cyclate
// @match        https://example.schoolbox.edu/*
// @run-at       document-start
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        GM_registerMenuCommand
// ==/UserScript==
```
## Installing AuraBox with Tampermonkey
<p>Go to the dashboard of tampermonkey. <p>

<img width="319" height="339" alt="image" src="https://github.com/user-attachments/assets/fa9a368a-49ec-48a5-b9f2-e1fc3b875065" />

<p>Add a new script by pressing the plus.<p>

<img width="1720" height="151" alt="image" src="https://github.com/user-attachments/assets/824a6043-7dbe-4f16-bb63-c9ceefdca778" />

<p>Delete the template, then copy paste the modified contents of aurabox.js into the text editor. Then hit Ctrl-S to save. To verify, AuraBox should show up as an option in the dashboard.<p>

<img width="1722" height="196" alt="image" src="https://github.com/user-attachments/assets/5bb5c2bb-11ac-46f3-bd26-b150daee0973" />

AuraBox is now installed. For steps on how to use AuraBox, see the [Usage Guide](Usage).
