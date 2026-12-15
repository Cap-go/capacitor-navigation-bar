# Capacitor Navigation Bar Plugin: Android Navigation Bar Color

<a id="capacitor-navigation-bar"></a>

Control the Android navigation bar from your Capacitor app: set its color and button style, make it transparent, or hide it for immersive screens.

`@capgo/capacitor-navigation-bar` is a Capacitor plugin for Android, usable in Ionic and plain Capacitor apps. On iOS, `hide()`, `show()`, `setNavigationBarColor()` and `getNavigationBarColor()` reject. On web they log a message instead, and `getNavigationBarColor()` returns a default value. `getPluginVersion()` works on every platform.

<a href="https://capgo.app/?ref=plugin_navigation_bar"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-navigation-bar" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_navigation_bar">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_navigation_bar) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-navigation-bar` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-navigation-bar to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_navigation_bar) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_navigation_bar)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-navigation-bar/main/assets/github-social-preview.png" alt="@capgo/capacitor-navigation-bar for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Color**: `setNavigationBarColor()` sets the bar color, including `transparent`, and light or dark buttons.
- **Read state**: `getNavigationBarColor()` returns the current color and button theme.
- **Hide and show**: `hide()` and `show()` for fullscreen content.
- **Config defaults**: set `color`, `dividerColor` and `style` in `capacitor.config` to apply them at launch.
- **Platforms**: Android. On iOS the navigation bar calls reject, and on web they only log a message (`getNavigationBarColor()` returns a default value). `getPluginVersion()` works on Android, iOS and web.

## Documentation

Read the full [Capacitor Navigation Bar plugin documentation](https://capgo.app/docs/plugins/navigation-bar/) on the Capgo docs, or start with the [Capacitor Navigation Bar getting started guide](https://capgo.app/docs/plugins/navigation-bar/getting-started/).

<a id="compatibility"></a>

## Capacitor version compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

<a id="install"></a>

## Install the Capacitor Navigation Bar plugin

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-navigation-bar` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-navigation-bar
npx cap sync
```

## Example Apps

- `example-app`: Interactive showcase that exercises all plugin options (color presets, custom hex, dark buttons, state reading).

<a id="configuration"></a>

## Set navigation bar defaults in capacitor.config

You can apply navigation bar defaults when the native plugin loads:

```typescript
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  plugins: {
    NavigationBar: {
      color: '#ffffff',
      dividerColor: '#d9d9d9',
      style: 'LIGHT',
    },
  },
};

export default config;
```

`style` accepts `LIGHT`, `DARK`, or `DEFAULT`. Use `LIGHT` for dark buttons, `DARK` for light buttons, and `DEFAULT` to follow the current device appearance.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-navigation-bar` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-navigation-bar@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-edge-to-edge`](https://github.com/Cap-go/capacitor-edge-to-edge) ([docs](https://capgo.app/docs/plugins/edge-to-edge/)) — Need more than Android navigation bar background color and light/dark button styling? `@capgo/capacitor-edge-to-edge` includes this plus Full Android 15/16 edge-to-edge enable/disable, safe-area insets + CSS variables, WebView margin management, status bar styling, and cross-platform iOS support.

### Complementary Capgo plugins

- [`@capgo/capacitor-home-indicator`](https://github.com/Cap-go/capacitor-home-indicator) ([docs](https://capgo.app/docs/plugins/home-indicator/)) — Hide/show the bottom system bar on Android with `capacitor-navigation-bar` and on iOS with `capacitor-home-indicator`.
<!-- capgo-related-plugins:end -->

<a id="api"></a>

## Capacitor Navigation Bar plugin API

<docgen-index>

* [`hide()`](#hide)
* [`show()`](#show)
* [`setNavigationBarColor(...)`](#setnavigationbarcolor)
* [`getNavigationBarColor()`](#getnavigationbarcolor)
* [`getPluginVersion()`](#getpluginversion)
* [Enums](#enums)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Capacitor Navigation Bar Plugin for customizing the Android navigation bar.

### hide()

```typescript
hide() => Promise<void>
```

Hide the navigation bar.

Only available on Android.

**Since:** 8.2.0

--------------------


### show()

```typescript
show() => Promise<void>
```

Show the navigation bar.

Only available on Android.

**Since:** 8.2.0

--------------------


### setNavigationBarColor(...)

```typescript
setNavigationBarColor(options: { color: NavigationBarColor | string; darkButtons?: boolean; dividerColor?: NavigationBarColor | string; }) => Promise<void>
```

Set the navigation bar color and button theme.

| Param         | Type                                                                          | Description                                   |
| ------------- | ----------------------------------------------------------------------------- | --------------------------------------------- |
| **`options`** | <code>{ color: string; darkButtons?: boolean; dividerColor?: string; }</code> | - Configuration for navigation bar appearance |

**Since:** 1.0.0

--------------------


### getNavigationBarColor()

```typescript
getNavigationBarColor() => Promise<{ color: string; darkButtons: boolean; }>
```

Get the current navigation bar color and button theme.

**Returns:** <code>Promise&lt;{ color: string; darkButtons: boolean; }&gt;</code>

**Since:** 1.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 1.0.0

--------------------


### Enums


#### NavigationBarColor

| Members           | Value                      | Description       |
| ----------------- | -------------------------- | ----------------- |
| **`WHITE`**       | <code>'#FFFFFF'</code>     | White color       |
| **`BLACK`**       | <code>'#000000'</code>     | Black color       |
| **`TRANSPARENT`** | <code>'transparent'</code> | Transparent color |

</docgen-api>
