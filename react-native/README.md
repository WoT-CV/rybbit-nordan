# @rybbit/react-native

React Native analytics SDK for Rybbit.

## Install

Requires React Native 0.72 or newer. Create a mobile site in the Rybbit
dashboard and copy its site ID. Set `analyticsHost` to your Rybbit API base URL,
including `/api`.

```sh
npm install @rybbit/react-native @react-native-async-storage/async-storage
```

## Usage

```ts
import AsyncStorage from "@react-native-async-storage/async-storage";
import rybbit from "@rybbit/react-native";

await rybbit.init({
  analyticsHost: "https://app.rybbit.io/api",
  siteId: "your-site-id",
  appIdentifier: "com.example.app",
  storage: AsyncStorage,
  initialScreenName: "Home",
});

await rybbit.event("signup_started", { plan: "pro" });
await rybbit.identify("user_123", { plan: "pro" });
```

## React Navigation

Call `rybbit.init()` before the navigation callbacks run. Omit
`initialScreenName` if the `onReady` callback will track the first screen.

```tsx
const navigationTracker = rybbit.createNavigationTracker();

<NavigationContainer
  ref={navigationRef}
  onReady={() => navigationTracker.onReady(navigationRef.current)}
  onStateChange={() => navigationTracker.onStateChange(navigationRef.current)}
>
  {/* screens */}
</NavigationContainer>;
```

The SDK generates an anonymous installation ID. Pass AsyncStorage or a
compatible storage adapter to preserve that ID and any identified user ID across
app launches. Call `await rybbit.clearUserId()` on sign-out to clear the saved
user ID. See the [types](index.d.ts) for the full SDK API.
