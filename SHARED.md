# المستورَد: ما يمكن استعماله من هذا المستودع في مشاريع أخرى

الطريقة: اقرأ الملف بمساره من الفرع المذكور، وانسخ ما تستعمله فقط إلى فرع مشروعك، وسجّل المصدر في `MANIFEST.md`.

## تعليمات
| ما هو | أين |
|---|---|
| طريقة تصميم الأيقونات وتحريكها (مختصرة) | `shared/ICON_STYLE.md` على `main` |
| الدليل الكامل لأسلوب الأيقونات (المواصفات، لوحة الألوان، قائمة التحقق) | فرع `feature/import-pictogram-pack` ← `assets/pictogram-pack/original-pack/pictogram-style-guide.md` |
| دليل تصميم أيقونة جديدة (نص جاهز يُرسل للذكاء الاصطناعي) | فرع `feature/import-pictogram-pack` ← `assets/pictogram-pack/كيفية-تصميم-أيقونة-جديدة.md` |
| قاعدة توثيق الملفات | `AI_RULES.md` على `main` |

## نماذج وملفات
| ما هو | الفرع | المسار |
|---|---|---|
| حزمة البيكتوغرام: 41 أيقونة أصلية + 6 ثابتة + نسخة متحركة | `feature/import-pictogram-pack` | `assets/pictogram-pack/` |
| الرقاقة 2D (الأيقونة 42) | `feature/casino-chip-icon` | `assets/new-icons/casino-chip/42-casino-chip.svg` |
| الرقاقة 3D بسماكة حقيقية وقلب 360° (وجه خلفي + 72 لوحة للحافة، يُنسخ منها كود البناء) | `feature/casino-chip-icon` | `assets/new-icons/casino-chip/casino-chip-3d.html` |
| الرقاقة متحركة (دخول، تمايل، خروج) | `feature/casino-chip-icon` | `assets/new-icons/casino-chip/casino-chip-animated.html` |
| بئر الماء المسطح المعتمد (v4) | `feature/water-well-icon` | `assets/new-icons/water-well/43-water-well-top-v4.svg` |
| ورقة آص السباتي 2D / 3D | `feature/playing-card-icon` | `assets/new-icons/playing-card/44-playing-card.svg` و`playing-card-3d.html` |
| قالب مشهد ثلاثي الأبعاد (كاميرا + رقاقة تسقط) | `feature/scene-01-chip-fall` | `assets/scenes/scene-01/scene-01-chip-fall-v5.html` |

ملاحظة: التعريفات مبنية على أسماء الملفات وقراءة سريعة لعناوينها. إن كان هناك شيء آخر تستورده فأضفه هنا.
