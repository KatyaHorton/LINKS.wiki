**ANDROID STUDIO**

1. Open Android folder of the app in Android Studio
2. Check that the build succeeds
3. Connect device with cable
4. Run ‘npm run ios’ in the same folder/branch in VS code (it will start Metro Bundler, which is not automatically started at Android Studio)
5. Run ‘adb reverse tcp:8081 tcp:8081’ ( opens the tcp port of the debugger/bundler and redirects the files to the app, redirects the app from simulator to the phone)
6. Make sure u have Java installed
