# 🌍 Android Auto Strings Translator

> Automatically translate your Android `strings.xml` from any language into multiple languages — runs before every build, zero manual effort.

---

## ✨ What does it do?

This script reads your source `strings.xml` and auto-generates translated versions.  
Works with **any source language** — Arabic, English, French, Turkish, or anything else.

Default setup translates **from Arabic** into:

| Language | Folder |
|---|---|
| Spanish 🇪🇸 | `values-es` |
| German 🇩🇪 | `values-de` |
| Turkish 🇹🇷 | `values-tr` |
| Urdu 🇵🇰 | `values-ur` |
| Malay 🇲🇾 | `values-ms` |
| Indonesian 🇮🇩 | `values-id` |
| Bengali 🇧🇩 | `values-bn` |

It uses **Google Translate (free, no API key needed)** via the `deep-translator` library.

---

## 🚀 Setup

### 1. Install Python

Download and install Python 3.x from [python.org](https://www.python.org/downloads/)

> ✅ During installation, check **"Add Python to PATH"**

### 2. Install the required library

Open your terminal (CMD or PowerShell) and run:

```bash
pip install deep-translator
```

### 3. Add the script to your project

Place `translate_strings.py` in the **root of your Android project** (same level as `settings.gradle.kts`).

```
MyAndroidProject/
├── app/
│   └── src/main/res/values/strings.xml  ← your source file
├── translate_strings.py                  ← put it here
└── build.gradle.kts
```

### 4. Configure Gradle to auto-run before build

Add this to your **root** `build.gradle.kts`:

```kotlin
tasks.register<Exec>("translateStrings") {
    commandLine(
        "python",  // or full path e.g. "C:\\Users\\YourName\\...\\python.exe"
        rootProject.projectDir.absolutePath + "\\translate_strings.py"
    )
    workingDir = rootProject.projectDir
}

tasks.whenTaskAdded {
    if (name == "preBuild") {
        dependsOn("translateStrings")
    }
}
```

> ⚠️ If `python` doesn't work, replace it with the full path to your `python.exe`.  
> You can find it by running `where python` in CMD.

---

## ⚙️ Configuration

All settings are at the **top of the script** — no need to dig into the code:

```python
# Source language code (e.g. "ar", "en", "fr", "tr" ...)
SOURCE_LANG = "ar"

# Source strings.xml path
SOURCE_FILE = "app/src/main/res/values/strings.xml"

# Languages to translate INTO
LANGUAGES = {
    "es": "Spanish",
    "de": "German",
    "tr": "Turkish",
    "ur": "Urdu",
    "ms": "Malay",
    "id": "Indonesian",
    "bn": "Bengali",
}
```

### Change source language

Just update `SOURCE_LANG`:

```python
SOURCE_LANG = "en"   # translate from English
SOURCE_LANG = "fr"   # translate from French
SOURCE_LANG = "tr"   # translate from Turkish
```

### Add or remove target languages

```python
LANGUAGES = {
    "es": "Spanish",
    "fr": "French",       # ← add
    # "de": "German",     # ← comment out to skip
}
```

---

## ▶️ Running manually (without a full build)

From Android Studio terminal or CMD inside the project root:

```bash
# Mac / Linux
./gradlew translateStrings

# Windows
gradlew.bat translateStrings
```

Or from the **Gradle panel** in Android Studio:
`app → Tasks → other → translateStrings` → double click

---

## 🔄 Smart merge — how new strings are handled

| Situation | Behavior |
|---|---|
| Language file doesn't exist yet | Translates everything ✅ |
| String already translated | Keeps existing translation (no API call) ✅ |
| New string added to source | Translates only the new string and appends it ✅ |
| String removed from source | Automatically removed from all language files ✅ |

This means you can **run it anytime safely** — it only does the work that's actually needed.

---

## 🛠 How it works

1. Parses your source `strings.xml`
2. For each target language, reads the existing translated file (if any)
3. Strings already translated → kept as-is
4. Strings marked `translatable="false"` → copied as-is
5. New strings → translated via Google Translate and appended
6. File is rewritten cleanly with all strings in order

---

## 📋 Requirements

- Python 3.x
- `deep-translator` (`pip install deep-translator`)
- Internet connection (uses Google Translate)

---

## 📝 Notes

- Uses Google Translate's **free tier** — no API key required, but has rate limits for very large files.
- Generated files can be committed to version control so teammates don't need to re-run.
- Safe to run repeatedly — already-translated strings are never re-fetched.

---

## 🤝 Contributing

Feel free to open issues or PRs for:
- Supporting more languages
- Improving translation accuracy
- Handling plurals and string arrays

---

Made with ❤️ to save Android devs from copy-pasting translations manually.
