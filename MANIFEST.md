# MANIFEST — feature/scene-06-card-flip

- يُبنى على: `feature/scene-04-water-to-table` (كل ملفاته موجودة هنا أيضاً)
- المشروع: `ace-of-clubs` (ملفه `projects/ace-of-clubs.md` على `main`)
- التعليمات: `CLAUDE.md` على فرع `main` (المرجع الوحيد)
- `PROGRESS.md` في هذا الفرع أرشيف قديم، لا يُقرأ إلا للضرورة
- التعريفات أدناه مبنية على أسماء الملفات ومساراتها، وتُصحَّح عند الاستعمال (انظر AI_RULES.md)

## الجديد في هذا الفرع
- `assets/scenes/scene-05/` — المشهد 5: 13 ورقة تنتشر معاً إلى قوس دائري — scene-05-card-fan.html (رفعه صاحب المشروع؛ موجود في هذا الفرع وليس له فرع مستقل)
- `assets/scenes/scene-06/` — المشهد 6: بطاقة تنفصل وتنزلق للمركز وتنقلب لتظهر آص السباتي (6.4 ثانية) — scene-06-card-flip.html

## كل ما في الفرع (خريطة مختصرة، الموروث للمرجع فقط)
- `assets/pictogram-pack/original-pack/icons/` — 41 أيقونة بيكتوغرام أصلية (SVG، viewBox 200×200) مرقمة 01–41 — مرجع الأسلوب
- `assets/pictogram-pack/original-pack/pictogram-style-guide.md` — دليل أسلوب البيكتوغرام: المواصفات الإلزامية ولوحة الألوان وقائمة التحقق (ملخصه في shared/ICON_STYLE.md على main)
- `assets/pictogram-pack/icons-static/` — 6 أيقونات ثابتة (نار، قلب، جرس، فكرة، ماء، نجمة) + preview.png معاينة لها
- `assets/pictogram-pack/animated/` — pictogram-animated-v1.html — الأيقونات متحركة بـ CSS (دخول، وسط المشهد، خروج)
- `assets/pictogram-pack/كيفية-تصميم-أيقونة-جديدة.md` — دليل بالعربية لتصميم وتحريك أيقونة جديدة وقواعد الألوان والتحريك
- `assets/new-icons/casino-chip/` — الأيقونة 42 شريحة الكازينو: 42-casino-chip.svg (2D)، casino-chip-3d.html (3D بسماكة حقيقية وقلب 360°، SVG+CSS)، casino-chip-animated.html (متحركة)
- `assets/new-icons/water-well/` — الأيقونة 43 بئر الماء (منظر علوي): 43-water-well-top.svg الأولى، v2 (بعارضة وحبل)، v3 (بلا يد التدوير)، v4 (بلا خشب: **المعتمدة**)، realistic (واقعية، غير معتمدة)، water-well-animated.html متحركة، water-well-fall.html أنيميشن Canvas للسقوط نحو البئر
- `assets/new-icons/playing-card/` — الأيقونة 44 ورقة آص السباتي 2D مسطحة: 44-playing-card.svg/.png (الحالية، فيها تدرج cardTone مقصود)، v1 وv2 نسختان سابقتان محفوظتان، playing-card-3d.html نسخة 3D بوجه وظهر
- `assets/references/` — صورة مرجعية واحدة (الملفان متطابقان بايتاً): رسم يد تلتقط رقاقات وأوراقاً ونرداً وكرة أرضية بألوان بنفسجي وبرتقالي وكريمي وبني داكن
- `assets/scenes/scene-01/` — المشهد 1 (SVG + requestAnimationFrame): سقوط الرقاقة والاقتراب منها — scene-01-chip-fall.html (v1) وv2–v5؛ v5 الأحدث: 5 ثوان، 4 دورات، تنتهي بالوجه للأعلى
- `assets/scenes/scene-02/` — المشهد 2: ملاحقة الرقاقة أثناء السقوط (3 ثوان) — scene-02-chip-chase.html
- `assets/scenes/scene-03/` — المشهد 3: الرقاقة تخترق الماء وتغوص وتتشكل 5 تموجات (6.5 ثانية) — scene-03-chip-into-well.html
- `assets/scenes/scene-04/` — المشهد 4: الماء يتبدد فتظهر طاولة خضراء ورزمة 13 ورقة (6 ثوان) — scene-04-water-to-table.html
- `assets/scenes/scene-05/` — المشهد 5: 13 ورقة تنتشر معاً إلى قوس دائري — scene-05-card-fan.html (رفعه صاحب المشروع؛ موجود في هذا الفرع وليس له فرع مستقل)
- `assets/scenes/scene-06/` — المشهد 6: بطاقة تنفصل وتنزلق للمركز وتنقلب لتظهر آص السباتي (6.4 ثانية) — scene-06-card-flip.html
- `docs/scenes-storyboard.md` — الوصف الحركي والإخراجي للمشاهد الستة كما كتبه صاحب المشروع (المرجع الأصلي؛ ملخصه في projects/ace-of-clubs.md على main)
