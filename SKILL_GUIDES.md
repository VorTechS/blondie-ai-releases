# Downloadable skill guides

These guides help you set up and try each skill. The **29 names in the main list** were checked against the Blondie 1.4.43 (build 443) catalogue on an Android emulator. The extra guides describe packages found in the current app source; they were not offered by that emulator catalogue. What you can install depends on your app version, catalogue, device and region. A package may activate integration code supplied by Blondie, so some updates also need an app update.

The instructions and examples were reviewed against the available app source, package descriptions and the observed catalogue. On the build 443 emulator, 23 listed examples were rehearsed in Training Ground, along with two additional place examples; the normal Tokyo time query also returned an answer. Training Ground simulates actions, and some recognised examples receive only a generic response. **They have not all been tested end to end**: messages, alarms, car functions, external accounts and hardware-dependent features in particular require your own appropriate setup and testing. Labels and available commands may differ between builds; use **COMMANDS & HELP** and each skill's details for your installed version.

## Before you start

1. Open **SKILLS**, find a skill and open its details. Review the publisher, description, features and access.
2. Tap **ADD TO INSTALL**, then **REVIEW SELECTION**. Check any dependencies and tap **CONFIRM CHANGES** if you agree. An Android permission is granted separately when needed.
3. In Skills, check that the skill and the particular feature are installed and enabled. To stop using it, disable the feature or remove the package through Skills. Review any in-app warning about effects and retained data.
4. Practise by typing, or use **Settings → TRAINING GROUND** for a rehearsal that explains actions without carrying them out. In normal use, read confirmations before allowing changes. For speech, check microphone permission and try tap-to-speak first. Leaving wake-word listening off can save battery.

Start with **Android Features**, **Assistant Management** and **World Clock**; add the others when useful. [Getting Started](GETTING_STARTED.md) explains companion and voice setup, with screenshots. A speaking voice, speech-recognition model and AI model are separate from skills.

**Contents:** [Everyday skills](#everyday-skills) · [Communication and sharing](#communication-and-sharing) · [Media and driving](#media-and-driving) · [Speaking voice engines](#speaking-voice-engines) · [Newer packages](#newer-packages-in-current-source)

## Everyday skills

### Alarms

**What it does:** Manages supported Blondie alarms and alarm groups. Blondie's alarms are separate from alarms in the Android Clock app.

**Set up:** Install and enable Alarms if offered. Open **Settings → KEY FEATURES → DAILY LIFE → Alarm Groups → Manage** to review or create groups. Android may ask for notification, exact-alarm or full-screen access; the available prompts depend on the phone. Build 443 showed a legacy/off entry rather than a normal available package, so availability must be checked on your build.

**Try:** If the Alarms feature is available and enabled, try “List my alarm groups.” Create or edit an alarm in the app and inspect its time, days and sound. On the reviewed emulator the skill was legacy/off and Training Ground did not match that phrase, so this example remains unverified on an enabled installation. **Check:** Test a near-future alarm with the phone locked and audible before relying on it; battery restrictions, permissions and system settings can affect delivery. Removing a skill should not be assumed to delete saved alarms—check the app's removal notice.

### Android Features

**What it does:** Provides optional Android integrations, such as battery status, app handoffs, camera and notification features. The exact features offered are listed in its skill details.

**Set up:** Install it as a starter skill and enable only the features you want. Android can request access separately when you use a feature. Other skills may request one of these features as a dependency; read the installation review.

**Try:** “What's my battery level?” or “Open Maps.” On the reviewed build 443 emulator, the battery question returned “I couldn't read your battery status right now.” A fix has passed emulator checks in a separate diagnostic build, but is not part of that tested 443 release; check your build for an update. **If it doesn't work:** Check the feature is enabled and the destination app is installed. Some requests open Android settings or another app instead of changing a setting directly. Camera and notifications need their own access.

### Assistant Management

**What it does:** Provides supported companion, profile, appearance and conversation management. This is a useful starter skill and a dependency of some more advanced experiences.

**Set up:** Install and enable it, then open **Settings → KEY FEATURES → COMPANION & APPEARANCE**. Choose a name and appearance, and use the voice options in **Voice & Hearing**. A separate appearance pack or compatible AI model may be needed for additional choices.

**Try:** Change an appearance in Settings, or try “Set theme to blue.” **If a choice is missing:** Check the installed features, packs and app version. A companion name or voice sample is not a password or authentication.

### Briefings

**What it does:** Brings together information from enabled providers, rather than collecting every source automatically.

**Set up:** Enable Briefings and select the sections you want in its settings. Install the corresponding skills, such as Weather or Calendar, and provide their permissions or configuration only if you want those contributions.

**Try:** “Good morning.” **If a section is missing:** Check its skill is enabled, the source is configured and any needed network or permission is available. A briefing may omit an unavailable provider; confirm important appointments in their original calendar.

### Calendar

**What it does:** Finds and manages supported calendar events, subject to the device's calendar accounts and access.

**Set up:** Enable Calendar, grant calendar access when asked and select the calendar or account in the available settings. Ensure the calendar is present and synchronised on the phone.

**Try:** “What's on my calendar?” or “When was my last dentist appointment?” The in-app guide also suggests “Add appointment dentist tomorrow.” Review the calendar, date and time for any proposed change and confirm only if correct. **If events are missing:** Check account sync, calendar selection, permissions and date range; account and operation support can vary.

### Diagnostics

**What it does:** Offers checks and troubleshooting for supported Blondie features.

**Set up:** Install and enable Diagnostics, then open the available diagnostics in Settings or use a supported command. Some checks depend on other features and permissions.

**Try:** “Diagnose yourself,” “Why can't you hear me?” or “Check notifications.” Follow the reported steps and retest the feature. **Sharing:** Review diagnostics before exporting or sending them; share private details only with someone you trust. A passing check is not a guarantee of future operation.

### Meeting Mode

**What it does:** Helps manage interruptions during a meeting, according to the options you enable.

**Set up:** Enable Meeting Mode and review its settings. Calendar access and Android Do Not Disturb access are needed only for the corresponding options. Check the phone's own DND settings and exceptions.

**Try:** “I'm in a meeting for 30 minutes.” Check that the mode started and later ended as expected. **If it remains active or does not start:** Review the meeting settings, relevant access and Android battery restrictions. Do not assume every notification or call will be silenced.

### Notes and Lists

**What it does:** Saves explicit notes and manages lists such as shopping lists. Optional automatic conversation memory is a separate feature.

**Set up:** Install and enable Notes and Lists. Open the list or notes editor from the available settings or feature view; use attachment permissions only if you choose to attach a photo or location.

**Try:** “Add eggs and milk to my shopping list,” then “What's on my shopping list?” Open the list to check the result. **If an item is missing:** Check the list name and enabled feature. Consider the sensitivity of notes and attachments before sharing or backing up device data.

### Parcel Tracking

**What it does:** Identifies supported parcel updates from notifications; its answer depends on what the source app provides.

**Set up:** Install Parcel Tracking and enable notification access and relevant app handling if you want Blondie to read those notifications. Keep the carrier or shopping app installed and signed in as needed.

**Try:** “Where are my parcels?” **If nothing appears:** Check that a supported notification has arrived and that notification access and the skill are enabled. This is not a guaranteed live carrier status; check the carrier directly for important deliveries.

### People and Recognition

**What it does:** Offers optional guest and people-related features. Availability depends on installed features, models and device capabilities.

**Set up:** Install its dependencies, including Assistant Management if requested. Open the feature settings and review the relevant consent and model instructions with the person concerned before enrolling them. Grant camera or microphone access only for the action you choose.

**Try:** Review the available guest or saved-people settings together. **If recognition is unreliable:** Check the selected model, lighting or microphone and repeat with consent. Recognition is approximate, not identity verification or authorisation; avoid relying on it to protect private information.

### Places and Navigation

**What it does:** Supports saved places, navigation handoffs and place reminders.

**Set up:**

1. Install and enable **Places and Navigation** in Skills. To save your present position, try “Save this place as home,” review the name and 200-metre radius, and confirm. Grant precise location access if you choose to continue. A newer diagnostic build also displays the captured coordinates for a final on-screen **Save place** or **Cancel** choice; this extra review is not present in the tested build 443 release. Alternatively, use **Settings → Places and Navigation → Manage Places and Navigation → Saved places**. A maps app handles supported navigation.
2. Try “Remind me to buy milk when I get to home” and confirm the proposed reminder. To set a departure reminder, say what to remember “when I leave home.” You can also choose a place, arrival or departure, and once or repeat in **Manage Places and Navigation → Reminders**.
3. To receive triggers in the background, review Blondie's background-location explanation and choose **Continue**. On Android, use the app's **Open settings** prompt to choose **Permissions → Location → Allow all the time**, with precise location enabled. Allow Blondie notifications when prompted. Android's screens vary by phone. If you decline, the reminder may be saved but monitoring remains off.
4. In **Manage Places and Navigation**, check that monitoring reports an active place. Say “List place reminders” to review them. An arrival reminder set while you are already inside the area may need you to leave and enter again. A one-time reminder becomes inactive after it fires; repeating reminders are configured separately. If the monitoring count appears out of date after one-time reminders finish, use **Refresh monitoring**.

**Check the saved location:** In one build 443 emulator test, Blondie said a place was saved but used a cached location that was roughly 93 minutes old when a new GPS fix had not reached Android. A later capture with a fresh synthetic fix matched the supplied coordinates. The build 443 save confirmation did not show the captured coordinates. A source fix, tested in a separate diagnostic build but not released as build 443, rejects fixes with an old or implausibly future timestamp and asks you to review the coordinates before the final save; it checks freshness again after review. This does not automatically repair existing places. Android can still report old or inaccurate coordinates with a new timestamp, so the check cannot guarantee the position is correct. Check that the phone's location is current, compare the displayed coordinates with a location you trust, and cancel if unsure. If offered, [import a Google Maps place and review its location](SKILLS_AND_EVERYDAY_USE.md#add-a-place-from-google-maps). Do not rely on an unverified saved location for important reminders.

**What was tested:** On an Android 35 emulator running build 443, separate one-time arrival and departure reminders generated Android notifications when a synthetic location crossed the saved 200-metre boundary. Both fired with Blondie visible and in a separate test with the app in the background; each became inactive after firing. These are emulator results using a mock location provider, not proof of GPS accuracy, timely delivery on a phone, delivery after force-stop or reboot, or reliable behaviour under every battery policy.

The examples “Save this place as home,” “Remind me to buy milk when I get to home” and “List place reminders” were recognised in Training Ground after the skill was installed; a normal list request also returned “You have no place reminders.” An earlier review missed the installation prerequisite. Build 443 gives a generic practice reply; a separately tested diagnostic build gives more specific replies and a missing-skill prompt, but that improvement is not part of the tested 443 release. Practice does not save a place, set a reminder or test an arrival.

**If it doesn't work:** Check the skill and feature are installed and enabled, the saved place is correct, monitoring is on, precise and background location and notifications are allowed, and Android battery settings are not restricting Blondie. Check **COMMANDS & HELP** for your build. Test your own reminder before relying on it: Android can delay location events, and place reminders are not suitable for safety-critical use.

### Routines

**What it does:** Runs a named sequence of supported commands. A voice routine and a location-triggered privacy routine are separate features.

**Set up:** Enable Routines, open **Routines → Manage routines**, create a named routine and add supported steps. Install and configure the skills used by those steps. Review any permissions and confirmations.

**Try:** “List my routines,” then run a saved routine by name. Test each step separately if it fails. A routine does not automatically run when you reach a place; configure applicable place/privacy options separately. See [Routines and places](SKILLS_AND_EVERYDAY_USE.md#routines-and-places).

### Weather

**What it does:** Provides supported current conditions and forecasts.

**Set up:** Enable Weather and ensure a network connection is available. Configure a place or allow location access for a location-based answer if the app requests it.

**Try:** “What's the weather tomorrow?” **If the answer is wrong or unavailable:** Check the place, connection and provider status. Forecasts are estimates; consult an authoritative local warning service for severe weather.

### World Clock

**What it does:** Answers time and date questions, including UTC and time in places around the world—not just your current location.

**Set up:** Install and enable World Clock. Check the phone's own date, time and time-zone settings. An online lookup may be needed for places outside the offline index.

**Try:** “What time is it?”, “What time is it in Tokyo?” or ask for another city or region. **If the location is unclear:** Add a country or region, or ask for a major nearby city; countries can span time zones. Confirm critical travel or meeting times with the destination.

## Communication and sharing

### Calls and Messaging

**What it does:** Supports available phone-call and SMS flows. Calling, sending and reading messages can use different Android permissions and providers.

**Set up:** Enable the skill, ensure the phone/SMS app and service are available, and grant only the permissions needed for the chosen action. Contacts access can help resolve a recipient.

**Try:** “Text Alex saying hello.” Check the resolved recipient and message, then confirm only when you intend to send. **If it fails:** Check permissions, recipient, default apps and service; inspect the destination app for actual sending and delivery.

### Contacts

**What it does:** Supports contact lookup and management, with a separate business-card scanning feature where available.

**Set up:** Enable Contacts and its required Android Features dependency. Grant contacts access for lookup or changes. Card scanning can also need the camera and Vision and Translation; review the scan before saving.

**Try:** “Find Alex's number” or, with the scanning feature configured, “Scan this business card.” If several people match, select the intended person. **If a contact is missing:** Check the account's contact sync, permissions and spelling. Review proposed changes before saving; disabling the skill should not be treated as deleting phone contacts.

### Documents and Codes

**What it does:** Provides supported document and code capture, reading and sharing actions.

**Set up:** Enable the skill and grant camera access for scanning. Document understanding may need a suitable model or provider; sharing requires a destination app and action-specific approval.

**Try:** “Scan a QR code” or “Scan a document.” Aim at the item and review a decoded destination before opening it. **If reading fails:** Improve lighting and framing, check camera access and the selected model. Decide whether any remote route is appropriate for the document before sending it.

### Sharing and Screen Context

**What it does:** Lets you work with items deliberately shared to Blondie and supported screen context.

**Set up:** Enable the skill. In another app, use **Share → Blondie** for a chosen item. Screen or notification context can need separate special access; enable it only if desired.

**Try:** Share a suitable article and ask “Summarize this article,” or use “Save this as a note” with the appropriate Notes feature enabled. Check the content and destination before sharing onward. **If it fails:** Check the item type, source app and enabled feature. A configured remote provider can receive submitted content; inspect routing before sharing sensitive material.

### Telegram

**What it does:** Supports available Telegram messaging and sharing actions.

**Set up:** Install and sign in to Telegram, enable the Telegram skill and any reviewed dependencies. Some hands-free operations require additional Android access or automation; availability varies with Android and Telegram versions.

**Try:** “Telegram Alex saying hello.” Check the intended contact and message before confirming. **If it fails:** Verify Telegram is signed in, the recipient is unambiguous and any required access is enabled. Check Telegram itself for the outcome.

### Vision and Translation

**What it does:** Supports compatible translation and image-understanding tasks. A text-only model cannot perform vision.

**Set up:** Enable the skill and select a compatible local model or intentionally configured remote provider for the task. Grant camera access only when capturing an image. Downloads, model terms and provider setup are separate from the skill.

**Try:** “Translate hello into Spanish,” or request a picture description if a suitable vision route is available. **If unavailable:** Check the model's capabilities, routing, permissions and connection. Review accuracy and whether images or text leave the phone before submitting sensitive material.

### WhatsApp

**What it does:** Supports available WhatsApp messaging and sharing flows. Android Auto support has additional requirements and may be a separate package.

**Set up:** Install and sign in to WhatsApp, enable the skill and its reviewed dependencies, then grant access appropriate to the chosen action. Hands-free automation is optional and may depend on Android accessibility and app version.

**Try:** “Send a WhatsApp to Alex saying hello.” Review recipient and content before confirming, then check WhatsApp for delivery. **If it fails:** Check sign-in, recipient, permissions and the destination app. Locked conversations and notification content can be restricted; do not assume every message is readable.

## Media and driving

### Media Player

**What it does:** Provides supported radio, stored audio, favourites and recent playback through **Your Media**.

**Set up:** Enable Media Player and allow relevant media access when using local audio. Radio streams need a network connection; available stations and metadata vary.

**Try:** “Play radio 1,” “Reconnect radio,” or “What is this track?” Open **Your Media** from the music-note button to browse. **If playback fails:** Check the source, network, audio route and volume. A station may not provide track metadata; check the player and Android notification controls.

### Mixcloud

**What it does:** Offers a separate Mixcloud library source and hands playback to Mixcloud where supported.

**Set up:** Install and sign in to the Mixcloud app, enable the Mixcloud skill and look for its source in **Your Media**. Availability depends on the installed versions and supported Android interfaces.

**Try:** Browse the offered Mixcloud source and select an item. Mixcloud handles its own playback. **If the source or item is unavailable:** Check that the skill and Mixcloud app are enabled, signed in and compatible; not every app interface exposes every item.

### Web Search

**What it does:** Opens a supported web search in a browser or search app.

**Set up:** Enable the skill, install an appropriate browser or search app, and connect to the internet.

**Try:** “Search the web for electric bicycles.” Review the results in the destination app. Blondie does not necessarily read results automatically; you can deliberately share suitable content for supported reading. **If nothing opens:** Check the destination app and Android defaults.

### Driving Mode

**What it does:** Controls supported driving-related audio and announcement behaviour. It is distinct from Android Auto.

**Set up:** While parked, enable the skill and configure the car connection and options you want. Bluetooth and notification features need their respective access. Review what is announced and any privacy rules.

**Try:** “Enable driving mode,” then check its displayed state while parked. Test your car connection and audio route safely. **If it does not activate:** Check Bluetooth pairing, the selected car, permissions and settings. Follow road rules and avoid configuring it while driving.

### Android Auto

**What it does:** Exposes supported Blondie features to a compatible Android Auto host. Other skills remain separate and may need their own setup.

**Set up:** Install and enable Android Auto, connect the phone to a compatible car or host, and open Blondie on the head unit while parked. Install desired media, messaging or other skills separately, and review their access and privacy settings.

**Try:** Browse the available Blondie features on the car display and test one while parked. **If a feature is missing:** Check its skill, host, phone connection and Android Auto restrictions. Not every phone feature or control is available in the car. See [Android Auto](SKILLS_AND_EVERYDAY_USE.md#android-auto).

## Speaking voice engines

These optional engines produce Blondie's spoken replies. They do **not** recognise your speech and do not replace a conversational AI model. You can begin with the system voice. For any engine: install and enable the skill, obtain a compatible pack from a source you trust, review its terms, then use **Settings → Voice & Hearing → CHANGE VOICE → IMPORT A VOICE** if the build offers that import. When more than one engine is installed, choose the matching engine in the **Choose a voice engine** prompt. Preview, choose **USE VOICE**, and check **Spoken voice replies**, volume and speaker route. Voice names and available import options depend on the pack and build.

### Kitten Voice Engine

**Set up:** Install Kitten Voice Engine and import a compatible Kitten ZIP. The app's import prompt describes the required pack files; a pack can contain several voices. Select the Kitten engine in the voice picker and preview a voice before choosing it.

**Checked:** On the build 443 emulator, the skill installed, an existing eight-voice pack imported and preview output contained measurable audio. Its intelligibility was not independently assessed. **If it fails:** Check pack compatibility, storage, terms, voice selection and audio route; first preview can take time.

### Kokoro Voice Engine

**Set up:** Install Kokoro Voice Engine and use a compatible Kokoro pack and the import/selection flow offered by your build. The reviewed emulator's prompt requested a ZIP containing `model.onnx`, `voices.bin`, `tokens.txt`, `lexicon.txt` and `speakers.json`. Review the engine and pack terms separately.

**Try:** Preview a voice, then select it and use **TEST SPEAKER**. **If it fails:** Check pack compatibility, storage, device resources, selection and speaker route. Generation speed depends on the device; this path has not been fully exercised in this review.

### Piper Voice Engine

**Set up:** Install Piper Voice Engine and import a compatible Sherpa VITS/Piper-style pack using the app's offered flow. The reviewed emulator's prompt requested a ZIP with one Sherpa-compatible VITS ONNX model, `tokens.txt` and `lexicon.txt`; multi-speaker packs also need `speakers.json`. Not every Piper download has the files or format this build accepts; follow the pack instructions and terms.

**Try:** Preview and select a voice, then test the speaker. **If it fails:** Check compatibility, storage, the chosen engine and audio route. This path has not been fully exercised in this review.

## Newer packages in current source

These package definitions are present in the current source but were not offered by the build 443 emulator catalogue. They may require a newer app and a published compatible catalogue entry. Their presence here does not promise they are available for download on your device.

### Blondie's Adventures

**What it does:** Offers the guided **Seaside Hotel** adventure with a journal and profile-specific session.

**Set up:** If offered, install and enable Blondie's Adventures and any requested dependencies. Enable Assistant Management/conversation features as required by the app. A suitable AI route may improve creative dialogue, but model behaviour varies.

**Try:** “Start an adventure,” “Adventure journal,” “Pause adventure,” “Resume adventure,” and “End adventure.” The source also recognises a request prefixed with “real command” during an adventure. **If it is missing or stalls:** Check the app and catalogue version, enabled features and model route. Previous emulator testing showed creative output could fall back; do not treat story text as a completed real-world action.

### Blondie Detective

**What it does:** Guides a general mystery or Wi-Fi investigation and keeps a case summary. Suggestions and image observations are leads to review, not established facts.

**Set up:** If offered, install and enable Blondie Detective and Assistant Management. A camera investigation also requires the Camera and Vision and Translation features and an on-device vision model; you can instead describe what you observe. Do not provide passwords or security keys.

**Try:** “Start a mystery” or “Investigate my Wi-Fi”; then “Case summary,” “Pause case,” “Resume case,” or “Close case.” For a supported camera investigation, say “Look for clues,” frame the image and confirm capture. Check any proposed observation yourself; it is not automatically added as evidence. **If unavailable:** Check the app/catalogue version, conversation feature and model. A suggested question or observation is not a diagnosis.

### WhatsApp for Android Auto

**What it does:** Supplies supported WhatsApp message features for Android Auto as a separate package in current source.

**Set up:** If offered for your build, install the package along with its required Android Auto and WhatsApp features, connect a compatible host and review notification and lock-screen access while parked. Support depends on the notification, host and WhatsApp version.

**Try:** Open the supported message feature on the car display while parked and verify its read or reply prompts. Check recipient and content before confirming any reply. **If content is unavailable:** Review the phone's notification privacy and lock settings. End-to-end locked-chat read and voice reply have not been verified in this documentation review; do not assume delivery.
