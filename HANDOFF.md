# MG — حالة المشروع
آخر تحديث: 2026-12-04

## الفروع (الأحدث في الأسفل)
| الفرع | الجديد فيه | يُبنى على | الحالة |
|---|---|---|---|
| `feature/import-pictogram-pack` | حزمة البيكتوغرام المستوردة (41 أيقونة أصلية، 6 ثابتة، نسخة متحركة، دليل الأسلوب) | main | منتهٍ |
| `feature/casino-chip-icon` | أيقونة شريحة الكازينو (2D/3D/متحركة) + صورة مرجعية | import-pictogram-pack | منتهٍ |
| `feature/water-well-icon` | أيقونة بئر الماء ونسخها | casino-chip-icon | منتهٍ |
| `feature/playing-card-icon` | أيقونة ورقة اللعب ونسخها + صورة مرجعية | water-well-icon | منتهٍ |
| `feature/scene-01-chip-fall` | المشهد 1 (5 نسخ) | playing-card-icon | منتهٍ |
| `feature/scene-02-chip-chase` | المشهد 2 | scene-01-chip-fall | منتهٍ |
| `feature/scene-03-chip-into-well` | المشهد 3 + storyboard | scene-02-chip-chase | منتهٍ |
| `feature/scene-04-water-to-table` | المشهد 4 | scene-03-chip-into-well | منتهٍ |
| `feature/scene-06-card-flip` | المشهد 5 (فرد الأوراق) والمشهد 6 (قلب الورقة) | scene-04-water-to-table | الأحدث |

ملاحظة: لا يوجد فرع `scene-05`؛ ملف المشهد 5 موجود داخل فرع المشهد 6.
حالة "منتهٍ" مستنتجة من أن فروعاً أخرى بُنيت عليها، وتُصحَّح عند المراجعة.

## الحالي
- بانتظار: مراجعة صاحب المشروع للمشهدين 5 و6 ثم دمج الفروع في `main`
- المهمة التالية: (يحددها صاحب المشروع)

## قواعد ثابتة
- كل القواعد في `DESIGN_RULES.md`؛ فهرس المشاهد ولقطات نهايتها في `SCENES.md`.
- الأبعاد: لوحة الأيقونات 200×200؛ المشاهد 2D بوحدة u = 1% من عرض الإطار.
- الملفات المشتركة: `assets/pictogram-pack/`، `assets/new-icons/`، `assets/references/`

## القادم
- scene-07 ... (من القالب الأصلي، يُؤكَّد)

## ملاحظات
- `PROGRESS.md` داخل كل فرع أرشيف تاريخي قديم؛ لا يُقرأ إلا للضرورة.
- المستودع عام (Public) فعلياً، بينما أرشيف `PROGRESS.md` يقول إنه خاص؛ راجع الإعدادات.
- مفاتيح GitHub التي ظهرت في المحادثات يجب إلغاؤها واستبدالها بـ Fine-grained token.
