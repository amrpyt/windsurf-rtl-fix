# Windsurf RTL Fix 🌊

A professional, minimal solution to enable proper RTL (Right-to-Left) text direction for Arabic, Hebrew, and other RTL languages in Windsurf IDE's chat interface.

<div dir="rtl">

## حل احترافي لدعم العربية في Windsurf 🇸🇦

### المشكلة
Windsurf IDE لا يدعم RTL بشكل تلقائي، مما يجعل النصوص العربية تظهر بشكل خاطئ في واجهة الشات.

### الحل
هذا المشروع يوفر ملف HTML معدل يستخدم JavaScript ذكي لتحديد اتجاه النص تلقائياً، مع دعم النصوص المختلطة (عربي + إنجليزي).

</div>

---

## Features ✨

- ✅ **Auto-detection**: Automatically detects Arabic/RTL text and applies RTL direction
- ✅ **Mixed content**: Handles Arabic + English in the same line perfectly
- ✅ **Code-safe**: Keeps code blocks and technical terms in LTR
- ✅ **Professional lists**: Bullet points and numbers align correctly with text direction
- ✅ **Minimal & clean**: No aggressive CSS overrides, just smart direction detection
- ✅ **Easy to apply**: Simple manual installation
- ✅ **Update-proof**: Keep a backup to reapply after Windsurf updates

---

## Installation 🚀

### Windows (Manual)

1. **Close Windsurf completely**

2. **Download `cascade-panel.html`** from this repository

3. **Locate your Windsurf installation** (usually):
   ```
   C:\Users\YOUR_USERNAME\AppData\Local\Programs\Windsurf\resources\app\extensions\windsurf\
   ```

4. **Backup the original file**:
   - Copy `cascade-panel.html` to a safe location

5. **Replace with the RTL version**:
   - Copy the downloaded `cascade-panel.html` to the location above

6. **Restart Windsurf**

That's it! Your Arabic text will now display correctly.

---

## After Windsurf Updates 🔄

Windsurf updates will replace the modified file. To reapply the fix:

1. Close Windsurf
2. Replace `cascade-panel.html` again with your backup
3. Restart Windsurf

**Tip**: Keep the downloaded `cascade-panel.html` in a safe place for easy reapplication.

---

## How It Works 🔧

The fix uses a lightweight JavaScript that:
- Detects Arabic characters using Unicode ranges
- Sets `dir="auto"` for text elements (handles mixed content)
- Sets explicit `dir="rtl"`/`"ltr"` for list items so bullets align correctly
- Syncs list direction with content
- Keeps code blocks always LTR
- Uses `MutationObserver` to handle dynamic content

**CSS is minimal**:
- No forced global direction
- Code blocks: `direction: ltr`
- Lists: direction follows content via `dir` attribute
- Text alignment: `text-align: start` for natural flow

---

## Supported Languages 🌍

- Arabic (العربية) 🇸🇦
- Hebrew (עברית) 🇮🇱
- Persian (فارسی) 🇮🇷
- Urdu (اردو) 🇵🇰
- Any other RTL language

---

## Screenshots 📸

### Before
Text appears LTR with incorrect alignment

### After
- Arabic text flows naturally from right to left
- English text stays left to right
- Mixed lines (Arabic + English) display correctly
- Bullet points align with text direction
- Code blocks remain LTR

---

## Troubleshooting 🔍

### Issue: Changes don't apply
**Solution**: Make sure Windsurf is completely closed before replacing the file

### Issue: Text still appears LTR
**Solution**: Hard restart Windsurf (close all windows and reopen)

### Issue: After update, RTL stops working
**Solution**: This is expected - Windsurf updates replace the file. Simply reapply the fix.

---

## Technical Details 📋

**File location**:
```
C:\Users\[USERNAME]\AppData\Local\Programs\Windsurf\resources\app\extensions\windsurf\cascade-panel.html
```

**Detection logic**:
- Unicode RTL ranges: Hebrew (0590-05FF), Arabic (0600-06FF), Arabic Supplement (0750-077F), Arabic Extended-A (08A0-08FF), Arabic Presentation Forms (FB1D-FDFF, FE70-FEFC)
- Elements targeted: `p, li, div, span, h1-h6, blockquote, td, th`
- Lists: direction set on `ul/ol` based on first non-empty `li`

**Performance**: 
- Minimal overhead - runs only on DOM changes
- No layout reflows from CSS overrides
- Efficient MutationObserver with targeted selectors

---

## Contributing 🤝

Contributions are welcome! Feel free to:
- Report bugs via Issues
- Suggest improvements
- Submit pull requests
- Share with others who need RTL support

---

## License 📄

MIT License - Feel free to use and modify as needed.

---

## Credits 💝

Created with ❤️ for the Arabic-speaking developer community.

If this helped you, please ⭐ star the repo!

---

<div dir="rtl">

## تواصل معنا

إذا واجهت أي مشاكل أو عندك اقتراحات، افتح Issue على GitHub!

</div>

---

## Changelog 📝

### v1.0.0 (2025-01-21)
- Initial release
- Auto RTL/LTR detection
- Mixed content support (Arabic + English)
- Professional list alignment
- Minimal CSS approach
- Code blocks stay LTR