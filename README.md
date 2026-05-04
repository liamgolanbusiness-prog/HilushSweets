# הילוש מתוקים – אשקלון

אתר תדמית, מובייל-ראשון, בעברית עם תמיכה מלאה ב-RTL לעסק "הילוש מתוקים" באשקלון.

## הפעלה מקומית

פותחים את `index.html` בדפדפן, או מריצים שרת סטטי קל:

```bash
# Python
python -m http.server 5500

# Node
npx serve .
```

ואז גולשים אל `http://localhost:5500`.

## מה יש באתר?

- 🎨 עיצוב מודרני, צבעוני וממותג לסוכריות (ורוד · סגול · כתום)
- 📱 Mobile-first, רספונסיבי לכל מסך
- ✨ אנימציות, אפקטי 3D, פרלקסה ו-scroll reveal
- 🟢 כפתור וואטסאפ צף
- 🔗 קישורים לרשתות חברתיות (אינסטגרם, פייסבוק, טיקטוק)
- ♿ נגישות: skip link, סדר טאב, aria-labels, focus states, prefers-reduced-motion
- 🔍 SEO: Open Graph, Twitter Cards, JSON-LD (LocalBusiness), sitemap, robots
- 📦 PWA: manifest, theme color, מתקין למסך הבית

## מבנה

```
index.html              ← דף ראשי
manifest.webmanifest    ← PWA manifest
robots.txt              ← הוראות לסורקים
sitemap.xml             ← מפת אתר
assets/
  ├── favicon.svg
  ├── og-cover.svg
  ├── css/styles.css
  └── js/main.js
```

## דברים שצריך להחליף לפני העלאה לפרודקשן

חפשו את המחרוזות הבאות בקבצים והחליפו לפרטים האמיתיים:

- `+972500000000` / `050-000-0000` — מספר הטלפון/וואטסאפ של העסק
- `hello@hilushsweets.co.il` — כתובת אימייל
- `https://hilushsweets.co.il/` — הדומיין הסופי
- `https://www.instagram.com/` / `facebook.com/` / `tiktok.com/` — קישורי רשתות חברתיות
- כתובת מדויקת בתוך ה-JSON-LD ובסקשן "צרו קשר"

## רישיון

© הילוש מתוקים. כל הזכויות שמורות.
