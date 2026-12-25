# Chroma Clone (React Native)

An electronics shopping app built in React Native, modelled on Croma's storefront: browse products and brands, open a product, add it to a cart, sign in with a mobile number.

React Native 0.74 with React 18, Redux for the cart, React Navigation for the stack and drawer, and AsyncStorage for the signed-in user.

## Screens

- Home: banners, categories, top brands and a trending products grid, all loaded from the API
- Product details: colour and price options, with add to cart and remove
- Cart: line items with quantity controls and a price breakdown
- Sign in: mobile number, then a 4-digit code, then name and email for a new user

## How it works

`App.js` wraps the app in a Redux `Provider` and renders `RootNavigator`. That is a native stack with a drawer behind it: `Mainscreen` (the drawer), `productdetails`, `cart`, `loginscreen`, `loginotp` and `logindetails`.

Home pulls everything from the backend through `services/FetchNodeServices.js`: `userinterface/display_all_products_by_status`, `userinterface/display_all_category`, `userinterface/display_all_brands` and `userinterface/fetch_all_banner`.

The cart lives in Redux (`storage/RootReducer.js`) as a keyed object under `mycart`, with `ADD_PRODUCT`, `EDIT_PRODUCT`, `REMOVE_PRODUCT` and `CLEAR_CART`. The signed-in user sits next to it under `user`, and `storage/AsyncDataStorage.js` keeps it in AsyncStorage.

Sign-in goes through `useraccount/check_account`. A returning mobile number goes straight to the details screen; a new one gets a 4-digit code generated in the app and checked on the next screen.

## Running it

Node 18 or newer, and an Android emulator or device.

```bash
npm install
npm start
```

Then in a second terminal:

```bash
npm run android
```

The app expects a backend on port 5000 on your machine. `services/FetchNodeServices.js` points at `http://10.0.2.2:5000`, the Android emulator's alias for the host. On iOS that would need to be `http://localhost:5000`. The backend is not part of this repository, so the screens stay empty until those endpoints exist.

## Notes

- The 4-digit sign-in code is generated inside the app and compared on the next screen. No SMS provider is wired up, so this demonstrates the flow rather than real verification.
- The drawer's My Profile and Settings items are placeholders.
