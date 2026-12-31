# MITM privacy policy

_Last updated: 31 December 2026_

MITM is a Chrome extension for developers and testers. It pauses HTTP(S) requests and responses in a browser tab you choose, so you can inspect, edit, forward or drop them. This policy explains what data MITM handles and what it does with it.

## Summary

- MITM handles the network traffic of the tab you open it for, **only on your device**.
- MITM reads this data only on your device and **does not send it to us or anyone else**. The only traffic involved is the tab's own requests, which go to their original address or to one you enter. It has no servers, analytics, tracking, ads or third-party code.
- MITM **does not sell, share or transfer** your data to anyone.

## What MITM handles, and why

MITM starts only after you agree to its in-app data notice. After that, it attaches Chrome's debugger to a tab only when you open MITM on that tab or click **Attach**. For that tab only, MITM reads:

- **The tab's title and address.**
- **Request and response details:** URLs, methods, times, status codes and headers. These are logged for the tab's requests whether **Intercept** is on or off. Headers can include cookies and authorization tokens.
- **Request and response bodies**, for example form data, JSON and files sent or received by the page. These can contain personal information, depending on the site.

MITM uses this data for one purpose only: showing it to you so you can inspect, hold, edit, forward or drop it. It never handles traffic from tabs you haven't opened MITM on.

## Where it is kept

| Data | Where | How long |
| --- | --- | --- |
| The Network log (the newest 500 requests) | The extension's memory | Until you click **Clear**, detach, close MITM or the tab, or close the browser |
| Held requests and responses (URLs, headers, bodies) | The extension's memory and Chrome's session storage (so they survive an extension restart) | Until you forward or drop them, detach, close MITM or the tab, or close the browser |
| The attached tab's title and address | The extension's memory and Chrome's session storage | Session storage: until you detach, close MITM or the tab, or close the browser. Memory: until the tab or the browser closes, or Chrome stops the extension's background worker |
| Your settings for each tab (scope rules, Intercept switch, Requests/Responses toggles) and look (theme, panel sizes) | `chrome.storage.local` on your device | Deleted when you close that tab (if the whole browser closed first, the next time MITM starts), or when you remove the extension |
| Your agreement to the data notice (version and date) | `chrome.storage.local` on your device | Until you remove the extension |

None of this is synced to your Google account or sent off your device.

## Permissions

- **`debugger`:** lets MITM pause, read and change the network traffic of the tab you attach it to. Chrome shows a "started debugging this browser" banner while it is attached.
- **`storage`:** keeps the settings and data listed above on your device.
- **`tabs`:** shows the attached tab's title and address, and checks that it is a page MITM can work on.
- **`sidePanel`:** shows MITM's side panel for the tab where you clicked its icon.

MITM requests no host permissions and runs no content scripts in web pages.

## Your choices

- Click **Detach**, or close every MITM panel for a tab, to stop it handling that tab's traffic. After you close the last panel, it stops within a few seconds.
- Click **Clear** in the Network tab to delete the request log. Held requests stay until you forward or drop them.
- Close a tab to delete that tab's settings.
- Remove the extension (`chrome://extensions` › **Remove**) to delete everything MITM has stored.

## Incognito

MITM does not run in Incognito windows unless you allow it in `chrome://extensions`. If you do, it handles those tabs as described above, and their settings are kept on your device until you close the tab.

## Limited Use

MITM's use of user data complies with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## Responsible use

Use MITM only on sites and systems you own or are allowed to test.

## Changes and contact

If MITM's data handling changes, this policy and the in-app notice are updated, and MITM asks for your agreement again before handling any traffic. For questions, open an issue at https://github.com/abdullah230695/mitm-intercept/issues.
