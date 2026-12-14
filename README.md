# Capacitor source map reproduction

With Node 24, run these commands from the project root.

```sh
npm ci
npm run build
npx cap add android
npx cap copy android --inline
cat android/app/src/main/assets/public/app.js
ls android/app/src/main/assets/public/app.js*
```

Terser writes `//# sourceMappingURL=./app.js.map`. Capacitor 9.2.0 leaves that line in the copied script and removes the map it points to. Remove `./` in the build script and run the build and copy commands again. The same map now appears as a data URL.

For iOS, use `npx cap add ios` and `npx cap copy ios --inline`. Check `ios/App/App/public/app.js`.
