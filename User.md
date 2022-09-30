# Infos for users

This page shows information about how to use this extension.

## Download links

Currently CookieAudit is only available for chrome:

- [Chrome extension](https://chrome.google.com/webstore/detail/cookieaudit/hoheefgkoickpgelfgijnjnifcpkmbnc)

## Build locally

Instead of downloading the extension from the chrome extension store you can also build it locally. To do so follow these steps:

1. Clone this repository
2. Open Chrome and go to  `Window > Extensions`
3. Enable `Developer mode` on the top right
4. Click `Load unpacked`
5. Go to the cloned repository folder and select the folder `src/`
6. The CookieAudit extension should now be in the extensions bar of your Chrome browser

## How to use this extension

1. Close all tabs
2. Open the URL you want to scan in a new tab
3. Accept necessary cookies only and browse the website. Explore as many subpages and functionality as possible to increase the scan accuracy.

The extension lists all cookies which were set by the website but weren't classified as necessary.

4. (Optional) If the extension was able to read the consent notice (currently only Cookiebot and Onetrust are supported) you can start an advanced scan. This time, accept all cookies and navigate around the website for a second time.

CookieAudi will analyze all cookies this time. It spots different violations such as undeclared cookies and cookies which are in a potentially wrong category.

5. End the scan

The extension will present you with a report listing all findings. To print the report, click "Export Summary", then `right-click > Print...`.

## Various Features
### Violations
Currently CookieAudit is able to detect the following violations for all CMPs:
- Non-essential cookies set
- Missing "reject" button on initial CMP popup (if banner is detected and keywords match)
- Pre-selected non-essential cookie categories (if banner is detected and keywords match)
If the website uses either Cookiebot or OneTrust additional violations can be detected:
- Undeclared cookies
- Cookies in a potentially wrong category
- Cookies that have an expiration time set greater than declared in the consent notice
- Cookies that are set as persistent but declared as session-cookies and vice versa
### Report
When a scan is finished, a report is generated. This report lists all problems found during the scan as well as some instructions on how to fix them. These instructions also include a link to the external cookieaudit.app website where you can find more information about the problems detected.

If you wish to print the report (or store it as a PDF file) you can click "Export Summary" and right-click on the popup.

You can also send the log to our research group. The report contains no identifying information about you but rather just all the violations, the consent notice (if found) as well as the start/end date of the scan.