Releasing the app, right now manual, maybe ill add codemagic soon 


## Build the app
1. Increment the `pubspec.yaml` version and build
1. iOS: `flutter build ipa`
1. Android: `flutter build apk` or `flutter build appbundle`
1. Web: `flutter build web`
1. ZIP the contents of `build/web`

## Create a Github release
1. [DRAFT RELEASE](https://github.com/javaplus/mad_scientist_app/releases/new)
1. Tag the app for the version e.g: `v1.0.0`
1. Name the release e.g: `Release 1.0.0`
1. Drag the following to the release:
   - `build/ios/ipa/mad_scientist_app.ipa`
   - `build/app/outputs/apk/release/app-release.apk`
   - `build/web/Archive.zip`
1. Copy the contents of `build/web` to `docs/app`