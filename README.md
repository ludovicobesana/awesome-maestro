# Awesome Maestro [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

[<img src="maestro-logo.svg" align="right" width="100">](https://www.maestro.dev/)

> Open-source UI testing framework for Android and iOS apps, including React Native and Flutter.

## Contents

- [Articles](#articles)
- [Tools and Integrations](#tools-and-integrations)
- [Showcases](#showcases)
- [Talks](#talks)
- [Guides](#guides)
- [Example Projects](#example-projects)
- [Community Contributions](#community-contributions)
- [Official Resources](#official-resources)

## Articles

- [Best Practices for Cross-platform Maestro UI Testing for Android and iOS](https://blog.mobile.dev/best-practices-for-cross-platform-maestro-ui-testing-for-android-and-ios-98d1c471a838) - Using `runFlow`, `runScript`, and external parameters to share logic across Android and iOS flows.
- [Streamline Your React Native Testing with Maestro](https://viniciuspetrachin.medium.com/streamline-your-react-native-testing-with-maestro-bc279586125f) - Case for adopting Maestro to test a React Native app before release.
- [Getting Started with Maestro](https://bitrise.io/blog/post/getting-started-with-maestro-the-new-mobile-ui-testing-framework-from-mobile-dev) - Writing Maestro tests and running them locally or in the cloud.
- [Streamline Your Mobile Testing with Maestro](https://www.nearform.com/digital-community/streamline-your-mobile-testing-with-maestro/) - Comparison of Maestro against other mobile UI automation tools.
- [Mobile UI Testing with Maestro](https://paul-samuels.com/blog/2023/11/20/mobile-ui-testing-with-maestro/) - One engineer's experience adopting Maestro for mobile UI testing.
- [Maestro: Orchestrate Your Mobile Testing Flow](https://blog.nashtechglobal.com/maestro-orchestrate-your-mobile-testing-flow-a-comprehensive-guide/) - Guide to defining automated test flows with Maestro's YAML syntax.
- [Maestro Tool – Automated Testing for Mobile](https://www.netguru.com/blog/maestro-tool-automated-testing-for-mobile) - Examines how Maestro compares to other mobile UI automation tools.
- [E2E Testing with Maestro](https://hybridheroes.de/blog/end-to-end-testing-maestro/) - Running end-to-end tests for React Native apps with Maestro.
- [How to Use Maestro with GitHub Actions](https://medium.com/@joemcguinness/exploring-mobile-ui-testing-with-github-actions-and-maestro-4fa7b2620342) - Running Maestro flows automatically in a GitHub Actions workflow.
- [Run one Maestro flow in every language](https://shotfleet.com/guides/maestro-one-flow-every-language) - iOS launch arguments, Android per-app locales, and four traps that give you English by mistake.
- [Migrating from Appium to Maestro](https://momentic.ai/blog/migrate-appium-to-maestro) - Mapping Appium capabilities, locators and waits to Maestro flows, a login test converted step by step, and which tests to keep on Appium.
- [Mobile MCP Servers Compared](https://test-squad.net/blog/mobile-mcp-servers-compared) - Maestro MCP, appium-mcp, mobile-mcp and Mobilewright run on the same Android and iOS scenarios, three runs each, with pass rates, run times and logs.

## Tools and Integrations

- [BrowserStack Integration](https://www.browserstack.com/docs/app-automate/maestro) - Running Maestro flows on BrowserStack's real device cloud.
- [TestMu AI Integration](https://www.testmuai.com/support/docs/hyperexecute-maestro-testing/) - Running Maestro flows on TestMu AI HyperExecute across real and virtual Android and iOS devices.
- [Maestro MCP](https://github.com/mobile-dev-inc/maestro-mcp) - Official Model Context Protocol server that lets AI agents drive Maestro.
- [Podium MCP](https://github.com/hoainho/podium-mcp) - MCP server for testing React Native (iOS & Android) apps on simulators via Maestro, with deep Redux state inspection.
- [MaestroGPT CLI](https://www.maestro.dev/blog/maestro-gpt-cli-chat) - AI assistant built into the Maestro CLI for generating and debugging flows.
- [Slack Bot Reporting](https://www.maestro.dev/blog/introducing-maestro-slack-bot) - Official Slack bot that posts Maestro Cloud test run results to a channel.
- [Qualflare Maestro Reporter](https://github.com/Qualflare/qualflare-maestro) - Wraps `maestro test` and turns its JUnit XML and debug output into a report with a step per command, screenshots on the step that took them, and tags from the flow's YAML.
- [Shotfleet](https://shotfleet.com) - macOS CLI built on Maestro flows: runs one English flow in every language on iOS simulators and Android emulators, then checks each screenshot's language.
- [Qase](https://developers.qase.io/docs/qase-cli#upload-test-results) - Uploads Maestro 2.x run results to Qase test management with the qasectl CLI: one result per flow, nested steps, screenshots, and test case links from flow properties.
- [TapCap](https://tapcap.dev) - Shows every touch in a Maestro flow, with effects that glow, throw sparks, and bend the screen like water. Records on an iOS simulator or Android emulator with no changes to your app, and can turn the flow into an App Store preview.

## Showcases

- [Doccla Case Study](https://www.maestro.dev/blog/case-study-doccla) - How Doccla adopted Maestro to test its mobile app.
- [Pokedex UI Testing Series, Part 1](https://blog.mobile.dev/pokedex-ui-testing-series-getting-started-with-maestro-in-expo-react-native-part-1-73c6dfaa072) - Setting up Expo development builds and testing them with Maestro.
- [Music App Flutter Test Series, Part 2](https://blog.mobile.dev/music-app-ui-testing-series-end-to-end-flutter-testing-with-maestro-part-2-dc38403ff7b6) - Writing end-to-end UI tests for a Flutter app with Maestro.

## Talks

- [Henry Moulton – React Native End-to-end Testing with Maestro](https://youtu.be/uoCzBdFCoqc) - App.js Conf 2023 talk on adopting Maestro for React Native end-to-end tests.
- [Become a Maestro of Mobile Testing in 5 Minutes – Jordan Dahnoun, Romain Rivollier](https://youtu.be/DoL5dyCQYBI) - Lightning introduction to writing and running Maestro flows.
- [Tymoteusz Boba – Is React Native Ready for Maestro?](https://youtu.be/NrEibTUxuzE) - RNCK #13 talk evaluating Maestro's fit for React Native projects.
- [Lightning Talk: Maestro Automation – Daniel Olatoye](https://youtu.be/qMXVvaQybTM) - Short talk introducing Maestro's automation capabilities.
- [Maestro Magic: Creating UI Tests with Effortless Ease – Nishant Srivastava](https://youtu.be/s7f8QMtJSxw) - Talk on writing UI tests quickly with Maestro.
- [RNR 262 – Maestro: The App-solute Solution for Mobile UI Testing](https://youtu.be/lLdSZM_l1v8) - React Native Radio podcast episode discussing Maestro.

## Guides

- [Test Your Entire React Native App with Maestro](https://youtu.be/YTT346cHcVg) - End-to-end testing tutorial covering a full React Native app.
- [Painless Mobile Test Automation with Maestro?](https://youtu.be/EcO1QVtnqxw) - Introductory walkthrough of setting up mobile test automation with Maestro.

## Example Projects

- [venkat2789/maestro-ui-automation](https://github.com/venkat2789/maestro-ui-automation) - Sample Maestro flows and an APK for exploring the tool.
- [alexanderhodes/react-native-cli-maestro-example](https://github.com/alexanderhodes/react-native-cli-maestro-example) - Example repository testing a React Native CLI app with Maestro.
- [facebook/react-native](https://github.com/facebook/react-native/blob/main/packages/rn-tester/.maestro) - React Native's own end-to-end tests, written with Maestro.
- [gemwalletcom/wallet](https://github.com/gemwalletcom/wallet/tree/main/maestro) - Cross-platform (iOS and Android) Maestro smoke flows for Gem Wallet, an open-source crypto wallet app: create/import wallet, send, swap, buy/sell, run in CI.

## Community Contributions

- [Maestro Workbench VS Code Extension](https://blog.mobile.dev/maestro-workbench-a-community-contribution-3fd5a66e2d24) - Blog post introducing a community-built VS Code extension for Maestro.
- [Maestro Workbench on the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Mastersam.maestro-workbench) - VS Code extension for Maestro YAML validation, IntelliSense, and testing.
- [Ilan Volow's Maestro Testing List](https://medium.com/@ilanvolow/list/maestro-testing-b8e39fc32e2a) - Medium list curating articles about Maestro testing.

## Official Resources

- [Documentation](https://docs.maestro.dev) - Official docs covering installation, flow syntax, the CLI, and CI setup.
- [YouTube Channel](https://www.youtube.com/@mobile-dev/) - Official channel with product updates, tutorials, and conference talks.
- [Slack Community](https://maestrodev.typeform.com/to/FelIEe8A) - Community Slack workspace for support and discussion.
- [Twitter (X)](https://twitter.com/maestro__dev) - Official account for product updates and announcements.

## Contributing

Contributions are welcome! Read the [contribution guidelines](CONTRIBUTING.md) before submitting your changes.
