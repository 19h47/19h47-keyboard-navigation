# @19h47/keyboard-navigation

Simple function to control the focus of items in a given list by keyboard input. The function return the current index.

## Migration from 1.x

- The UMD build exposes the default export directly: `require('@19h47/keyboard-navigation')` and the `KeyboardNavigation` global give the function itself, without `.default`.
- The build files are renamed: `dist/main.js` becomes `dist/keyboard-navigation.js` (ES module) and `dist/keyboard-navigation.umd.cjs` (UMD). Import the package by its name rather than by a file path.
