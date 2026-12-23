# Getting Started with Blondie

Screenshots and checked screen labels below are from Blondie 1.4.43 (build 443) on an Android emulator. Your version, colours, available skills and phone may look different.

This guide assumes you are new to Blondie and may not have set up an Android assistant before. You do not need to do everything at once. Start with the welcome tour, a microphone and one simple question; add other features when you want them.

**In this guide:** [Install and open](#1-install-and-open-blondie) · [Learn the screen](#2-learn-the-main-screen) · [Make Blondie yours](#3-make-blondie-yours) · [Choose a voice](#4-choose-blondies-speaking-voice) · [Practise safely](#5-practise-in-training-ground) · [Focus on your voice](#6-help-blondie-focus-on-your-voice) · [Local AI](#7-choose-a-local-ai-model) · [Speech recognition](#8-choose-a-speech-recognition-model) · [Skills](#9-add-and-manage-skills) · [Privacy](#10-privacy-permissions-and-safety) · [Help](#11-if-something-doesnt-work)

## Start here: your first few minutes

You can try Blondie without changing your phone's home screen, creating an AI account or granting every permission. Keep this guide open on another device if that makes following the steps easier.

1. **Install and open:** Use the project’s authorised installation channel. If you are a Play tester, accept the invitation with the Google account you will use on the phone. Open **Blondie** from your apps.
2. **Follow the welcome tour if offered:** Choose the audio devices you want to use; **Automatic** is a reasonable starting point. You can change your name and other choices later. To return to the tour, open Settings using the gear and look for **WELCOME TOUR**.
3. **Try typing first:** Tap the pencil or text input, type “What time is it?” and tap **SEND**. Look for the answer. If the command is unavailable, check that its skill is installed and enabled; use **SKILLS** to inspect available features.
4. **Try speaking:** Tap the companion, allow microphone access if you want to speak, then say “What time is it?” and pause. If the app asks for a speech model, follow its download instructions; a network connection and free space may be needed. You can continue using typed input if you prefer.
5. **Check the result:** If you see text but hear nothing, check the phone's volume, **MUTE** and **Spoken Voice Replies**. For microphone or speaker checks, open the gear and **TRAINING GROUND**. Practice explains what an action would do without carrying it out.
6. **Add one feature when ready:** Open **SKILLS**, read a skill's description and dependencies, then install and enable it if offered. Give Android access only when you want the associated feature. Try a simple example and check the result.

For a suggested first download, see [Recommended starter skills](#recommended-starter-skills).

**For better battery life, start with wake-word listening off.** You can still tap the companion to speak or type a request. You can enable hands-free wake-word listening later if you prefer.

You can stop here and return later. To make Blondie your home screen, set up a wake word, choose a voice, or add models, follow the relevant sections below. If anything looks different, use the app's labels and ask your build provider for help.

### Choose your next step

| I want to... | Go to |
| --- | --- |
| Understand the buttons or use the wake word | [Learn the main screen](#2-learn-the-main-screen) |
| Change the companion or speaking voice | [Make Blondie yours](#3-make-blondie-yours) · [Choose a voice](#4-choose-blondies-speaking-voice) |
| Practise safely or fix audio | [Training Ground](#5-practise-in-training-ground) · [Troubleshooting](#11-if-something-doesnt-work) |
| Add features and see examples | [Starter skills](#recommended-starter-skills) · [Manage skills](#9-add-and-manage-skills) · [Everyday use](SKILLS_AND_EVERYDAY_USE.md) |
| Understand permissions and data | [Privacy and safety](#10-privacy-permissions-and-safety) |
| Configure local models, a bridge or cloud provider | [Local AI](#7-choose-a-local-ai-model) · [Speech recognition](#8-choose-a-speech-recognition-model) · [Bridge and cloud](#12-optional-a-bridge-or-cloud-provider) |

> Screens and labels can differ by app version, phone and enabled skills. Some options appear only in **ADVANCED** settings or the **EXPERIMENTAL** tab. Android permission screens also vary by manufacturer.

## 1. Install and open Blondie

1. Obtain the app from the authorised channel provided by the project. For an internal Play test, accept the tester invitation with the intended Google account and follow that invitation to install. If an installer is offered separately, use only an installer you trust and follow your phone's installation prompts. The [releases page](https://github.com/VorTechS/blondie-ai-releases/releases) shows what is currently published; not every release has an installer attached.
2. Open **Blondie**. If the welcome tour appears, follow it to choose audio, enter a name if you want, practise a question and optionally enable the wake word. You can change your choices later. If a permission request appears, read it and choose what you want to allow.
3. You may use Blondie like an ordinary app. If you want her as your home screen, choose Blondie in Android's **Default apps → Home app** settings. The exact path can differ on your phone. You can switch back to your previous home app in the same Android settings.
4. You need an Android phone supported by the build, sufficient free storage for any models you download and an internet connection for downloads and online features. Android 8.0 or later is the build's minimum, but not every phone meets the other hardware or processor requirements.

![Welcome tour audio screen with automatic microphone and speaker choices, speaker test, microphone boost and wait-after-speaking controls.](images/welcome-step-2.png)

*Automatic is a practical starting point for the microphone and speaker.*

**Permissions:** microphone access is needed for spoken input; other access is requested for the feature that needs it. You do not need to grant everything to try Blondie. See [Privacy, permissions and safety](#10-privacy-permissions-and-safety).

## 2. Learn the main screen

![Blondie main screen showing the companion in the centre, settings gear at the top, pencil near the bottom and SKILLS button.](images/main-screen.png)

*The main screen in build 443. Tap the gear for Settings or SKILLS to browse features.*

- **Companion / eye:** tap it to speak. Wait for the listening indication, say “What time is it?” and pause. If a finish button is shown, you can tap it when you have finished.
- **Pencil / text input:** show the typing field if you prefer not to speak. Type a request and tap **SEND**.
- **Gear:** open Settings. Look for **KEY FEATURES**, **EXPERIMENTAL**, **COMMANDS & HELP**, **TRAINING GROUND**, and the Settings search box. Use **ADVANCED** if a setting is hidden in the simpler view.
- **SKILLS:** browse available skills, view their details and manage installation or enabled state.
- **APPS:** find and open apps installed on your phone.
- **MUTE:** controls Blondie's spoken output and associated input behaviour. If she is not responding, check the mute state before changing other settings.
- **Camera icon:** opens the viewfinder if the camera feature is available and enabled. Its large shutter captures a photo. The microphone button lets you ask about the view; asking about images requires a compatible model or configured provider.

A status label tells you whether Blondie is listening or processing. Give her time to finish before retrying. Some results are shown on screen as well as spoken. **Cancel** stops a pending interaction; review a confirmation before agreeing to send, delete or otherwise change something.

### Try the wake word, if you want it

![Welcome tour wake-word screen with the optional wake-word listening switch off.](images/welcome-step-5.png)

*In the welcome tour, leave Wake-word listening off for the battery-saving starting option.*

**Recommended to start: leave wake-word listening off to save battery.** Blondie will not continually listen for her name, but you can still tap the companion to speak or type a request. In the welcome tour, leave **Wake-word listening** off. To change it later, open **Settings → KEY FEATURES → VOICE & HEARING**, find **Wake word**, and choose **Off**. The available choices may also include driving only and always. If the setting is missing, check that the relevant voice feature is enabled and search Settings for “wake”.

The wake word lets Blondie listen for her chosen name before a command. It is optional: the eye and typed input work without it. In **Settings → Voice & Hearing**, look for the wake-word setting and choose its scope. Say the name and the whole request together, for example “Blondie, what time is it?” The wake word can be restricted by driving, lock, quiet-hours or battery settings. A renamed companion is used as the wake name, but actual recognition depends on the configured wake system; practise after changing it.

Wake listening can use more battery and may be affected by Android background restrictions. Follow the listening indicators and make sure people nearby know when a microphone is active. **Conversation mode** is a separate optional setting that can listen briefly for follow-ups after a conversation begins; it ends on silence or when stopped as shown in the app.

## 3. Make Blondie yours

1. From Blondie’s main screen, tap the **gear** to open Settings. Choose **KEY FEATURES**, then open **COMPANION & APPEARANCE**. If you cannot see it, clear Settings search and return to Key Features.
2. Enter a **Companion Name & Wake Word** if you want something other than Blondie, and an **Owner Name** if you want her to address you by name. Finish editing or move out of the field so the change is saved.
3. Tap the appearance button, labelled with the current choice, for example **APPEARANCE: EYE**. Browse the available companions and select the one you like. Return to the main screen to see your choice. You can come back and change it as often as you like. Some releases also offer downloadable or importable appearance packs; use only packs from a source you trust. Availability depends on the build and catalogue.
4. Tap a **Theme Colour** swatch. Supported parts of the companion and interface use the selected theme.
5. In the same section you can show or hide the camera icon and adjust photo capture sound. Some phones require a shutter sound even when Off is selected.
6. Optional settings such as blinking, clock hands, personality and conversation can be adjusted later. Personality and automatic memory are separate choices; do not assume a conversation is remembered just because conversation mode is on.

![Companion appearance settings with an eye preview, APPEARANCE: EYE button, import button and theme colours.](images/companion-appearance.png)

*The appearance button shows the current selection.*

![Appearance chooser listing built-in companions and a search field.](images/appearance-chooser.png)

*Browse the available appearances; select one or use Cancel to keep the current choice.*

Changes are personal preferences, not authentication. If you share your phone, consider what names, messages, notifications and memories are visible to someone else.

## 4. Choose Blondie's speaking voice

There are three different things that are easily confused:

| Thing | What it does |
| --- | --- |
| **Speaking voice / TTS** | Turns Blondie's written answer into sound. |
| **Speech recognition model** | Turns what you say into words for Blondie to interpret. |
| **Local AI / LLM** | Helps with compatible conversation, planning or image tasks; it is not the microphone or speaking voice. |

During the welcome tour, the **Tell me about you** screen also offers **VOICE: SYSTEM DEFAULT** and **PREVIEW VOICE**. Your name and email are optional; the screen says email is used for a server profile and is not needed for standalone use.

![Welcome tour profile screen with optional name and email fields, spoken replies switch, system default voice button and preview voice button.](images/welcome-step-3.png)

![Choose Blondie’s voice dialog showing System Default Voice and other available voice names.](images/voice-picker.png)

*Voice names depend on the engines and voices available on the device.*

To change the speaking voice:

1. In **Settings → KEY FEATURES → VOICE & HEARING**, check **Spoken Voice Replies** is on.
2. Find **Blondie TTS Voice** and tap **CHANGE VOICE**.
3. Use **PLAY** to listen to an available voice, then tap the voice you want. You can return to **System Default Voice**. The list comes from the text-to-speech engines and voices available on your phone; it will differ between devices.
4. Return to Voice & Hearing and adjust **Voice Pitch** if you wish. In **Training Ground**, choose the voice assistant speaker and use **TEST SPEAKER**. Raise your phone’s media volume if you cannot hear the preview.
5. If the voice you want is missing, check the available **voice engine** and its installed voices on your phone. **CHANGE VOICE ENGINE** is an advanced option; a different engine or voice may need a separate download or internet connection. You can stay with the system default and change it later.

**A simple starting choice:** keep the system default voice, test it, and change it only if you want a different sound. The speaking voice is separate from the model that recognises your speech.

An Android or provider voice may require an additional phone download or network access. Prefer an on-device voice when available if offline speech matters, and test it with the network disconnected. Installing a local AI model does not automatically install a particular Android speaking voice.

## 5. Practise in Training Ground

Training Ground helps you check your microphone, speaker and command recognition **without carrying out the practice action**. It is a good place to make mistakes.

1. Open **Settings → TRAINING GROUND**. If sound is muted, unmute first.
2. Under **Your audio**, leave the microphone and speaker on **Automatic** initially, or select the device you intend to use. Tap **TEST SPEAKER** to check output.
3. Look at **Try saying…** and tap **ANOTHER IDEA** for another example. You can also type a phrase and tap **PRACTISE TYPED COMMAND**.
4. Tap **TAP TO SPEAK INSTEAD** and say the example, or use **PRACTISE WITH WAKE WORD** and say the name and request together. Use **I'M FINISHED** or **CANCEL** if shown.
5. Compare **YOU** (what Blondie heard) with **BLONDIE** (what she understood or would do). If it is wrong, retry slowly, check the microphone route and try a shorter phrase. **HAVING TROUBLE?** offers further checks and playback where available.
6. If your voice is cut off, increase **Wait after I stop speaking** a little. If the level is consistently too low, cautiously adjust microphone boost. A full meter can mean clipping; it is not the target. Compare Android noise suppression on and off if your device supports it.

Practice is not a final end-to-end test of sending messages, writing to a calendar or working in a car. Try those features separately and review their real confirmation screens. Training audio can be kept temporarily for playback; only share recordings if you choose to do so and understand who receives them.

## 6. Help Blondie focus on your voice

**Focus on my voice** is especially useful where a television, passengers, conversations or other background sound compete with your commands. It uses a voice sample to help reduce other voices and noise during command capture. It may increase processing time and battery use.

It is **not 100% accurate**. It may miss your words, include someone else's voice or behave differently with a headset, car microphone, music or a noisy room. It is not speaker authentication and does not prevent another person from using the phone. Do not rely on it to protect private data, authorise an action or guarantee that other voices cannot be heard.

### Record your sample

1. Open **Settings → TRAINING GROUND**. Finish any current interaction and make sure the microphone is not muted.
2. Choose the microphone you normally use. Go to a quiet room, keep the phone or microphone at a comfortable normal distance, and avoid music or another person speaking.
3. Find **Focus on my voice** and tap **RECORD MY VOICE**. Allow microphone access if Android asks.
4. Wait for the recording instruction, then read the sentence shown in the app clearly at your normal speaking volume. Recording lasts about six seconds; keep speaking through the sample rather than leaving a long silence.
5. Wait for preparation to finish. If successful, the app says the sample was saved and Focus on my voice is on. Try several practice commands. If it did not hear enough speech, record again in a quiet room.
6. Use **DELETE SAMPLE** to remove the saved sample and turn off focus. The sample is stored on the phone for this purpose; it is not a password or proof of identity.

You can turn **Focus on my voice** on or off in Training Ground or the corresponding Voice & Hearing setting. **Focus during wake-word listening** is an additional option, not the same switch: it requires a saved sample, Focus on my voice and the **Custom** battery mode. **Stop after my voice** is another, distinct option that helps decide when to stop listening; its description warns that other voices can still be included in audio sent to speech recognition.

If a guest needs to speak to Blondie, focus may reduce or exclude their voice; turn it off for that interaction. Features that recognise consenting guests have their own settings and consent requirements. Voice interruption while Blondie speaks also has its own requirements and may not be available with Focus on my voice enabled.

## 7. Choose a local AI model

A local AI model is a downloaded file that the phone runs for supported tasks. It can be large, take time to load and use substantial memory, battery and storage. A smaller compatible model is a sensible first experiment on a modest phone; a vision task needs a model that actually supports vision. Model availability and licences can change.

An offered or downloaded model is not a guarantee that it will run on your particular device. Try a short question after setup. If Blondie closes or the model cannot respond, reopen the app, check the model's requirements and available storage, and try a different compatible model or routing option. A local-model crash was observed in build 1.4.43 on an Android emulator; its cause has not been established, and that result does not establish how your phone will behave.

1. Connect to a suitable Wi-Fi network, charge the phone and allow plenty of free storage. Ask the person providing your Blondie build for the **model repository address** if you have not been given one. A repository can be unavailable or temporarily offline; do not paste an address you do not trust.
2. Open **Settings → EXPERIMENTAL → MODEL REPOSITORY**. Enter the repository's direct HTTPS address if needed, then tap **DISCOVER REPOSITORY MODELS**. Play builds require a suitable secure direct address. Check the status message.
3. Read each model's description, size and compatibility. Choose a compatible model for the task you want and tap **DOWNLOAD**. Some models require you to review and accept their terms before download. Do not accept terms you do not understand. Wait for download and verification to complete; if a paused download is offered, use **RESUME**.
4. Return to **KEY FEATURES → AI & MODELS → LOCAL ON-DEVICE BRAIN**. If the section is missing, select **ADVANCED**. Check that a compatible model is installed, then tap **CHANGE MODEL** to select the default local model.
5. Review **Routing Mode**. The app offers Hybrid, Local and Remote modes; tap the mode control to cycle. Local and hybrid behaviour also depends on each skill's assignment and model capability. Use **CONFIGURE SKILL & MODEL ROUTING** to inspect or select a compatible model for a skill. A text-only model cannot analyse a photo just because it answers questions.
6. Test with a simple question. First use may be slow while the model loads. If it is unavailable, too slow or memory-constrained, choose a smaller compatible model or a different configured route. Delete unneeded downloads through the app when offered.

**Offline does not mean everything is offline.** The model file must first be downloaded; weather, web search, maps, external apps and online voices may still need connectivity. Hybrid or remote settings can use a configured bridge or cloud provider for eligible tasks. Check the route and privacy information before sending sensitive text or images. A bridge is optional infrastructure and is not needed simply to tap the eye or run a locally supported phone command.

## 8. Choose a speech recognition model

Speech recognition is separate from the local AI model and from the speaking voice. In **Voice & Hearing**, find **SPEECH RECOGNITION MODELS**. Tap **DISCOVER SPEECH MODELS**, then **DOWNLOAD**, **RESUME** or **USE** for an offered model. The screen shows which model is in use. Larger models may need more storage and time. Live drafts and the final transcription may use different available models, as explained in the screen.

If the list is empty, verify the model repository and connection. After changing the model, repeat a few Training Ground phrases. Some languages, accents, microphones and noisy environments work better than others; a model choice cannot guarantee perfect recognition.

## 9. Add and manage skills

1. Return to the main screen and tap **SKILLS**. Search by name, or tap a letter header to jump through the list.

   ![Skills catalogue showing Android Features installed and Assistant Management available, with Review Selection at the bottom.](images/skills-catalogue.png)

   *The catalogue shows whether each item is installed or available; your list may differ.*
2. Tap a skill to read its description, features, publisher/access information where available, compatibility and installed state. A skill listed in the catalogue is not necessarily installed or enabled.

   ![Assistant Management skill details with its description, publisher, access information and Add to Install button.](images/skill-details.png)

   *Example: review a skill’s description and declared access before adding it.*
3. For an available skill, choose **ADD TO INSTALL** (or the equivalent selection shown), return to the list and select other skills if you wish. Tap **REVIEW SELECTION**, read the proposed skills, dependencies and changes, and confirm only if you agree. Wait for the result.
   ![Review Installation screen listing Assistant Management, its publisher and declared access, with Confirm Changes and Back buttons.](images/skills-review.png)

   *Review the proposed installation and access before choosing Confirm Changes; Back returns without installing.*

4. Open an installed skill's details to **ENABLE SKILL** or **DISABLE SKILL**, or manage individual features where offered. A settings gear beside an installed skill opens settings belonging to that skill when available. Labels and the exact selection flow can vary with the app version.
5. Android may ask separately for a permission when a feature is used. Installing or enabling a skill does not grant Android permissions. A skill can also require a model, another skill, an installed app or an internet connection.
6. To remove a package, review the displayed uninstall/dependency choices before confirming. Some built-in features or saved content may remain; do not assume either that all data will be deleted or that all integrations continue working.

For skill-by-skill first steps, see the [Skill reference](SKILL_REFERENCE.md); for practical examples and combinations, see [Skills and Everyday Use](SKILLS_AND_EVERYDAY_USE.md). If a skill does not appear, its catalogue, your build or the phone may not support it yet. Check for a compatible app update and try discovery later.

### Try the Media Player

Install and enable **Media Player** from Skills. If you previously installed Radio, the updated app recognises that existing skill and keeps saved stations; you do not need to install a second Radio skill. Tap the music-note pill on Blondie's home screen to open the player. Choose **Radio**, **Media** or **Favourites**; use the search box to narrow the current list. Choose **Add station** to look up a station or enter its stream address, tap play beside an item, and use the heart to add or remove a favourite. Android may ask for access to audio files when you choose stored media. On the phone, the mini-player also appears on Blondie's home while something is playing. See [Media Player](SKILLS_AND_EVERYDAY_USE.md#media-player) for voice commands, stream information and Android Auto.

### Recommended starter skills

Open **SKILLS** on the main screen. Start with the small selection below if your catalogue offers them. The names can differ between releases: read each description and check its installed and enabled status. An installed skill does not need to be downloaded again. These are recommendations, not a requirement to grant every permission or install every feature.

| Look for | Why start here | First thing to try |
| --- | --- | --- |
| **Android Features** (sometimes shown as **Android**) | Provides supported phone features such as app launching, battery status and handoffs to Android apps. Individual features can need their own access. | Ask “What's my battery level?” or “Open Maps.” |
| **Assistant Management** (companion and assistant settings) | Supports assistant management, including profile and appearance-related actions. The catalogue may use different companion wording in your build; look for the description if the name differs. A companion appearance pack is a separate download from a skill. | Open **Settings → KEY FEATURES → COMPANION & APPEARANCE**, choose a name and preview an appearance. |
| **Voice and Hearing** (in Settings) | Configure spoken replies, microphone and wake-word options. It is a settings section; a separately downloadable skill with this exact name was not verified in build 443. | Keep wake-word listening **Off**, select a speaking voice, and practise in Training Ground. |
| **World Clock** / **Local Time and Date** | Ask the local time or the time in places around the world. World Clock includes Local Time and Date and UTC Time as individual features. | Type or ask “What time is it in Tokyo?” or “What time is it?” |

On a fresh emulator profile, Android Features, Assistant Management and World Clock were available. Selecting all three and confirming the review installed and enabled the selected features; the review listed no additional bundles. A typed “What time is it in Tokyo?” returned Tokyo’s local time. The exact catalogue and defaults may differ in your build. For an unrecognised or ambiguous location, try a major city or specify a region; countries can span more than one time zone.

If one is absent, already installed or named differently, use the catalogue description and your build provider's instructions; don't install an unrelated item just because its name is similar. Some settings may be available before a package is installed, depending on the build. Follow the app's dependency review rather than assuming a particular set is always required.

**Then choose what is useful to you:** try **Notes and Lists** for a shopping list; **Weather** for forecasts; or **Media Player** for radio and audio. Calendar, messaging, notifications and Android Auto are optional: add them when you want them and review their permissions and other requirements. A separate voice engine or voice pack is also optional; start with the phone's system voice. A speech recognition model and a local AI model are separate downloads from skills and from each other.

To install: open each desired skill, choose **ADD TO INSTALL** if offered, then **REVIEW SELECTION**. Read the proposed skills and dependencies, confirm, and wait for completion. Reopen the details to enable the skill or features if necessary. If a download or dependency fails, read the result and retry when the catalogue and network are available. Test the feature in Training Ground or with a simple real command. Android permission prompts are separate and can be declined.

## 10. Privacy, permissions and safety

Android asks for some permissions at the moment you use a feature; others are special access switches in Android Settings. You can say no, and review or revoke access later in Android's app settings. Revoking access may stop the associated feature.

- **Microphone:** speech, wake listening and voice sample recording. Check the listening indicator and tell others when appropriate.
- **Camera:** photos, codes, document scanning and vision. The actual analysis may use an on-device model or a configured remote provider, according to the feature and routing.
- **Contacts and calendar:** finding recipients, managing contacts or working with appointments. Check the selected contact and calendar, particularly before sending or deleting.
- **Notifications:** notification access lets Blondie see notification content. Android's access screen and Blondie's own consent/settings are separate. Under **App Notifications**, set READ, DRIVING and privacy rules to suit you. A rule for a person needs a usable app-supplied identifier or a confirmed link; unmatched notifications use the applicable default.
- **Accessibility / hands-free sending:** optional integration can interact with supported messaging apps. Read the in-app disclosure and turn it on only if you want that automation. Continue to check recipient, message and confirmation; app interfaces may change.
- **Location:** weather, navigation, saved places and place-triggered reminders/routines may need it. Background place monitoring requires the permissions described in the app; Android and Google Play services process location events and events can be delayed.
- **Bluetooth / nearby devices:** audio routing and car features may need this. Phone, SMS and other permissions are only needed for their associated functions.

Notification suppression is an attempt to remove an eligible notification after Android posts it; it may briefly appear or be non-removable. A new rule does not erase old saved history. Voice Focus is a helpful filter, not a privacy boundary. When using a remote AI provider, external search, maps, sharing or navigation, data needed for that action can leave the phone. See the [privacy information](privacy.html) and the app's own disclosures.

## 11. If something doesn't work

| Symptom | Start here |
| --- | --- |
| Blondie doesn't hear you | Check mute, microphone permission and route; use Training Ground. Try tap-to-speak before troubleshooting wake words. |
| Wake word is unreliable | Say the name and command together. Check the wake setting, listening scope, lock/quiet-hours and battery policy; practise in Training Ground. |
| She hears the wrong person | Re-record Focus on my voice in a quiet room, compare microphone routes and reduce noise. It is not perfect; turn it off when another person should speak. |
| No sound | Check **Spoken Voice Replies**, phone volume, speaker route and **TEST SPEAKER**. A Bluetooth device may be taking the audio. |
| No local model | Check internet, repository address, storage, compatibility, terms and download status. Use **CHANGE MODEL** only after a compatible download finishes. |
| Downloaded model does not answer or Blondie closes | Reopen Blondie, check device compatibility and free storage, and try a short question again. If it still fails, choose another compatible model or routing option and report the app version and device. Do not assume a successful download proves the model will run. |
| A skill or setting is missing | Check the installed/enabled state, dependencies, app version, permissions and whether **ADVANCED** is selected. Use the Settings search or in-app Commands guide. |
| Place or privacy rule didn't run | Check the saved place and monitoring, precise/background location and notification permissions; for privacy rules also check the time window, driving condition, app and rule switches and sender link. A place can be saved from a stale location and Android can delay events. See [Places and Navigation](SKILL_GUIDES.md#places-and-navigation). |
| A message didn't send | Review the recipient, confirmation, app installation, permissions and accessibility setup. Check the destination app; do not assume delivery from a spoken request alone. |

For individual examples and the limits of chains and retained results, continue with [Skills and Everyday Use](SKILLS_AND_EVERYDAY_USE.md). Return to the [project overview](README.md).

## 12. Optional: a bridge or cloud provider

You do not have to configure a cloud provider or a personal Blondie bridge to explore the interface or use a supported local phone command. They are optional ways to provide additional AI capabilities; which features can use them depends on your build, routing and provider.

- **Cloud provider:** in the advanced **AI & MODELS** settings, switch off the Blondie server connection if you intend to use the standalone provider configuration. Enter only your own supported provider key in the appropriate protected field, tap **DISCOVER MODELS**, then use **PICK PRIMARY** if offered. An API key is like a password: never paste it into a chat, share it with another user or publish it. A provider can charge for use and receives the data you send to it; check its terms, billing and privacy policy. A “free” label does not promise unlimited free use.
- **Personal bridge:** if someone operates a compatible Blondie server for you, ask them for its secure address and pairing instructions. Enter the details in the bridge settings and follow the app's pairing flow. A Play build requires the secure connection described in the app. The bridge is another computer/service, not a model downloaded to your phone.
- **Choose the route deliberately:** check Routing Mode and **CONFIGURE SKILL & MODEL ROUTING**. An installed local model may be used for compatible tasks, but network features and explicitly configured remote routes remain separate. If a task or model is not compatible, Blondie may report that it is unavailable or use a permitted fallback; do not assume that sensitive material stayed on the phone merely because a local model is installed.

You can leave these options unconfigured if you do not want them. Do not replace a working repository or bridge URL with an example address from the internet.
