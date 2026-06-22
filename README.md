# Saleso Desktop — Releases

This repository hosts the published installers and the auto-update feed (`latest.yml`) for Saleso Desktop.

**Download the latest version from the [Releases](../../releases/latest) page.**

Source code lives in a separate private repository.

---

## 📥 התקנה והפעלה ראשונה

האפליקציה עדיין לא אושרה רשמית אצל Apple / Microsoft, ולכן **בפתיחה הראשונה** מערכת ההפעלה עלולה להציג אזהרה ("לא ניתן לפתוח" / "Windows protected your PC"). זה תקין לחלוטין — צריך לאשר ידנית **פעם אחת בלבד**. אחרי זה האפליקציה נפתחת רגיל ומתעדכנת אוטומטית.

### 🪟 Windows

1. הורד את `Saleso-Desktop-Setup-x.y.z.exe` מעמוד ה-[Releases](../../releases/latest).
2. אם הדפדפן מזהיר שהקובץ "עלול להזיק" — בחר **Keep / שמירה**.
3. הפעל את הקובץ. אם מופיע מסך כחול **"Windows protected your PC"**:
   - לחץ **More info** (מידע נוסף).
   - לחץ **Run anyway** (הפעל בכל זאת).
4. עקוב אחרי אשף ההתקנה — האפליקציה תיפתח אוטומטית בסיום.

> **אם ההתקנה לא מתחילה:** לחיצה ימנית על הקובץ → **Properties** → סמן **Unblock** → **OK**, ונסה שוב.

**⚠️ חשוב — הרשאת מיקרופון (אחרת ההקלטה תכלול רק את הצד השני):**
פתח **Settings → Privacy & security → Microphone**, ודא ש-**"Microphone access"** וגם **"Let apps access your microphone"** דלוקים. בלי זה Windows חוסם את המיקרופון והקול שלך לא יוקלט.

### 🍎 macOS (Apple Silicon — M1/M2/M3/M4)

1. הורד את `Saleso-Desktop-x.y.z-arm64.dmg` מעמוד ה-[Releases](../../releases/latest).
2. פתח את ה-`.dmg` וגרור את **Saleso Desktop** לתיקיית **Applications**.
3. בפתיחה הראשונה, אם מופיעה הודעה ש"לא ניתן לפתוח כי Apple לא יכולה לוודא...":
   - **לחיצה ימנית** (או Control+קליק) על האפליקציה ב-Applications → **Open**, ובחלון שמופיע — שוב **Open**.
   - לחלופין: **System Settings → Privacy & Security**, גלול למטה ולחץ **Open Anyway** ליד שם האפליקציה.
4. אשר לאפליקציה את ההרשאות כשהיא מבקשת — **מיקרופון** ו-**הקלטת מסך** (Screen Recording). שתיהן נדרשות כדי להקליט את **שני** צדדי השיחה.

> **אם מופיעה הודעה ש"האפליקציה פגומה / is damaged":** זה סימון ההסגר (quarantine) של macOS. פתח **Terminal** והרץ:
> ```bash
> xattr -cr "/Applications/Saleso Desktop.app"
> ```
> ואז פתח שוב את האפליקציה.

---

## 🔄 עדכונים

אחרי ההתקנה הראשונה האפליקציה בודקת ומורידה עדכונים **אוטומטית** מ-`latest.yml` — אין צורך להוריד ידנית שוב.
