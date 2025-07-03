# Troubleshooting

## Device Linking Code Email Not Delivered
Some email providers (`@qq.com`, `@126.com`, `@163.com`, ...) may fail to deliver device linking codes. Try changing your account email to a known reliable provider:
- [Outlook](https://outlook.live.com/mail/about/index_en.html)
- [iCloud Mail](https://www.icloud.com/mail)
- [Yahoo Mail](https://mail.yahoo.com/)
- [Gmail](https://mail.google.com)
- [Proton Mail](https://account.proton.me/mail/signup?plan=free) - a free, nonprofit, privacy focused email provider. note that this service can require a vpn or proxy connection to work in China.
## Reset Proxy Configuration
### Windows
Some Windows applications (like WhatsApp) may have custom proxy rules that do not route through Lantern proxies. This can be solved most easily by using the web version of the application, because Lantern proxies browser traffic by default. Another option is to reset any app-specific proxy rules:
1. Open Command Prompt or PowerShell (right click to "Run as administrator")
2. Run the command `netsh winhttp reset proxy`
3. Restart your computer
4. Open Lantern and connect

## Install Websites as Apps (desktop)
### Firefox
1. Install the [Progressive Web Apps for Firefox](https://addons.mozilla.org/en-US/firefox/addon/pwas-for-firefox/) extension
2. Navigate to the desired site and click the `Install This Web App` button found in the URL bar after extension is installed
3. Follow installation Prompts
Official documentation can be found [here](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Installing)
### Chrome
1. Navigate to the desired site, and click the `More` menu on the top right of the browser
2. Select `Cast, save, and share`, then `Install page as app`
3. Follow the installation prompts
Official documentation can be found [here](https://support.google.com/chrome/answer/9658361?hl=en&co=GENIE.Platform%3DDesktop)
### Microsoft Edge
1. If Microsoft Edge detects that the site is eligible to be installed as an app, there will be an `App Available` icon displayed on the right side of the URL bar. 
2. Click the icon, and select `Install`
3. Follow installation prompts
Official documentation can be found [here](https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps-chromium/ux)
### Safari (macOS Sonoma 14 or later)
1. Navigate to the desired site
2. Click the `Share` button on the Safari Toolbar, and select `Add to Dock`
3. Follow installer prompts
Official documentation can be found [here](https://support.apple.com/en-us/104996)

## Submit an Issue Report

### Application Issue Report
Submit an issue report from the app for best diagnostics:
https://lantern.io/report-issue

If the link above does not work, follow the steps below to navigate to the issue submission page:
#### Desktop
1. go to Support
2. select Report an Issue
2. choose issue type
1. include additional details
1. send report

#### Android       
1. go to Account
1. select Support
1. select Report Issue
1. choose issue type
1. include additional details
1. hit Send Report

### Other Issue Report Methods

#### Portal
If an application issue report cannot be submitted, our portal may be used:
https://support.lantern.io

#### Email
If other methods are not possible, email is a reliable fallback. Any message to support@lantern.io will automatically be converted into a helpdesk ticket.

### Log Retrieval
Because logs are an invaluable debugging resource, the following provides a backup process for obtaining application logs when Lantern is completely blocked, and in-app issue submission is not possible. These logs can be attached to [Portal](#Portal) or [Email](#Email) issue reports.

#### macOS
1. Open `Terminal`
2. Type `open Library/Logs/Lantern` and press `return`
3. Select the newest `lantern.log` file and send in an email to support@lantern.io

#### Linux (Ubuntu)
1. Open `Terminal`
2. Type `open $HOME/.lantern/logs`
3. Select the newest `lantern.log` file

#### Windows
1. Open File Explorer and navigate to <code>Windows(C:)</code> drive
1. Select the `Users` folder
1. Select the user account that installed Lantern
1. Select `View` button from the ribbon menu, hover over `Show`, select `Hidden items`
1. Navigate to the logs
    1. `AppData`
    1. `Roaming`
    1. `Lantern`
    1. `Logs`
1. Share this file in an email to support@lantern.io

#### iOS
iOS security settings do not permit user access to app data.

#### Android
Android security settings do not permit user access to app data.

### Advanced Diagnostics

Problems which are difficult to diagnose with logs may require more advanced tools like packet capture.

https://www.wireshark.org/download.html

> [!WARNING]
> Packet capture will expose raw data for *all* traffic during the period of recording. We recommend this method only for advanced users who are able to ensure that no personal data is included in the packet capture.
> 
> While Lantern ensures that all data submitted to our [portal](#Portal) is kept secure and fully deleted shortly after it is closed, it's always advisable to limit the recording and transmission of personally identifying information.
