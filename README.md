# Mobilebox plugin for Claude

Your agent can write a mobile app but often has no phone to open it on: no KVM, no emulator, no Xcode. This plugin gives Claude a cloud Android phone or an iPhone/iPad simulator for exactly that moment.

## What it does

1. **Looks for a local device first.** The skill has Claude look for a connected Android device, a working emulator and an installed iOS simulator. If a matching device is there, Claude uses it and no cloud phone starts.
2. **Picks the device that matches the build.** An APK gets an Android phone, an iOS simulator build gets an iPhone or iPad simulator. It never swaps the platform you asked for.
3. **Asks before it spends.** Outside a budget you already gave, Claude names the device and the highest cost and waits for your yes. Android costs $0.01 a minute, iPhone and iPad simulators $0.03. Eligible new workspaces get starter credit without a card.
4. **Tests the flow and cleans up.** Claude reads the screen, taps and types, checks the result and deletes the phone.

## Try it

- *Install the APK from this link and check that the login screen shows the Sign in button.*
- *I'm on Linux. Open this iOS simulator build on an iPhone and take a screenshot of the first screen.*
- *Check that our checkout page shows the Pay button in Safari on an iPhone. Spend at most $0.30.*

## What is inside

- **One MCP server**, run by Mobilebox. You sign in once in the browser with OAuth. For download links, public apps and web pages that is all.
- **An optional API key for files on your computer.** A build without a download link can be uploaded with a key you create in your dashboard and keep on your own machine.
- **One skill**, `cloud-phone-fallback`, with a reference file. No hooks, no scripts, nothing to install.

## Your data

Claude sends Mobilebox the apps, files, links and taps you ask it to use on the phone. Screens and logs come back to Claude. Links that show your screen to others are only made when you ask for them. Details: [privacy policy](https://mobilebox.dev/privacy) and [terms](https://mobilebox.dev/terms).

[Docs](https://mobilebox.dev/docs?via=plugin-claude) · [Pricing](https://mobilebox.dev/pricing?via=plugin-claude) · hello@mobilebox.dev · MIT

[#1 Agent of the Day on Nagent, 9 Dec 2026](https://agentready.nagent.ai/launches/awards/day/2026-12-09)
