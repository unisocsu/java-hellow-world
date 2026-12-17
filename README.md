# Java Hello World + GeminiCli ל-KitKat

פרויקט ג'אווה בסיסי עם שתי תוכניות ודוגמה ל-CI:

## מה יש בריפו

| קובץ | תיאור |
|---|---|
| `hellowworld.java` | תוכנית "שלום עולם" קלאסית (`System.out.println`) |
| `GeminiCli.java` | כלי שורת פקודה בג'אווה שקורא ל-Gemini API (`gemini-2.5-flash`) |
| `.github/workflows/build.yml` | בניית `hellowworld.jar` והעלאה כ-Artifact בשם `runnable-jar` |
| `.github/workflows/gemini.yml` | בניית GeminiCli ל-Android 4.4 KitKat: `javac --release 8`, המרה ל-DEX עם `dx --min-sdk-version=19`, אריזה ל-JAR |

## GeminiCli – שימוש

```bash
dalvikvm -cp GeminiCli.jar GeminiCli API_KEY "prompt"
```

הכלי שולח בקשת POST אל:
`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=...`
ומציג את התשובה. מתאים להרצה ב-Android 4.4 ומעלה באמצעות `dalvikvm` (ללא AndroidX או ספריות חיצוניות).

## בנייה

- **Build and Package Java** – רץ בכל push ל-`main`: מקמפל את `hellowworld.java`, יוצר JAR ומעלה אותו.
- **Build Gemini CLI for KitKat** – הפעלה ידנית או push: מתקין Android Build Tools 28.0.3, מקמפל את `GeminiCli.java` ל-Java 8, ממיר ל-DEX ובונה `GeminiCli-KitKat.jar` (ארכיונים: `GeminiCli-KitKat-DEX` ו-`GeminiCli-KitKat-JAR`).
