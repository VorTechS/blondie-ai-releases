# Blondie AI

**Blondie is a voice-first personal assistant for Android**: a companion you can talk to, a home screen if you want one, and a collection of skills that help with everyday tasks. Tap the animated companion and ask a question, use the optional wake word, or type a command. You can keep your existing home screen; making Blondie your default launcher is optional.

Blondie is a work in progress. Features, labels, models and available skills vary with the app version, device, permissions and repository. Some functions are still being tested, particularly background location routines, Android Auto and integrations with other apps. Try important actions yourself and check the result in the relevant app.

**Choose where to start:**

- **New to Blondie?** Follow the [first few minutes](GETTING_STARTED.md#start-here-your-first-few-minutes), then use the rest of the guide when you are ready.
- **Want to try a feature?** See [recommended starter skills](GETTING_STARTED.md#recommended-starter-skills), then use the [individual skill guides](SKILL_GUIDES.md) for setup, examples and troubleshooting, the [quick skill reference](SKILL_REFERENCE.md), and [Skills and Everyday Use](SKILLS_AND_EVERYDAY_USE.md).
- **Configuring models or integrations?** See [local AI](GETTING_STARTED.md#7-choose-a-local-ai-model), [speech recognition](GETTING_STARTED.md#8-choose-a-speech-recognition-model), and [bridge or cloud setup](GETTING_STARTED.md#12-optional-a-bridge-or-cloud-provider).
- **Checking permissions or data?** Read [privacy and safety](GETTING_STARTED.md#10-privacy-permissions-and-safety) and the [privacy information](privacy.html).

## What can Blondie help with?

- **Talk and personalise:** choose a companion name and appearance, theme, voice and audio devices. Use tap to speak, optional wake-word listening and optional conversation mode. Training Ground lets you practise without carrying out the practice action.
- **Plan your day:** ask about the time, weather, calendar, lists, reminders, alarms and journeys. Some operations need a calendar, location services, network access or a compatible app.
- **Calls, messages and notifications:** work with supported calls, SMS, WhatsApp and Telegram; hear or review notifications; and configure driving, quiet-hours and notification privacy options. Availability varies by app, device and permissions.
- **See and share:** capture a photo, scan a document or code, ask about an image when a compatible vision model is available, and share supported results. Recent Results can retain selected user-initiated results for a limited time so you can use them later.
- **Use a camera and places:** use the camera pill, import a suitable Google Maps place by sharing it to Blondie, and set up location-based reminders. Place-triggered routines can change a saved contact privacy rule when their conditions are met.
- **Listen:** use Media Player for internet radio, audio stored on the phone and favourites. Its home and mini-player provide playback controls; supported test builds also offer media browsing and playback in Android Auto. See the [Media Player guide](SKILLS_AND_EVERYDAY_USE.md#media-player).
- **Explore:** discover additional skills such as briefings, notes, translation, guided activities, Adventures and Detective when they are available for your build and installed. The Skills screen and in-app Commands guide are the best source for what is active on your phone.

Blondie can interpret supported multi-step requests. For example, “Take a picture, then describe it and send it to myself by WhatsApp” combines capture, a compatible image-description model and WhatsApp sharing. Review the preview and any confirmation before proceeding. The [skills guide](SKILLS_AND_EVERYDAY_USE.md#putting-skills-together) explains what happens when a step is unavailable or needs permission.

## Get Blondie

1. Install the Android build supplied through the project's authorised channel. For a Play test you may need a tester invitation and the Google account that accepted it. Check your invitation or the [project's releases page](https://github.com/VorTechS/blondie-ai-releases/releases) for currently available downloads; a release listing does not guarantee that a public installer is attached.
2. Open Blondie and follow the welcome screens, or use the [Getting Started guide](GETTING_STARTED.md).
3. If you want hands-free speech, allow the microphone when Android asks. Choose other permissions only when you want the corresponding features.
4. Open **SKILLS** on the main screen to review, install and enable the features you want. Open the **gear** for Settings, Training Ground, appearance, voice, AI and other controls.

The Android build described here requires Android 8.0 or later, but processor, hardware, Google Play, account, country and device restrictions can narrow availability. A particular feature can have additional requirements. Android Auto is a phone-to-car integration and depends on a compatible phone, car or head unit, host configuration and supported features; it is not the same thing as an app running on Android Automotive OS.

## What is a skill?

A **skill** gives Blondie a capability: for example, checking the weather, managing a list or sending a supported message. A user-facing skill can contain several individual features. Skills can depend on other skills or on Android capabilities, and an installed skill can be disabled without necessarily deleting the user's existing data.

The app's catalogue shows compatible releases, installed and enabled state, available features, publisher information and access details where those are supplied and verified. Select skills, review the proposed changes and dependencies, then explicitly confirm installation. Review permissions separately: installing a skill does **not** itself grant Android permission. Some built-in or legacy capabilities may already be present; a catalogue item, a downloaded package, an enabled feature and Android permission are different things.

### How the architecture works

Blondie separates the **logical skill** and its feature identities from their platform implementation. The Android host supplies registered implementations and platform adapters for things such as camera, contacts and notifications. A catalogue can describe versions, compatibility and dependencies; the host checks package integrity and publisher trust before activating supported host-backed features. It does not treat an arbitrary downloaded catalogue entry as permission to execute new native code. Availability is checked again when work runs, and stopping a feature blocks new work and requests cancellation of tracked operations. Not every integration has the same maturity or background execution support.

For a request, Blondie first attempts to identify supported commands and plan their order. A chain can pass a result such as an image or text to a later step. Skills may declare result retention separately: selected user-initiated outputs can be stored with a type, privacy classification and expiry for later use. A retained result is not a blanket recording of every conversation. Where an action needs confirmation, Blondie should ask before that action; a step may fail if its skill, permission, model or source item is unavailable. Saved voice routines are named command sequences; place privacy routines are a separate, narrower kind of automation.

The app may use a local model, a configured remote service or both, depending on routing and the operation. **Installing a local model does not automatically make every feature offline.** Network search, online weather, remote AI, downloads, maps, sharing and some voice options can still use a network or another app. See [Choosing local AI and speech models](GETTING_STARTED.md#7-choose-a-local-ai-model) and [Privacy and safety](GETTING_STARTED.md#10-privacy-permissions-and-safety).

## Your data and privacy

You choose which optional permissions and integrations to enable. Notification access can reveal notification contents to Blondie; accessibility-based hands-free sending can interact with other apps. On-device processing can reduce the need to send suitable work to a provider, but check the routing mode, model capability and confirmation shown for the task. Voice focus helps reduce unwanted sound and other voices; **it is not perfect and is not identity verification or a security lock**. [Read the privacy policy](privacy.html).

Blondie is an assistant, not a substitute for your judgement. Review recipients, messages, appointments, navigation and sensitive results. Do not interact with the phone while driving; use supported hands-free controls and comply with local law. Location events and background processing can be delayed, and no safety-critical action should depend on them.

## Where to get help

- [Getting Started: installation, companion, models, voices and Training Ground](GETTING_STARTED.md)
- [Individual skill guides: setup, examples and troubleshooting](SKILL_GUIDES.md)
- [Skills and Everyday Use: examples, chains, privacy, routines and troubleshooting](SKILLS_AND_EVERYDAY_USE.md)
- In Blondie: **Settings → Commands** and **Training Ground**. Search for a command or use the suggested practice phrases.
- [Releases and available downloads](https://github.com/VorTechS/blondie-ai-releases/releases)
- [Privacy information](privacy.html)

The guides are for the Android app and describe capabilities present in the current development line; the build available to you may differ. They are not a promise that every feature is enabled, available in every region or tested on every device.
