# BUILD-NOTES — كيف بيتبنى ويتنشر Godot build

آخر تحديث: 2026-12-28. المحرك: **Godot 4.8-stable** (web export, single-threaded, gl_compatibility).

## الهدف
`/godot/` = بيلد الـAPK الأصلى — **متلمسش**.
`/godot2/` = بيلد المشروع الجديد (`/workspace/godot-game`).

## التصدير
```
Godot_v4.8-stable_linux.x86_64 --headless --path /workspace/godot-game \
  --export-release "Web" build/index.html
```
بيطلع: `index.html`, `index.js`, `index.wasm` (32MB), `index.pck` (≈25KB), أيقونات + worklets.

**تحذير:** التصدير بيكتب `build/` حتى لو السكربت فيه خطأ parse. لازم تشوف الكونسول
(`SCRIPT ERROR: Parse Error`) أو تفتح البيلد وتشوف الشاشة. بناء بسكربت ميّت = شاشة رمادية.

## النشر — ليه فيه خطوة نسخ للـwasm
واجهة رفع جيت هاب بترفض أى ملف > 25MB، والكوميت بيرجع **HTTP 400**. والـ`index.wasm` 32MB.
عشان كده:

1. `godot2.zip` فيه الملفات الصغيرة بس (html / js / pck / png / worklets) — حوالى 130KB.
2. `.github/workflows/pages.yml` بينسخ محرك موجود أصلاً:
   ```
   cp out/godot/godot.wasm out/godot2/index.wasm
   ```
   (`godot/` نفس إصدار المحرك 4.8، فالـwasm متطابق.)

**ده أول حاجة هتكسر البيلد:** لو المحرك اتحدّث (4.9 مثلاً) أو `godot/` اتشال،
الـ`index.js` الجديد هيشتغل مع wasm قديم والعبة مش هتفتح. ساعتها لازم ترفع الـwasm
بطريقة تانية (git push من تيرمنال، أو artifact جوه Actions) وتشيل سطر النسخ.

## خطوات النشر
1. ارفع `godot2.zip` (Replace) على `/` فى الريبو.
2. الوركفلو بيشتغل لوحده على push → Actions → pages → deploy.
3. لو `deploy-pages` فشل بـ "No artifacts named 'github-pages'" ده عطل عابر من جيت هاب:
   أعمل Re-run، أو اعمل كوميت تافه عشان يشغل الوركفلو من جديد.
4. تأكد إن الملف الحى اتغير فعلاً (md5 الـ`index.pck` من اللينك = md5 المحلى).

## حالة الريبو
`site.zip` (لعبة الكانفس) + `godotweb.zip` (بيلد `/godot/`) + `godot2.zip` (بيلد `/godot2/`).

- 2026-12-28 19:46 EET: redeploy trigger (Gemini player sheet in godot2.zip, pck 70520 / md5 219deaea)

- 2026-12-28 20:01 EET: redeploy retry (idle breath + 3/4 sheet)
