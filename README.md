# -FastUninstaller
A lightweight, fast, and customizable Windows application uninstaller built with C# &amp; Windows Forms, supporting silent uninstall, themes, and multiple languages. | أداة خفيفة وسريعة لإدارة وإزالة برامج ويندوز مع دعم الوضع الصامت وتعدد اللغات














# ⚡ FastUninstaller

<p align="center">
  <b>A lightweight, fast, and customizable Windows application uninstaller built with C# & Windows Forms.</b>
</p>

<p align="center">
  <a href="#-english">English</a> •
  <a href="#-العربية">العربية</a>
</p>

---

## 🇬🇧 English

**FastUninstaller** is a fast, clean, and portable utility for Windows that lists installed applications from the system registry and lets you search, sort, inspect, and uninstall programs effortlessly—including silent uninstallation support.

### ✨ Features
* **Complete App Detection:** Scans 64-bit, 32-bit, and Current User registry paths (`Uninstall` keys) to display installed software with name, version, publisher, estimated size, install date, and type.
* **Instant Search & Column Sorting:** Real-time filtering by application name/keywords and ascending/descending sorting across any column.
* **Flexible Uninstallation:** Run the standard uninstaller or enable **Silent Mode** to execute silent uninstall commands automatically when supported by the app.
* **Quick Actions:** Open the installation folder directly, copy the uninstall command to the clipboard, or refresh the list on demand.
* **Customizable UI & Multi-Language Support:** Switch between Light and Dark themes, set a custom background image, persist settings via `settings.ini`, and switch languages (built-in support plus external `.lang` files).

### 🚀 How to Use
1. **Launch:** Run `Uninstaller.exe` *(running as Administrator is recommended when uninstalling system-wide software)*.
2. **Search & Sort:** Type in the search bar to filter apps instantly, or click any column header to sort.
3. **Uninstall an App:**
   * Select an application from the list and click **Uninstall**.
   * Check **Silent** before uninstalling if you want to run the silent uninstall command (when supported).
   * Confirm the prompt and follow any on-screen uninstaller steps if shown.
4. **Extra Tools:** Use the toolbar/menu options to open the install directory, copy uninstall strings, change themes, set a wallpaper, or switch the interface language.

### 📋 Requirements
* Windows 7 / 8 / 10 / 11
* .NET Framework / .NET Desktop Runtime (depending on your build target)

### ⚠️ Notes
* Some uninstallers require **Administrator privileges** or closing background processes before removal.
* Not all applications support silent uninstallation; if a silent flag is unavailable, the standard uninstaller will run instead.

---

## 🇮🇶 العربية

**FastUninstaller** أداة خفيفة وسريعة لنظام Windows لعرض وإدارة وإزالة البرامج المثبتة من سجل النظام (Registry) بواجهة سلسة، مع دعم البحث الفوري، الفرز، الإزالة الصامتة (Silent)، وتخصيص المظهر واللغة.

### ✨ المميزات
* **قراءة شاملة للبرامج:** يفحص مسارات سجل النظام (64-bit و32-bit وبرامج المستخدم الحالي) ويعرض الاسم، الإصدار، الناشر، الحجم التقريبي، تاريخ التثبيت، والنوع.
* **بحث فوري وفرز سريع:** تصفية مباشرة بمجرد الكتابة في شريط البحث، وترتيب تصاعدي أو تنازلي عند الضغط على رأس أي عمود.
* **خيارات إزالة مرنة:** تشغيل مزيل البرنامج الرسمي أو تفعيل وضع **Silent** لتنفيذ الإزالة الصامتة تلقائياً للبرامج التي تدعمها.
* **أدوات سريعة:** فتح مجلد التثبيت مباشرة، نسخ أمر الإزالة إلى الحافظة، وتحديث القائمة بضغطة زر.
* **تخصيص الواجهة وتعدد اللغات:** التبديل بين الوضع الفاتح والداكن، تعيين صورة خلفية مخصصة، حفظ الإعدادات تلقائياً في `settings.ini`، ودعم لغات متعددة مع إمكانية إضافة ملفات ترجمة خارجية (`.lang`).

### 🚀 طريقة الاستعمال
1. **التشغيل:** شغّل ملف `Uninstaller.exe` *(يُفضّل تشغيله كمسؤول Run as Administrator عند إزالة البرامج المثبتة على مستوى النظام)*.
2. **البحث والفرز:** اكتب اسم البرنامج في شريط البحث للوصول إليه فوراً، أو اضغط على عنوان أي عمود لترتيب القائمة.
3. **إزالة برنامج:**
   * حدّد البرنامج المطلوب من القائمة واضغط على **Uninstall**.
   * فعّل خيار **Silent** إذا أردت تشغيل الإزالة الصامتة للتطبيقات التي تدعم ذلك.
   * أكّد رسالة الحذف واتبع خطوات المزيل إذا ظهرت.
4. **خيارات إضافية:** يمكنك فتح مجلد البرنامج، نسخ أمر الإزالة، تغيير المظهر (فاتح/داكن)، تعيين خلفية، أو تغيير لغة الواجهة.

### 📋 المتطلبات
* نظام التشغيل Windows 7 / 8 / 10 / 11
* حزمة .NET Framework أو .NET Desktop Runtime (حسب إصدار البناء)

### ⚠️ ملاحظات
* بعض البرامج تتطلب **صلاحيات المسؤول** أو إغلاق البرنامج من الخلفية قبل إتمام عملية الحذف.
* ليست كل البرامج تدعم الإزالة الصامتة؛ في حال عدم توفر أمر إزالة صامت، سيعمل المزيل الاعتيادي تلقائياً.

---

## 📄 License
This project is open-source. Feel free to use, modify, and distribute it under the terms of your chosen license (e.g., MIT License).
