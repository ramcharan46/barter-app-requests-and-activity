# Barter App — Requests and Activity — PRO-C88

An Expo barter app with email sign-in, request feeds, receiver details, received items and swipeable notifications. The repository also includes image-picker dependencies.

## Local setup

Use a Node.js and Expo toolchain compatible with the checked-in Expo SDK **39**. A current Expo Go client may require the project to be upgraded before it can load.

Set up your own Firebase project and update [config.js](config.js) for the services used by the app. Enable email/password authentication for the sign-in flow. The source uses these Firestore collections: `requested_things`, `users`, `all_notifications`, `received_things`, `all_barters`.

Run from the repository root.

```sh
yarn install
yarn start
```

## Source guide

- [App.js](App.js) is the app entry point.
- [package.json](package.json) lists the Expo, React Native and related dependencies.
- Screens and navigation: [components/AppDrawerNavigator.js](components/AppDrawerNavigator.js), [components/AppStackNavigator.js](components/AppStackNavigator.js), [components/AppTabNavigator.js](components/AppTabNavigator.js), [components/CustomSidebarMenu.js](components/CustomSidebarMenu.js), [components/ExchangeAnimation.js](components/ExchangeAnimation.js), [components/RegistrationAnimation.js](components/RegistrationAnimation.js), [components/SwipeableFlatlist.js](components/SwipeableFlatlist.js), [screens/ExchangeThingsScreen.js](screens/ExchangeThingsScreen.js), [screens/HomeScreen.js](screens/HomeScreen.js), [screens/LoginScreen.js](screens/LoginScreen.js), [screens/MyBartersScreen.js](screens/MyBartersScreen.js), [screens/MyReceivedThingsScreen.js](screens/MyReceivedThingsScreen.js).
