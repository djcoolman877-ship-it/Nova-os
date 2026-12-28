# Nova OS privacy policy

**Last updated December 28, 2026** · Windows desktop app · Versions 2.1–2.3

The standard Nova OS installer keeps your Nova account and desktop data on your PC. You can use the desktop and the local Nova AI demo offline. Web apps, searches, optional online AI and builds connected to a shared Nova Hub involve other computers. This policy explains what each receives.

## What Nova OS keeps on your PC

| Feature | Data and purpose |
| --- | --- |
| Sign-in and Nova Store | Your username, account ID, salted password hash, role, account status and app choices let Nova verify sign-ins and show the right apps. Nova uses Windows Data Protection for the account database. |
| Desktop | Nova saves settings, pins, notes, tasks, calendar entries and sketches so you can resume your work. In version 2.3, the developer Terminal also saves NOVA programs and their data files. |
| Explorer and Novas Launcher | Explorer uses your Windows permissions to open and manage real files. The launcher reads local game libraries and stores shortcuts, file paths, favorites and recent launches. Starting a game can open its own online services. |
| Control Center and Task Manager | Nova reads the network or adapter name, power, display and audio settings, plus Nova window and process details such as CPU and memory use. It uses these readings to display status and operate controls on this PC. |

**Sharing a PC?** Nova profiles share the permissions of the signed-in Windows user. Use separate Windows accounts for file privacy. Lock Windows with **Windows key + L** when you step away.

### Remember me

Starting with version 2.2, **Remember me for 30 days** saves a random sign-in key protected by Windows. The hub checks a hash of the key and its expiration. Anyone using the same Windows account may be able to reopen your Nova desktop during that time. Choose **Settings → Account → Forget this device**, **Lock** or **Sign out** to clear the saved sign-in.

## When data leaves your PC

### Orbit and web apps

Orbit sends search terms to Bing. When you open a site or web app, that provider and services it loads can receive your IP address, browser details, requested pages, cookies and anything you submit, including sign-in information and uploads. Microsoft Edge WebView2 runs these pages and can store cookies, history, cached files and site data on this PC. Microsoft also manages the WebView2 runtime and its updates.

**Signing out of Nova OS leaves website sessions intact.** Sign out inside each website if you want to end those sessions. Removing a web app from the Nova Store keeps its local data for reinstallation.

### Nova AI

The local demo processes messages on your PC. When a developer configures an API key and selects **OpenAI**, Nova sends the latest message and recent chat context to the OpenAI API to generate a reply. This can include up to 11 entries and 23,000 characters in total. Nova requests `store=false`. [OpenAI’s API data controls](https://platform.openai.com/docs/guides/your-data) explain when OpenAI may retain data. Avoid entering secrets. The ChatGPT web app is a separate online service.

### Shared Nova Hub

The standard build runs its hub locally. A build configured for a shared hub automatically contacts the operator’s server over HTTPS for sign-in and regularly checks for changes during a session. The server receives your IP address, username and password at sign-in or registration, or a saved sign-in key when you resume. It stores a salted password hash and processes session identifiers, app choices, moderation actions, notices and update requests. The operator’s network logs may also record connection times and IP addresses.

Developer accounts can see usernames, roles and ban status. They can manage accounts and apps, send notices and publish updates. The hub keeps up to 500 notices, including the sender, audience, time and message. Everyone on that hub can see broadcasts. Nova does not sync browser cookies, personal notes or your Windows file library to the hub.

## How to remove your data

1. **End sessions.** Sign out of each website and then Nova OS. Use the provider’s account settings for data it holds online.
2. **Remove a member account.** Ask a Nova developer for your hub to remove it. This ends its sessions and removes its account record and targeted notices. Broadcasts and local profile files can remain. Ask the shared hub operator about server logs, backups and requests for access, correction or deletion.
3. **Clear local data.** Uninstalling Nova OS preserves data for reinstallation. To clear it, first export files you want to keep and close Nova OS. In Windows Explorer, open `%LOCALAPPDATA%\NovaOS`. Removing `WebData` clears web sessions and desktop data. Removing `Accounts` deletes the local account database and saved sign-ins. `Launcher` and `Profiles` contain launcher data. **These folders can affect every Nova profile under your Windows account.** Leave them in place if other people still need them. Files exported outside these folders remain where you saved them.

## Other services and questions

Each provider sets its own data and retention practices. See the policies for the services you use.

- **Windows, WebView2, Bing and Outlook** · [Microsoft](https://privacy.microsoft.com/privacystatement)
- **YouTube, Gmail, Drive and Maps** · [Google](https://policies.google.com/privacy)
- **ChatGPT and online Nova AI** · [OpenAI](https://openai.com/policies/privacy-policy/)
- **Social apps** · [Facebook, Instagram and Threads](https://www.facebook.com/privacy/policy/) · [TikTok](https://www.tiktok.com/legal/privacy-policy) · [Discord](https://discord.com/privacy) · [WhatsApp](https://www.whatsapp.com/legal/privacy-policy) · [Snapchat](https://values.snap.com/privacy/privacy-policy) · [Reddit](https://www.reddit.com/policies/privacy-policy) · [X](https://x.com/privacy) · [Pinterest](https://policy.pinterest.com/privacy-policy)
- **Media and games** · [Spotify](https://www.spotify.com/legal/privacy-policy/) · [Twitch](https://www.twitch.tv/p/en/legal/privacy-notice/) · [Roblox](https://www.roblox.com/info/privacy) · [Steam](https://store.steampowered.com/privacy_agreement/) · [Epic Games](https://www.epicgames.com/site/privacypolicy) · [Chess.com](https://www.chess.com/legal/privacy)
- **Other tools** · [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement) · [Canva](https://www.canva.com/policies/privacy-policy/) · [Wikipedia](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy)

For general questions, contact the maintainers through [Nova OS issues on GitHub](https://github.com/djcoolman877-ship-it/Nova-os/issues). **Issues are public.** Never post passwords, API keys, sign-in tokens, private files or account details. For a personal account request, contact the person or organization that operates your hub privately.
