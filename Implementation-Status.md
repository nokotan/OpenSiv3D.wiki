**Also Check [Project:Features](https://github.com/nokotan/OpenSiv3D/projects/1)**

## Status Marks

| Marks | Explanations |
| :--: | :--: |
| ✅ | Implemented & Supported |
| 🚧 | Implementing |
| ❔ | Unknown |
| ❌ | Currently Not Implemented (will be Implemented in Feature Releases) |
| 🚫 | Will Not Implemented |

# Graphics

## Image File Formats

| Format Name | Status | Remarks |
| :--: | :--: | :--: |
| Bitmap | ✅ | |
| PNG | ✅ | |
| Jpeg | ✅ | Also supports **libturbojpeg** |
| GIF | ✅ | |
| WebP | ✅ | |

## Fonts

| Feature Name | Status | Remarks |
| :--: | :--: | :--: |
| Embedded Font | ✅ | |
| Emoji | ✅ | |
| System Fonts | ❌ | |

# Audio

## Audio Files Formats

| Format Name | Status | Remarks |
| :--: | :--: | :--: |
| Wave | ✅ | |
| MP3 | ✅ | Use `s3d::Platform::WebAudioProcessing::DecodeAudioFromFile`. |
| AAC | ✅ | Use `s3d::Platform::WebAudioProcessing::DecodeAudioFromFile`. Can be enabled by building manually |
| Ogg | ✅ | |

# Input Devices

| Device Name | Status | Remarks |
| :--: | :--: | :--: |
| Keyboard | ✅ | |
| Mouse | ✅ | |
| Multi-touch | ✅ | Supports as Mouse Emulation |
| GamePad | ✅ | No Support for POV |
| XInput | 🚫 | |
| JoyCon | ❌ | |
| ProCon | ❌ | |

# HW Features

| Feature Name | Status | Remarks |
| :--: | :--: | :--: |
| WebCamera | ✅ | Restricts: Fixed Resolution (640x480) |
| Microphone | 🚧 | Broken emscripten's OpenAL Support |
| CPU Feature Detection | 🚫 | |
| Power-Status | 🚫 | Depends on Deprecated API: [Battery Status API](https://developer.mozilla.org/ja/docs/Web/API/Battery_Status_API)|

# File System

| Feature Name | Status | Remarks |
| :--: | :--: | :--: |
| On-Memory Files ([MEMFS](https://emscripten.org/docs/api_reference/Filesystem-API.html#filesystem-api-idbfs)) | ✅ | Restricts: Flushed All Files on Reload (Web Extension) |
| [Indexed DataBase](https://developer.mozilla.org/ja/docs/Web/API/IndexedDB_API) ([IDBFS](https://emscripten.org/docs/api_reference/Filesystem-API.html#filesystem-api-idbfs)) | ❌ | |
| File Dialogs | ✅ | Use functions in namespace `s3d::Platform::Web::Dialog` |
| File Drag & Drop | ✅ | |

# Text Input/Output

| Feature Name | Status | Remarks |
| :--: | :--: | :--: |
| Text Input Basic Support | ✅ | |
| IME Basic Support | ✅ | Uses Synchronization with `HTMLInputElement` |
| IME Candidate | 🚫 | |
| Text-To-Speech | ❌ | |

# Misc

| Feature Name | Status | Remarks |
| :--: | :--: | :--: |
| Notification | ❌ | |
| MessageBox | ✅ | Just Calls `window.alert` or `window.confirm` |
| ClipBoard | ✅ | Only Support Copy or Paste Texts; Use GetText in namespace `s3d::Platform::Web::Clipboard` instead of `Clipboard::GetText` |
| Network | ❌ | Depends on **WebSocket**, which not supports P2P communication. |
| Siv3D Scripts | ✅ | |
| ChildProcess | ❌ | |
| NLP | ❌ | Depends ChildProcess Support |