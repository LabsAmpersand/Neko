<p align="center"><img src="Documentation/readmeAssets/banner.jpg" width="100%" alt="Neko, a cat for your camera hole. A low-poly calico cat in red headphones peeks out of the camera hole of a phone that is playing a record. Work in progress, for Android."></p>

You know the little black dot at the top of your phone? We gave it to a cat.

When there's music on, the cat has it. When someone's calling, the cat has it. When it's nearly dinner time, the cat has definitely got it. The rest of the app is for your real cat: vet records, a feeding timer and a passport.

> [!NOTE]
> Neko is a work in progress. There's no download yet, so for now you'd have to build it yourself. [Watch the demo](https://www.youtube.com/watch?v=Dnal-rzkrDc) to see it running.

## What it does

The camera hole can show:

- music, with the album art and controls
- incoming calls and directions
- notifications and downloads
- a countdown to the next feed
- Neko's answer when you ask it something out loud

Inside the app you get:

- a profile for each cat, for as many cats as you have
- vet records and a pet passport, kept on your phone
- a chat with Neko, who knows about your cats
- a photo check for whether something looks safe for a cat (it's an AI guess, so if you're worried, call your vet)
- "Hey Neko", for when your hands are full of cat

| A cat's profile | Adding a cat |
|:---:|:---:|
| <img src="Documentation/readmeAssets/cat-profile.webp" width="280" alt="Scrolling through a cat's profile"> | <img src="Documentation/readmeAssets/new-cat.webp" width="280" alt="Adding a new cat step by step"> |

| Chatting with Neko | The camera hole |
|:---:|:---:|
| <img src="Documentation/readmeAssets/chat.webp" width="280" alt="A chat with Neko about a cat"> | <img src="Documentation/readmeAssets/island.webp" width="280" alt="The camera hole growing to show music and timers"> |

| Themes | Hey Neko |
|:---:|:---:|
| <img src="Documentation/readmeAssets/themes.webp" width="280" alt="Switching between the app's themes"> | <img src="Documentation/readmeAssets/voice.webp" width="280" alt="Asking Neko a question out loud"> |

## Build it yourself

You need [Flutter](https://docs.flutter.dev/get-started/install) with Dart 3.11 or newer, Android Studio, and a real Android phone. The camera hole part doesn't work properly on an emulator.

```sh
git clone https://github.com/LabsAmpersand/Neko.git
cd Neko
flutter pub get
```

Then set up your own keys:

1. Make a Firebase project with Authentication and Firestore turned on, and put its `google-services.json` in `android/app/`.
2. Copy `.env.example` to `.env` and fill it in. The AI key comes from [ai.hackclub.com](https://ai.hackclub.com/dashboard), which is free.
3. For Google sign-in, turn it on in Firebase and add your signing SHA-1. Email and password work without it.

Now run it with your phone plugged in:

```sh
flutter run --dart-define-from-file=.env
```

Don't leave off the last part, or the app starts without its settings. Your keys end up inside the app you build, so don't share that build with anyone.

## Turning the cat on

The camera hole and "Hey Neko" are both off when you first install Neko, because they need permissions you should get to say no to.

1. Go to Settings, then **Neko notch**, and allow it to display over other apps and read notifications. Play some music and look up.
2. For the voice, turn on **Hey Neko voice** in Settings and allow the microphone. You'll see a notification the whole time it's listening.

## How it works

The app is Flutter. The camera hole is a separate Android overlay that keeps going when you leave the app, and the two talk to each other. Accounts and cat profiles are in Firebase.

```mermaid
flowchart LR
    You([You]) --> App[Neko app]
    You -. Hey Neko .-> Voice[Voice]
    Voice --> AI[AI]
    App --> AI
    App --> Hole[Camera hole]
    Phone[Music, calls, notifications] --> Hole
    App --> Firebase[(Firebase)]
```

## License

[MIT](LICENSE). Neko started at the #HackTheKitty hackathon and is made by [Ampersand Labs](https://github.com/LabsAmpersand). It isn't connected to Apple or its Dynamic Island.

Got a cat? Tell us its name on [Instagram](https://www.instagram.com/mpersandlabs/).
