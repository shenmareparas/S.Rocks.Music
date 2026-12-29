<p align="center">
  <img src="assets/icons/music_production.png" width="80" alt="Music production waveform">
</p>

<h1 align="center">S.Rocks.Music</h1>

A Flutter prototype for browsing music production, mixing and mastering, lyric writing, and vocal services. The home screen listens for changes in Cloud Firestore, so edits to a service appear without restarting the app.

## Preview

| Design reference | Flutter home screen | Selected service |
| :---: | :---: | :---: |
| <img src="assets/github_readme/orignal.png" width="230" alt="Reference design with a demo banner and four services"> | <img src="assets/github_readme/screen_1.png" width="230" alt="Flutter service catalog with illustrated cards"> | <img src="assets/github_readme/screen_2.png" width="230" alt="Music Production selection confirmation"> |

### Demo video

https://github.com/user-attachments/assets/9f6b0939-a049-4993-b8bb-13cff8b553ea

## What works

- Browse service cards with a title, description, icon and background image.
- Tap a card to open a screen confirming the selected service.
- See loading and error states while the app connects to Firestore.

Search and demo booking are visual placeholders. The current app does not submit booking requests.

## Run on Android

Use a Flutter SDK that includes Dart 3.8 or later in the 3.x series, the Android SDK and a connected device or emulator.

```sh
git clone https://github.com/shenmareparas/S.Rocks.Music.git
cd S.Rocks.Music
flutter pub get
```

1. Create a Firebase development project and register an Android app with the package name `com.example.music_assignment`.
2. Download its `google-services.json` and replace the bundled copy in `android/app/` locally. Keep your project configuration out of commits.
3. Create a Cloud Firestore database and a collection named `services`. The app reads the collection without signing in, so use sample data and limit client access to reading the public catalog.
4. Add a document with an auto-generated ID and the four **string** fields below. Run `flutter run` from the project root.

### Example service

```json
{
  "title": "Music Production",
  "description": "Turn a song idea into a finished arrangement.",
  "iconPath": "assets/icons/music_production.png",
  "bannerPath": "assets/banners/music_production.png"
}
```

Both image paths point to bundled PNG files. To add the other cards, replace `music_production` in **both** paths with `mixing_mastering`, `lyrics_writing` or `vocals` and update the text.

To check the live connection, edit the description in Firestore while the home screen is open. The card should update automatically.

## How the catalog works

The app follows the Model–View–ViewModel (MVVM) pattern. [GetIt registrations](lib/di.dart) provide a shared repository and create view models. [Provider](lib/main.dart) exposes the view model to the widget tree.

| Component | Responsibility |
| --- | --- |
| [ServiceRepository](lib/repositories/service_repository.dart) | Listens to the `services` collection and converts documents into [Service](lib/models/service.dart) objects. |
| [ServiceViewModel](lib/viewmodels/service_viewmodel.dart) | Tracks the service list, loading state and errors. |
| [HomeScreen](lib/views/home_screen.dart) | Displays the current state and renders [service cards](lib/views/widgets/service_card.dart). |
| [ServiceDetailScreen](lib/views/service_detail_screen.dart) | Displays the title passed by the selected card. |

## Contributing

[Open an issue](https://github.com/shenmareparas/S.Rocks.Music/issues) or submit a pull request. For visual changes, include a screenshot alongside the design reference. You can also reach the maintainer at shenmareparas@gmail.com.

## License

[MIT](LICENSE)
