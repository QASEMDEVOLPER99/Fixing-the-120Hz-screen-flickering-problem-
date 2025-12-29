# Fixing-the-120Hz-screen-flickering-problem-
Magisk Manager models must be flashed from Magisk. 
Samsung Display Comfort Fix
===========================

تحسين استقرار شاشة هواتف سامسونج وإراحة العين

المميزات:
- إصلاح ترميش الشاشة عند 120/60 هرتز
- معدل التحديث اختياري حسب النظام أو اللعبة
- ألوان أخف وطبيعية لتقليل إجهاد العين
- تحسين سلاسة النظام والألعاب بدون lag
- يحافظ على بياناتك، بدون فورمات

سكربت تثبيت Magisk Module:
---------------------------
#!/system/bin/sh

# السماح للأجهزة أو الألعاب بتغيير معدل التحديث حسب الحاجة
resetprop ro.surface_flinger.enable_frame_rate_override true

# تحسين الألوان وراحة العين
resetprop persist.sys.sf.color_saturation 0.85
resetprop persist.sys.sf.color_mode natural
resetprop persist.sys.sf.contrast 0.9
resetprop persist.sys.sf.brightness_boost false
resetprop ro.surface_flinger.use_color_management true
resetprop ro.surface_flinger.has_wide_color_display true

أمر التحقق من معدل التحديث الحالي:
-----------------------------------
dumpsys display | grep "mRefreshRate"

ملاحظات مهمة:
--------------
- مناسب لهواتف سامسونج بروم معدل مثل LineageOS
- يمكن تعديل إعدادات معدل التحديث من الإعدادات حسب الحاجة
- مصمم لتقليل إجهاد العين مع الحفاظ على سلاسة الأداء
