# Store Preview Photos
Preview images are required for the following device sizes.
Use https://appscreens.com/ to generate the screen captures, with surrounding text.
- **iPhone 6.9"**  
  Take images using a real device and Xcodes capability to take screenshots
- **iPad 13"**
  Use Chrome web tools to render an iPad Pro (1024x1366)
- Android 16x9


# Google Play Listings Graphics

- **App Icon**
  Drag the app icon in `assets/icons` into https://www.appicon.co/ to generate
- **Feature Graphic**
  User https://hotpot.ai/design/google-play-feature-graphic?id=1ATYlqrGkzCh_1024_500

# Releasing
Right now releasing is manual. Simply run `release.sh` and the script will:
- bump the version and build
- clean the workspace
- install dependencies
- build all platforms (web, ipa, apk, appbundle)
- create a github release and upload the binaries
- push the version and web deployment
- upload to the app store (given the password is within the keychain)
