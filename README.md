<h1 align="center">React_Native_CommerceApp</h1>

<p align="center">
  <b>A mobile shopping app with a catalogue, product pages and a cart.</b><br>
  Built with React Native and Expo, with Redux Toolkit for app state.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Complete-2E7D32?style=for-the-badge" alt="Status: complete">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React%20Native-0.72-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native 0.72">
  <img src="https://img.shields.io/badge/Expo-SDK%2049-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 49">
  <img src="https://img.shields.io/badge/Redux%20Toolkit-2-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux Toolkit 2">
  <img src="https://img.shields.io/badge/React%20Navigation-6-6B52AE?style=for-the-badge" alt="React Navigation 6">
</p>

---

## What this is

A three-screen commerce app for Android and iOS, running on a local catalogue of 30 sample
products.

- **Home:** a product list with an offers carousel. Add to cart or favourite
  straight from the list.
- **Product details:** an image carousel, price, title and description, with add to
  cart, buy now and favourite.
- **Cart:** change quantities and see the total update as you go.

## How it works

- **State:** Redux Toolkit, with one slice for products and one for the cart.
- **Navigation:** React Navigation, a stack for product pages inside a bottom tab
  navigator that only shows on the home screen.
- **Storage:** product data is cached on the device with AsyncStorage.

## Getting started

You need Node and the [Expo Go](https://expo.dev/go) app, or an Android or iOS simulator.

```bash
npm install
npm start      # then scan the QR code with Expo Go, or press a / i for a simulator
```

## Repository layout

| Path | What it is |
| ---- | ---------- |
| [`src/screens/`](src/screens/) | Home, product details and cart |
| [`src/components/`](src/components/) | Product cards, carousels, headers and the tab bar |
| [`src/features/`](src/features/) | Redux slices for products and the cart |
| [`src/navigators/`](src/navigators/) | Stack and tab navigators |
| [`data/`](data/) | The sample product catalogue |

## Licence

[MIT](LICENSE).
