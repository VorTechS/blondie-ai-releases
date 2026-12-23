# Skill reference

Use this guide to choose a skill and make a first attempt. The names below reflect the **1.4.43 (build 443)** emulator catalogue inspected for this review; another build or catalogue can offer a different selection. A listed skill is not necessarily installed, enabled, compatible or fully tested on your device. Examples are starting points, not promises that every wording will work. The in-app **COMMANDS & HELP** screen shows the commands currently available to you.

For more detailed setup, permissions, examples and troubleshooting for each catalogue entry, see the [individual skill guides](SKILL_GUIDES.md). They also cover selected newer source-defined packages separately.

To get a skill, tap **SKILLS**, open its details, choose **ADD TO INSTALL**, then **REVIEW SELECTION**. Read the proposed changes and confirm if you agree. Check its installed and enabled features afterwards. Android permissions are separate and can be declined. For screenshots and a recommended first selection, see [Getting Started](GETTING_STARTED.md#recommended-starter-skills).

**Browse by topic:** [Phone and everyday life](#phone-companion-and-everyday-life) · [Communication and sharing](#communication-and-sharing) · [Media and driving](#media-search-and-driving) · [Speaking voices](#optional-speaking-voice-engines)

## Phone, companion and everyday life

### Android Features

**Use it for:** opening apps, battery and supported device controls, notifications, camera and app handoffs. **Try:** “What's my battery level?” or “Open Maps.” Some actions open Android settings or another app; individual features can need camera, notification or other access. Review each feature instead of enabling everything at once.

### Assistant Management

**Use it for:** supported assistant, profile, appearance and conversation settings. **Try:** open **Settings → KEY FEATURES → COMPANION & APPEARANCE** and choose an appearance, or say “Set theme to blue.” A separate appearance pack or conversation model can be needed for additional choices. The companion's name and a voice profile are not security credentials.

### World Clock

**Use it for:** local time and date, UTC and time in places worldwide. **Try:** “What time is it?” or “What time is it in Tokyo?” If a place is ambiguous or unknown, specify a city or region; a country can span multiple zones. Places outside the offline index can require an online lookup.

### Alarms

**Use it for:** supported alarms and alarm groups. **Try:** “List my alarm groups,” or open **Settings → Key Features → Daily Life → Alarm Groups → Manage** to create one. Android may request exact-alarm, notification or full-screen access. Test an alarm, including lock screen and sound, before relying on it. Blondie alarms and those in the Android Clock app are separate.

### Calendar

**Use it for:** finding or managing supported events. **Try:** “What's on my calendar?” Select a calendar and grant appropriate access if requested. Review details and confirm changes; support for individual calendar accounts and operations can vary.

### Notes and Lists

**Use it for:** saving notes and managing lists. **Try:** “Add eggs and milk to my shopping list,” then “What's on my shopping list?” Photos and locations attached to notes need additional access. Explicit notes and optional automatic conversation memory are different features.

### Weather

**Use it for:** current conditions or forecasts. **Try:** “What's the weather tomorrow?” Weather normally needs a network connection, and a location-based answer may need location access or a configured place.

### Briefings

**Use it for:** combining information from enabled providers. **Try:** “Good morning.” Configure the information sources you want first; the briefing may omit unavailable providers. Other skills and permissions apply to their own contributions.

### Meeting Mode

**Use it for:** reducing interruptions during a meeting. **Try:** “I'm in a meeting for 30 minutes.” Review meeting settings; Android Do Not Disturb access or calendar access is needed only for corresponding options. Check the mode actually starts and ends as expected.

### Places and Navigation

**Use it for:** saved places, navigation and place reminders. **Try:** install and enable the skill, then practise “Save this place as home” or “List place reminders.” These were recognised in build 443 after the skill was installed; the earlier failures occurred without it. See the [detailed guide](SKILL_GUIDES.md#places-and-navigation). A maps app, location and network access may be needed. Background reminders need extra permissions and Android can delay events; do not depend on them for safety-critical tasks.

### Routines

**Use it for:** a named sequence of supported commands. **Try:** “List my routines,” or create one in **Routines → Manage routines**. Run a saved routine by name and review any confirmations. A voice routine is not automatically triggered by a location; place privacy routines are configured separately. See [Routines and places](SKILLS_AND_EVERYDAY_USE.md#routines-and-places).

### Parcel Tracking

**Use it for:** finding supported parcel updates from notifications. **Try:** “Where are my parcels?” Enable notification access and the relevant app handling only if you want this feature. It depends on the content supplied by notifications and is not a guaranteed carrier status.

### Diagnostics

**Use it for:** checks and optional troubleshooting information. **Try:** “Diagnose yourself” or open the available diagnostics in Settings. Review information before exporting or sharing it; do not include private data unless you intend the recipient to receive it.

## Communication and sharing

### Calls and Messaging

**Use it for:** supported calls and SMS. **Try:** “Text Alex saying hello.” A suitable recipient, phone/SMS permissions and device configuration may be needed. Check the recipient, message and confirmation, and verify the result in the destination app.

### Contacts

**Use it for:** finding and managing contacts or scanning a business card. **Try:** “Find Alex's number.” Contacts access is needed for lookup; camera and write access may be requested for the relevant actions. Review proposed changes before saving.

### WhatsApp

**Use it for:** supported WhatsApp messages and sharing. **Try:** “Send a WhatsApp to Alex saying hello.” Install and sign in to WhatsApp, enable the relevant skill and allow access appropriate to the action. Hands-free automation is optional; check the recipient, message and delivery. Android Auto read/reply depends on the supported notification and host.

### Telegram

**Use it for:** supported Telegram messages and sharing. **Try:** “Telegram Alex saying hello.” Install and sign in to Telegram and review the recipient and content. Supported actions and any automation depend on app and Android versions.

### Sharing and Screen Context

**Use it for:** items you choose to share with Blondie and supported screen context. **Try:** use another app's Share menu, choose Blondie, review the item and ask “Read this to me.” Screen or notification context can require separate special access. A remote provider may receive content if that route is selected.

### Documents and Codes

**Use it for:** scanning a document or code. **Try:** “Scan a QR code.” Camera access is needed; document reading may need a suitable model. Review decoded links and recipients before opening or sharing them.

### Vision and Translation

**Use it for:** compatible image understanding and translation. **Try:** “Translate hello into Spanish,” or “Take a picture and describe it.” A compatible model or configured provider is needed for the task; image capture also requires camera access. Check whether the route is local or online before sharing sensitive material.

### People and Recognition

**Use it for:** optional guest and people-related features. **Try:** open the feature's settings and review the consent and model instructions with the person concerned. Voice or face recognition is approximate, is not authentication, and may need a model, camera or microphone. Obtain consent before enrolling another person.

## Media, search and driving

### Media Player

**Use it for:** radio, available stored audio, favourites and recent playback. **Try:** “Play radio 1” or open **Your Media** from the music-note button. Radio needs a network stream; stored audio needs appropriate access. Some stations do not supply track information. See [Media Player](SKILLS_AND_EVERYDAY_USE.md#media-player).

### Mixcloud

**Use it for:** browsing an available Mixcloud library and handing playback to Mixcloud. **Try:** install and sign in to the Mixcloud app, enable the skill, then browse its available source in Your Media if offered. Mixcloud handles playback; availability depends on its app and Android interfaces.

### Web Search

**Use it for:** opening a search in a browser or search app. **Try:** “Search the web for electric bicycles.” Blondie does not necessarily read the results automatically; share a suitable result to Blondie if you want to use supported reading or summarising features.

### Driving Mode

**Use it for:** driving-related announcement and audio settings. **Try:** set up the car connection while parked, then say “Enable driving mode.” Bluetooth and notification options need their relevant access. Driving Mode and Android Auto are separate; follow the road rules and test only while safely parked.

### Android Auto

**Use it for:** supported Blondie features on a compatible Android Auto host. **Try:** install and enable the skill, connect the phone to a compatible car or head unit, and open Blondie while parked. Install other desired skills separately; not every phone feature appears in the car. Host, phone, notification and lock-screen restrictions apply. See [Android Auto](SKILLS_AND_EVERYDAY_USE.md#android-auto).

## Optional speaking voice engines

These are optional alternatives to the phone's system speaking voice. They do not recognise your speech or provide a conversational AI model. Install the engine through Skills, then obtain a compatible voice pack separately if offered, review its terms and choose the engine and voice in **Voice & Hearing**. Availability and performance depend on the build and phone.

### Kitten Voice Engine

**Use it for:** compatible Kitten on-device speaking voices. **Try:** install the engine and a compatible pack, then select and preview a voice. Pack compatibility, size and terms vary; a preview may take time on some phones.

### Kokoro Voice Engine

**Use it for:** compatible Kokoro on-device speaking voices. **Try:** install the engine and a compatible pack, then select and preview a voice. Review model and pack terms separately; generation speed depends on the device.

### Piper Voice Engine

**Use it for:** compatible Sherpa VITS/Piper-style speaking voices. **Try:** install the engine and a compatible pack, then select and preview a voice. Not every Piper download is compatible; check the pack's instructions and terms.

## Other and newer skills

Your catalogue may also offer experimental skills such as **Adventures** or **Detective**. Read their in-app descriptions and dependencies before installing. These can need Assistant Management and a suitable model; availability and behaviour vary. The catalogue and Commands & Help are authoritative for what your particular build offers.
