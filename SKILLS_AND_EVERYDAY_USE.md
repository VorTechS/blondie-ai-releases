# Skills and Everyday Use

Blondie can listen to a request, recognise an available skill and carry out its supported action. You can tap the companion, use the optional wake word, or type. This guide explains what to try and what each kind of action may need.

**Before you start:** [Getting Started](GETTING_STARTED.md) explains installation, settings, models, Training Ground and permissions. Not all skills below are installed on every build. Check **SKILLS** for the current catalogue and enabled state, and **Settings → COMMANDS** for examples that are active on your phone. Features and exact wording can vary by version.

For a skill-by-skill list with first steps and prerequisites, see the [Skill reference](SKILL_REFERENCE.md).

## How to use this guide

Examples are things to try, not guarantees that every variation will be understood. Replace example names with your own contacts and places. If Blondie asks for clarification or confirmation, wait and review what she understood. A skill can require another feature, Android access, a model, an external app or a network service. If the app reports that something is unavailable, do not assume it happened.

Training Ground is useful for testing phrases safely: it explains practice actions without performing them. For real actions, start with something low risk and verify the result in the destination app.

## A quick tour of skills

| Area | What it can help with | Try saying | What to know |
| --- | --- | --- | --- |
| Time and date | Read the local time or ask for the time in places around the world. | “What time is it?”; “What time is it in Tokyo?” | World Clock must be available and enabled. If a place is ambiguous or unrecognised, try a city or specify a region; some countries span multiple time zones. |
| Battery and phone | Check battery level or open supported device controls and apps. | “What's my battery level?”; “Open maps.” | Some controls open Android settings rather than changing them silently. |
| Weather | Read current or forecast information. | “What's the weather tomorrow?” | Weather normally needs network access; local weather may need location. |
| Calendar | Find or create supported appointments and plan a journey to the next one. | “What's on my calendar?”; “When was my last dentist appointment?” | Calendar access, a selected calendar and suitable details may be needed. Review before saving or deleting. |
| Lists | Add, read, edit and manage shopping or other lists. | “Add eggs and milk to my shopping list.” | Notes and Lists must be available and enabled. |
| Notes and memory | Save and find explicit personal notes. | “Remember that I like oat milk.” | Explicit notes are distinct from optional automatic conversation memory. Photos and locations require additional access. |
| Timers and alarms | Set a timer or manage supported alarms and alarm groups. | “Set a timer for five minutes”; “List my alarm groups.” | Android clock or exact-alarm permissions may be required, depending on the action. |
| Places and navigation | Open directions, remember a place, or set a place reminder. | “Save this place as home”; “Remind me to buy milk when I get to home.” | Save the place first. Background monitoring needs additional permissions and can be delayed. |
| Calls and contacts | Find a number or start a call. | “Find Alex's number”; “Call Mum.” | Contacts and phone permissions may be needed; verify the person and number. |
| SMS, WhatsApp and Telegram | Prepare messages or supported replies. | “Text Alex saying hello”; “Send a WhatsApp to Alex saying hello”; “Telegram Alex saying hello.” | The destination app and appropriate access must be available. Review the recipient and content; hands-free sending is optional. |
| Notifications | Read, open, filter or reply to supported notifications. | “Read my notifications”; “Clear my WhatsApp notifications”; “Reply saying hello and thank you.” | Notification access and Blondie's disclosure/settings are separate. An app may not expose a usable sender or reply action; Android may not allow every notification to be cleared. |
| Quiet and driving | Adjust notification behaviour and set up car-related audio. | “Turn on quiet hours”; “Enable driving mode”; “Diagnose my car connection.” | Bluetooth, Android and car-host capabilities differ. Set up and test while safely parked. |
| Meeting mode | Temporarily suppress suitable interruptions. | “I'm in a meeting for 30 minutes.” | Review its settings and calendar permissions if using appointment-related behaviour. |
| Camera and vision | Take a photo or describe a supported image. | “Take a picture”; “Take a picture and describe it.” | Camera permission and a compatible vision model or configured provider are needed for image analysis. |
| Documents and codes | Scan and read a document or scan a QR code. | “Scan a document”; “Scan a QR code.” | Camera access and, for document reading, an appropriate on-device model may be needed. Opening and sending links can require confirmation. |
| Translation | Translate supported text. | “Translate hello into Spanish.” | Model and network needs depend on the configured route and language. |
| Sharing | Use an item explicitly shared to Blondie. | Share an item to Blondie, review it, then ask “Summarize this article.” | Shared links are fetched when requested. Content may be sent to the selected analysis provider. |
| Media Player | Play internet radio and stored audio, and browse favourites. | “Play radio 1”; “What's playing?”; “Reconnect radio.” | Radio needs a working stream and network; stored audio needs phone access. Some streams do not provide track information. |
| Briefings | Bring together available information providers. | “Good morning.” | The briefing uses whichever configured providers are available; it may omit unavailable information. |
| Parcels | Review recognised parcel updates. | “Where are my parcels?” | Depends on relevant notifications and the enabled feature; it is not a guarantee of carrier status. |
| Routines | Save and run a named command sequence. | “List my routines”; “Run routine morning.” | A voice routine is not automatically a background trigger. Some place-based privacy routines are configured separately. |
| Assistant and appearance | Change supported appearance settings, use conversation mode or review diagnostics. | “Set theme to blue”; “Start conversation mode”; “Diagnose yourself.” | Use the in-app settings for the available options. |

Other features may include business-card scanning, photo descriptions, consenting guest features, guided activities, Adventures or Detective. They require the relevant installed skill and any dependencies. Some are experimental or may not be offered by your current catalogue. Do not enable a feature for another person without explaining what it does and obtaining any necessary consent.

## Install, enable and configure a skill

1. Tap **SKILLS**, search for an item and open it. Read the feature description, available publisher and access details. If the catalogue cannot provide verified details, the app says so rather than inventing them.
2. If offered, add it to the installation selection. Review the selection and dependencies and confirm. A missing or blocked download can leave the desired feature unavailable; read the result.
3. Open its details to enable or disable the skill or individual features. Some skills have a settings gear in the list, or settings in a shared section of the main Settings screen.
4. Grant any Android access you choose when prompted. Android grants permission to the app; the catalogue does not grant it by installing a package.
5. Check the action with a simple example in **Settings → COMMANDS** or Training Ground. If the feature depends on a model, install and select a compatible one as described in [Getting Started](GETTING_STARTED.md#7-choose-a-local-ai-model).

Disabling is not necessarily the same as uninstalling. An installed but disabled feature may be unavailable to commands, background work and routines. Do not assume removing a skill removes every note, preference or other piece of user data, or that its dependencies are removed automatically. Review what the app says before confirming.

## Putting skills together

A **chain** is one request with more than one supported action. Blondie tries to work out the steps and pass suitable results from one to the next. For example:

1. **Time and weather:** “What time is it and what's the weather tomorrow?” Two information skills run in sequence. Weather needs its normal service and location configuration.
2. **Photo and description:** “Take a picture and describe it.” The camera creates the image; a compatible vision capability describes it. Review the frame or capture prompt if shown.
3. **Photo, description and sharing:** “Take a picture, then describe it and send it to myself by WhatsApp.” This uses camera, vision and WhatsApp. Review the image, recipient and content, then confirm or cancel the send. Check WhatsApp if delivery matters.
4. **Scan and read:** “Scan this document and read it.” Capture comes first; document reading needs an appropriate model. A clear, well-lit page improves results.
5. **Scan and send a link:** “Scan this QR code and send the link to Sarah on WhatsApp.” Check the decoded link and recipient before confirming. A code can contain an unsafe or unexpected address.
6. **Screenshot and description:** “Take a screenshot and describe it.” Android may ask you to approve screen capture. Review what is on screen before sharing or analysing it.

If a required skill, model, permission, recipient or result is missing, Blondie may ask a question or stop. A later step should not be assumed to have happened just because an earlier one did. If a long request is misunderstood, try each step separately, or use **then** between actions. Android Auto and background wake have more limited capabilities than the foreground phone; do not assume a phone chain is available in a car or while the app is closed.

## Use something later: Recent Results

A chain is not the only way to reuse a result. Supported user-initiated results can be retained for a limited period. For example:

1. Open the camera and take a picture using the shutter.
2. Later, open **Recent Results** from Settings. Choose **View** to inspect the photo before deciding, or use the available **USE** or **SHARE** actions.
3. Ask Blondie what you want to do with the selected result, or follow the share flow and confirm as required.

Calendar results, photos, scans, translations and some other supported outputs can also be retained. Each skill declares the result type, privacy category and expiry; different results can have different lifetimes. Results can expire or be deleted, and may be unavailable while the phone is locked. This is not a complete permanent history or a substitute for checking the source app. Deleting a result from Blondie's recent list does not necessarily delete a separate gallery photo or source appointment.

## Notification privacy, app defaults and contact links

Open **Settings → App Notifications** and configure the apps you want Blondie to handle. READ and DRIVING control announcements in their respective modes; each app's privacy-rule switch and individual rule toggles are separate controls.

A privacy action can show a neutral notification in Blondie, hide it from Blondie while leaving Android's notification, or attempt to suppress and remove an eligible notification from the shade. A normal/allow exception permits ordinary handling, subject to the other app and driving switches; it is not a promise that every notification will be spoken. Shade removal occurs after Android posts the notification, may be briefly visible, and cannot reliably remove every notification. Existing saved history is not erased when you add a rule.

In an application's privacy settings, you can choose a default and add contact or sender exceptions. A contact can be selected before they send a notification. A contact rule may match directly if the app supplies the contact or matching email identity, or through a user-confirmed **contact link** to an app-specific sender. Use **Manage Contact Links** to choose a contact and an identifiable sender from a current or recent notification, then confirm the association. Links are shared across rules for that app and can be reviewed or removed; removing one can affect rules that rely on it.

If the app supplies no reliable sender identity, Blondie cannot safely guess from a display name. A rule can show that it is waiting for a link; until a notification matches, the applicable application default applies. Recent sender choices are held temporarily during the running session and can expire; they are not the same as a permanent record of every notification. Review the app and individual rule switches as well as the link when testing.

## Routines and places

### A named voice routine

A voice routine saves a command sequence under a name. For example:

> “Save a routine called morning to what time is it and what's the weather tomorrow.”

After saving, say “Run routine morning” or use **Routines → Manage routines** in Settings. The sequence still depends on the individual skills and permissions when it runs, and sensitive actions can still require confirmation. Review and edit or delete the saved routine in Settings. A named voice routine is not, by itself, an automatic location trigger.

### A place-triggered contact privacy routine

Some builds can change an existing app-specific contact rule when you arrive at or leave a saved place during a time window. You need the **Places** and **Routines** features, a saved place, an existing contact privacy rule for the application, and enabled location monitoring with the necessary permissions.

In **Routines → Manage routines**, choose **Create place privacy routine**, select the place, arrival or departure, driving-mode condition, local time window, contact rule and action. Review and save. Equal start/end times mean all day; other windows include the start and exclude the end, and can cross midnight. Android can deliver a location event late: time and driving mode are checked when it is delivered. If a rule's contact or app target has changed, the routine does not silently target a different rule.

The routine changes the rule's action; it does not turn on a paused rule, or the app switch. **Allow normally** remains subject to READ and DRIVING controls. If a contact has no matching identifier or link, an action change does not make the sender identifiable. The routine management view can show monitoring and last-result information. Do not rely on location events for safety-critical tasks.

### Add a place from Google Maps

In Google Maps, open an individual place or dropped pin and use **Share → Blondie**. In Blondie's share review, choose **SAVE AS PLACE** if offered. Blondie resolves supported Google Maps links, asks for a name and shows the location for review; you can open the location in Maps before confirming. A link that does not expose reliable coordinates is rejected rather than guessed. A saved place is a separate copy on this phone and does not automatically follow later changes to the Google Maps entry. Alternatively, use **Saved places → Save current location** while you are at the place. In a build 443 emulator test, that current-location method once saved an old cached fix without warning. A source fix has been tested separately but is not part of that tested release; ensure the phone has a current fix and verify the place before relying on it. The [place-reminder guide](SKILL_GUIDES.md#places-and-navigation) covers setup, permissions and the tested limitations.

## Data, devices and real-world use

A local AI model, a speech-recognition model and a speaking voice are different components. Some tasks run locally, while others use a configured online provider or external app. Check the route before sharing sensitive information. Voice Focus helps filter unwanted voices and noise, but it is not infallible, identity verification or a substitute for reviewing actions.

Android permissions can be revoked, third-party apps can change their interfaces, background services can be delayed and phone hardware varies. Keep your attention on the road when driving and configure or test integrations while parked. For setup and troubleshooting, return to [Getting Started](GETTING_STARTED.md); for the architecture, see the [project overview](README.md).

## Media Player

Install and enable **Media Player** in Skills. It incorporates the previous Radio skill: existing Radio installations and saved stations are retained, rather than requiring a separate Radio installation. Availability depends on the app version and catalogue.

On Blondie's phone home, tap the **music-note pill** to open **Your Media**. The home view includes **Recently Played**; select **Radio**, **Media** or **Favourites** to browse, and use the search field to filter the current view. Use **Add station** to find a station by name or enter a stream address. Tap an item to play it and its heart to add or remove it from favourites. The phone's mini-player shows current playback and controls while you use Blondie. Android may request permission before listing audio stored on the phone.

Try “Play radio 1”, “Stop radio”, “Reconnect radio” or “What's playing?” A station can provide track information in its stream, which Blondie displays and can report when asked. Not every station sends it, and text or artwork may be missing or delayed. When a securely available directory icon matches the station and stream, Blondie can use it; otherwise it shows a default image. Streaming uses network data and can buffer or disconnect when coverage changes.

## Android Auto

Blondie's Android Auto experience depends on the phone app, the Android Auto host, the car or head unit, permissions and the installed features. It does not automatically expose every phone command, and availability in Play or on a particular host is not guaranteed. Set up and test while safely parked:

1. Connect a compatible phone and head unit using the Android Auto connection they support. Allow only the access you want and select the appropriate audio devices in Blondie's settings or Training Ground.
2. Enable **Android Auto**, **Media Player** and any desired notification or weather features in **SKILLS** if your build and catalogue offer them. Enable notification access and configure App Notifications only if you want Blondie to handle notifications.
3. Check the car screen and spoken prompts. Depending on the available feature and notification, Blondie can present supported messages or offer a supported reply flow. Read-back, reply and locked-chat handling have restrictions and need more real-car testing. If the phone cannot identify a sender or a conversation safely, it may offer less information or refuse an action.
4. Respect the phone's lock and privacy settings and review any spoken recipient/message confirmation. If the car, microphone or notification path does not behave as expected, stop testing and use the phone later when safely parked.

In internal-test builds that include the Android Auto media experience, a music icon appears next to **Tap to speak** and a **Media** entry appears on Blondie's car home. Open **Your Media** to browse the available sources, favourites and recently played items. While something is playing, a mini-player can appear at the bottom with the current item and available controls; tap it for the full playback screen. **Notifications** opens Blondie's driving-filtered notification inbox. The phone and car share playback and favourites. The car media layout uses newer Android Auto templates, so it depends on the host and testing configuration and is not available on every car or Play track. It has been exercised in an emulator, but real-car validation remains outstanding.

A phone's **Driving Mode** is a separate setting from the Android Auto connection; check both if a driving-only rule or routine is involved.
