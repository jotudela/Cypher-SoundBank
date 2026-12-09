# Cypher SoundBank (CSB_MVP)

Audio plugin (VST3 / AU) built in **C++ with JUCE**.

## Project goal

The goal of this project is to **protect samples** (the short musical audio excerpts reused in other creations) by **registering them on the blockchain**. The hash of each audio file, together with its rights information, is recorded in a timestamped and tamper-proof way. This lets a creator prove prior existence and authorship of their work, and define the conditions under which it can be reused.

In practice, the plugin lets a creator **declare, protect and trace the rights of an audio file** (sample, stem, loop, full track, instrumental) on a blockchain through a remote API, and then **look up the rights** attached to local audio files.

The plugin does not process the audio signal: it is a "utility" plugin whose value lies entirely in its interface and business logic.

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

## Cross-platform: macOS and Windows

The plugin works on both **macOS** and **Windows**, and its architecture was designed from the start to make that possible:

- **A single codebase**: all the logic (API, hash, form, state) and the whole interface are written once with JUCE, with no OS-specific code apart from a few isolated spots.
- **No native API dependency**: the BLAKE2 hash is a portable C implementation, file reading goes through `juce::File` / `juce::FileInputStream`, file and folder pickers through `juce::FileChooser`, and networking through cpp-httplib + OpenSSL.
- **OS differences isolated with conditional compilation** (`JUCE_WINDOWS`):
  - the declaration of `processBlock` in `PluginProcessor.h` (syntax differs depending on the compiler);
  - static linking of OpenSSL on Windows (`OPENSSL_USE_STATIC_LIBS`) in `https.h`, so the plugin does not depend on DLLs installed on the user's machine.
- **Plugin formats**: VST3 on both systems, plus AU on macOS.
- **Identical interface**: window sizes and layouts are computed in code, so the rendering is consistent from one system to the other.

---

## Features

### Authentication
- **Login** with email / password (the button is only enabled when both fields are filled in; Enter key submits).
- **Account creation** (username, email, password).
- **Log out** from the "Log out" tab.
- Entered values are kept when the plugin editor is closed and reopened.

### Tabs (once logged in)
| Tab | Role |
|---|---|
| **Home** | Access to the two main actions: *Export* and *Decrypt* |
| **Profile** | View and edit the username, email and password |
| **Parameters** | Placeholder ("Coming soon") |
| **Log out** | Sign out |

### Export: declaring an audio file (6-block form)
The user picks a `.wav` / `.aiff` / `.flac` file. Its hash is computed and sent to the API to check that it is not already registered. If it is not, a 6-step form opens:

1. **Describe the audio**: type (Sample, Stem, Full track, Loop, Instrumental), title, originality (otherwise: original work + adaptation type), number of co-authors.
2. **Co-authors**: one row per author (email, role, percentage). The total must be 100%. Add/remove buttons when there are more than 3 authors, plus a choice of whether the others must validate. The first author is pre-filled with the profile email.
3. **Granted rights**: authorization to use, exclusivity, duration (unlimited / limited in years), territory (worldwide / zone), usages (streaming, commercial, advertising/film, video game, AI), modification allowed. This step is **skipped** if the user chooses "protection only".
4. **Economic terms**: free, royalties (% slider), one-time payment (amount) or mixed, plus payment method (bank transfer, crypto, off-platform).
5. **History & traceability**: work linked to a previous creation (ISRC, ISWC, UPC), file hash, smart contract / NFT identifier.
6. **Consent**: three mandatory checkboxes before finalizing.

Each block is **validated in real time**: the "Next" button stays disabled until the required fields are filled in. Everything is **saved automatically** on every change (going back, closing the plugin, etc.).

At the end ("Finish"), the data is sent to the API (`/api/samples/create`), then the audio file is uploaded (`/api/samples/upload/{id}`).

### Decrypt: looking up rights
- The user picks a **folder**; all `.wav` files (including subfolders) are hashed.
- The hashes are sent to the API (`/api/samples/decrypt`).
- The result is shown in a **paginated list** (10 samples per page, scrollable area): name, authorization, exclusivity, duration, territory, authorized usages, modification allowed.
- The current page is remembered when leaving and coming back.

---

## Audio file hashing

The hash is computed on the **audio content only** (the `data` chunk of the WAV file), not on the metadata:

- Check of the RIFF / WAVE format.
- Walk through the chunks until `data`.
- **BLAKE2b 256-bit** hash computed in streaming mode (4 KB blocks), so the whole file is never loaded into memory.
- Output as hexadecimal (64 characters).

The BLAKE2 implementation is the reference implementation (`blake2/` folder).

---

## Architecture

```
.
├── general.h                  # Enums: Page, Tab, exportTab
├── audio/
│   └── PluginProcessor.*      # JUCE processor: persistent state (login, page, tab),
│                              #   ApiClient, Hash, User
├── GUI/
│   ├── PluginEditor.*         # JUCE editor, resizes the window depending on the page
│   └── MainUI/
│       ├── MainUI.*           # Orchestrator: wires all the callbacks
│       ├── login/             # Login page
│       ├── new_user/          # Account creation page
│       └── connected/
│           ├── home/          # Home
│           ├── profile/       # User profile
│           ├── params/        # Parameters (coming soon)
│           ├── decrypt/       # Paginated rights list
│           └── export/
│               ├── export.*, content.*   # Navigation between blocks
│               └── bloc1 … bloc6/        # The 6 pages of the form
├── https/
│   ├── https.*                # ApiClient (cpp-httplib + OpenSSL, nlohmann/json)
│   └── exportState.h          # Full state of the export form
├── hash/                      # BLAKE2b hash of a WAV file
├── blake2/                    # BLAKE2 reference implementation
└── user/                      # Temporary storage of user input
```

### Design choices
- **UI / logic separation**: graphical components never call the API directly; they expose `std::function` callbacks that `MainUI` wires to the processor. Pages are therefore independent and reusable.
- **Persistent state in the `AudioProcessor`**: a plugin editor is destroyed and recreated by the host (DAW). The current page, tab, login state and drafts are therefore stored on the processor side so they can be restored.
- **Automatic form saving**: a `Field` enum identifies each field, and `ExportState::save<T>()` (a template using `if constexpr`) stores the value in the right place depending on its type (`bool`, `int`, `juce::String`).
- **Every page follows the same contract**: `reset()`, `load(State)`, `updateStatus()` and a validation callback.
- **Adaptive layout**: the window size changes with the page (login 400×300, sign-up 600×500, connected 800×600, export/decrypt 800×800).
- **Cross-OS compatibility (macOS + Windows)**: the code is shared, and the only differences (`processBlock` signature, statically linked OpenSSL on Windows) are isolated behind `JUCE_WINDOWS`.

---

## API used

Backend: `https://csb-phi.vercel.app` (HTTPS, port 443). Authentication via **Bearer token**, renewed on every response.

| Method | Route | Usage |
|---|---|---|
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/register` | Create an account |
| GET | `/api/user` | Fetch the profile |
| PATCH | `/api/user` | Update the profile / password |
| POST | `/api/samples/create` | Register the form + hash |
| PUT | `/api/samples/upload/{sampleId}` | Upload the audio file |
| POST | `/api/samples/decrypt` | Retrieve rights from hashes |

---

## Dependencies

- [JUCE](https://juce.com/)
- [cpp-httplib](https://github.com/yhirose/cpp-httplib) (with OpenSSL)
- [nlohmann/json](https://github.com/nlohmann/json)
- [BLAKE2](https://github.com/BLAKE2/BLAKE2) (reference implementation, provided in `blake2/`)

## Build

1. Open the project in **Projucer** (or via CMake) with JUCE.
2. Make sure OpenSSL, `httplib.h` and `nlohmann/json.hpp` are reachable by the compiler.
3. Build the desired format (VST3, AU, Standalone).

---

## 🖼️ Illustrations

#### Login and create new account

<p align="center">
  <img src="imgs/login_window.png" alt="3D">
  <img src="imgs/newuser_window.png" alt="3D">
</p>

#### Home, Profile and Parameters windows

<p align="center">
  <img src="imgs/home_window.png" alt="3D">
  <img src="imgs/profile_window.png" alt="3D">
  <img src="imgs/params_window.png" alt="3D">
</p>

#### Export windows

<p align="center">
  <img src="imgs/export_window_1.png" alt="3D">
  <img src="imgs/export_window_2.png" alt="3D">
  <img src="imgs/export_window_3.png" alt="3D">
  <img src="imgs/export_window_4.png" alt="3D">
  <img src="imgs/export_window_5.png" alt="3D">
  <img src="imgs/export_window_6.png" alt="3D">
</p>

> [!NOTE]
> Note that the "economics conditions" page, only appear if we tick the "yes" case in "rights granted" page.

#### Decrypt window

<p align="center">
  <img src="imgs/decrypt_window.png" alt="3D">
</p>

![](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

### 👨‍💻 Authors and Contributors

- Clément Smeets ([@Smeets](https://www.linkedin.com/in/cl%C3%A9ment-smeets-41b78b336/)): Co-Founder of CSB and CEO
- Tudela Mathieu ([@NexusSensei](https://github.com/NexusSensei)): Co-Founder of CSB, CTO and lead developer
- Tudela Joan ([@jotudela](https://github.com/jotudela)): Developer C++