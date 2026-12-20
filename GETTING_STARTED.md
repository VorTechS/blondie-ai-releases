# Getting Started with Blondie

This guide assumes you are new to Blondie and may not have set up an Android assistant before. You do not need to do everything at once. Start with the welcome tour, a microphone and one simple question; add other features when you want them.

**In this guide:** [Install and open](#1-install-and-open-blondie) · [Learn the screen](#2-learn-the-main-screen) · [Make Blondie yours](#3-make-blondie-yours) · [Choose a voice](#4-choose-blondies-speaking-voice) · [Practise safely](#5-practise-in-training-ground) · [Focus on your voice](#6-help-blondie-focus-on-your-voice) · [Local AI](#7-choose-a-local-ai-model) · [Speech recognition](#8-choose-a-speech-recognition-model) · [Skills](#9-add-and-manage-skills) · [Privacy](#10-privacy-permissions-and-safety) · [Help](#11-if-something-doesnt-work)

> Screens and labels can differ by app version, phone and enabled skills. Some options appear only in **ADVANCED** settings or the **EXPERIMENTAL** tab. Android permission screens also vary by manufacturer.

## 1. Install and open Blondie

1. Obtain the app from the authorised channel provided by the project. For an internal Play test, accept the tester invitation with the intended Google account and follow that invitation to install. If an installer is offered separately, use only an installer you trust and follow your phone's installation prompts. The [releases page](https://github.com/VorTechS/blondie-ai-releases/releases) shows what is currently published; not every release has an installer attached.
2. Open **Blondie**. If the welcome tour appears, follow it to choose audio, enter a name if you want, practise a question and optionally enable the wake word. You can change your choices later. If a permission request appears, read it and choose what you want to allow.
3. You may use Blondie like an ordinary app. If you want her as your home screen, choose Blondie in Android's **Default apps → Home app** settings. The exact path can differ on your phone. You can switch back to your previous home app in the same Android settings.
4. You need an Android phone supported by the build, sufficient free storage for any models you download and an internet connection for downloads and online features. Android 8.0 or later is the build's minimum, but not every phone meets the other hardware or processor requirements.

**Permissions:** microphone access is needed for spoken input; other access is requested for the feature that needs it. You do not need to grant everything to try Blondie. See [Privacy, permissions and safety](#10-privacy-permissions-and-safety).

## 2. Learn the main screen

- **Companion / eye:** tap it to speak. Wait for the listening indication, say “What time is it?” and pause. If a finish button is shown, you can tap it when you have finished.
- **Pencil / text input:** show the typing field if you prefer not to speak. Type a request and tap **SEND**.
- **Gear:** open Settings. Look for **KEY FEATURES**, **EXPERIMENTAL**, **COMMANDS**, **TRAINING GROUND**, and the Settings search box. Use **ADVANCED** if a setting is hidden in the simpler view.
- **SKILLS:** browse available skills, view their details and manage installation or enabled state.
- **APPS:** find and open apps installed on your phone.
- **MUTE:** controls Blondie's spoken output and associated input behaviour. If she is not responding, check the mute state before changing other settings.
- **Camera icon:** opens the viewfinder if the camera feature is available and enabled. Its large shutter captures a photo. The microphone button lets you ask about the view; asking about images requires a compatible model or configured provider.

A status label tells you whether Blondie is listening or processing. Give her time to finish before retrying. Some results are shown on screen as well as spoken. **Cancel** stops a pending interaction; review a confirmation before agreeing to send, delete or otherwise change something.

### Try the wake word, if you want it

The wake word lets Blondie listen for her chosen name before a command. It is optional: the eye and typed input work without it. In **Settings → Voice & Hearing**, look for the wake-word setting and choose its scope. Say the name and the whole request together, for example “Blondie, what time is it?” The wake word can be restricted by driving, lock, quiet-hours or battery settings. A renamed companion is used as the wake name, but actual recognition depends on the configured wake system; practise after changing it.

Wake listening can use more battery and may be affected by Android background restrictions. Follow the listening indicators and make sure people nearby know when a microphone is active. **Conversation mode** is a separate optional setting that can listen briefly for follow-ups after a conversation begins; it ends on silence or when stopped as shown in the app.

## 3. Make Blondie yours

1. Tap the **gear**, choose **KEY FEATURES**, and open **COMPANION & APPEARANCE**. If you cannot see it, clear Settings search and return to Key Features.
2. Enter a **Companion Name & Wake Word** if you want something other than Blondie, and an **Owner Name** if you want her to address you by name. Finish editing or move out of the field so the change is saved.
3. Tap **CHOOSE APPEARANCE** to preview and select an available companion. Some releases also offer downloadable or importable appearance packs; use only packs from a source you trust. Availability depends on the build and catalogue.
4. Tap a **Theme Colour** swatch. Supported parts of the companion and interface use the selected theme.
5. In the same section you can show or hide the camera icon and adjust photo capture sound. Some phones require a shutter sound even when Off is selected.
6. Optional settings such as blinking, clock hands, personality and conversation can be adjusted later. Personality and automatic memory are separate choices; do not assume a conversation is remembered just because conversation mode is on.

Changes are personal preferences, not authentication. If you share your phone, consider what names, messages, notifications and memories are visible to someone else.

## 4. Choose Blondie's speaking voice

There are three different things that are easily confused:

| Thing | What it does |
| --- | --- |
| **Speaking voice / TTS** | Turns Blondie's written answer into sound. |
| **Speech recognition model** | Turns what you say into words for Blondie to interpret. |
| **Local AI / LLM** | Helps with compatible conversation, planning or image tasks; it is not the microphone or speaking voice. |

To change the speaking voice:

1. In **Settings → KEY FEATURES → VOICE & HEARING**, check **Spoken Voice Replies** is on.
2. Find **Blondie TTS Voice** and tap **CHANGE VOICE**.
3. Use **PLAY** to listen to an available voice, then tap the voice you want. You can return to **System Default Voice**. The list comes from the text-to-speech engines and voices available on your phone; it will differ between devices.
4. Adjust **Voice Pitch** if you wish. In **Training Ground**, choose the voice assistant speaker and use **TEST SPEAKER**.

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
2. Tap a skill to read its description, features, publisher/access information where available, compatibility and installed state. A skill listed in the catalogue is not necessarily installed or enabled.
3. For an available skill, choose **ADD TO INSTALL** (or the equivalent selection shown), return to the list and select other skills if you wish. Tap **REVIEW SELECTION**, read the proposed skills, dependencies and changes, and confirm only if you agree. Wait for the result.
4. Open an installed skill's details to **ENABLE SKILL** or **DISABLE SKILL**, or manage individual features where offered. A settings gear beside an installed skill opens settings belonging to that skill when available. Labels and the exact selection flow can vary with the app version.
5. Android may ask separately for a permission when a feature is used. Installing or enabling a skill does not grant Android permissions. A skill can also require a model, another skill, an installed app or an internet connection.
6. To remove a package, review the displayed uninstall/dependency choices before confirming. Some built-in features or saved content may remain; do not assume either that all data will be deleted or that all integrations continue working.

For concrete examples, see [Skills and Everyday Use](SKILLS_AND_EVERYDAY_USE.md). If a skill does not appear, its catalogue, your build or the phone may not support it yet. Check for a compatible app update and try discovery later.

### Try the Media Player

Install and enable **Media Player** from Skills. If you previously installed Radio, the updated app recognises that existing skill and keeps saved stations; you do not need to install a second Radio skill. Tap the music-note pill on Blondie's home screen to open the player. Choose **Radio**, **Stored media** or **Favourites**; use the search box to narrow the current list. Choose **Add station** to look up a station or enter its stream address, tap play beside an item, and use the heart to add or remove a favourite. Android may ask for access to audio files when you choose stored media. On the phone, the mini-player also appears on Blondie's home while something is playing. See [Media Player](SKILLS_AND_EVERYDAY_USE.md#media-player) for voice commands, stream information and Android Auto.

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
| A skill or setting is missing | Check the installed/enabled state, dependencies, app version, permissions and whether **ADVANCED** is selected. Use the Settings search or in-app Commands guide. |
| Place or privacy rule didn't run | Check saved place, monitoring permissions, time window, driving condition, rule/master/app switches and sender link. Android can delay location events. |
| A message didn't send | Review the recipient, confirmation, app installation, permissions and accessibility setup. Check the destination app; do not assume delivery from a spoken request alone. |

For individual examples and the limits of chains and retained results, continue with [Skills and Everyday Use](SKILLS_AND_EVERYDAY_USE.md). Return to the [project overview](README.md).

## 12. Optional: a bridge or cloud provider

You do not have to configure a cloud provider or a personal Blondie bridge to explore the interface or use a supported local phone command. They are optional ways to provide additional AI capabilities; which features can use them depends on your build, routing and provider.

- **Cloud provider:** in the advanced **AI & MODELS** settings, switch off the Blondie server connection if you intend to use the standalone provider configuration. Enter only your own supported provider key in the appropriate protected field, tap **DISCOVER MODELS**, then use **PICK PRIMARY** if offered. An API key is like a password: never paste it into a chat, share it with another user or publish it. A provider can charge for use and receives the data you send to it; check its terms, billing and privacy policy. A “free” label does not promise unlimited free use.
- **Personal bridge:** if someone operates a compatible Blondie server for you, ask them for its secure address and pairing instructions. Enter the details in the bridge settings and follow the app's pairing flow. A Play build requires the secure connection described in the app. The bridge is another computer/service, not a model downloaded to your phone.
- **Choose the route deliberately:** check Routing Mode and **CONFIGURE SKILL & MODEL ROUTING**. An installed local model may be used for compatible tasks, but network features and explicitly configured remote routes remain separate. If a task or model is not compatible, Blondie may report that it is unavailable or use a permitted fallback; do not assume that sensitive material stayed on the phone merely because a local model is installed.

You can leave these options unconfigured if you do not want them. Do not replace a working repository or bridge URL with an example address from the internet.
