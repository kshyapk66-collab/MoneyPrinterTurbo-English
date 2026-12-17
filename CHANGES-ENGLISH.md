# English Version — Kya Badla

Sirf language English ki gayi hai. Koi feature change nahi, koi rebrand nahi,
baaki sab kuch original MoneyPrinterTurbo jaisa hi hai.

## Changes
1. `config.example.toml` — `[ui]` section me `language = "en"` set kiya
   (pehle commented tha: `# language = "zh"`). App pehli baar chalne par
   `config.toml` isi file se banta hai, isliye WebUI khulte hi English me
   aayega — browser Chinese ho tab bhi, kyunki saved language ko sabse
   pehli priority milti hai (`app/utils/utils.py: resolve_ui_language`).
2. `README.md` — ab English wala hai (pehle Chinese tha). Chinese README
   `README-zh.md` naam se safe rakha hai, kuch delete nahi hua.
   Upar ke language links bhi theek kar diye.

## Check kiya gaya
- `webui/i18n/en.json` pura hai: 1030/1030 keys, koi key missing nahi,
  kisi English value me Chinese text nahi.
- WebUI code me hardcoded Chinese UI text nahi mila (sab i18n se aata hai).
- CLI (`cli.py`) ke Chinese shabd sirf code comments me hain, user ko
  dikhne wala text English hai.
- Syntax check pass: `webui/Main.py`, `webui/core/session.py`,
  `app/utils/utils.py` (py_compile).

## Note
- Language selector app ke andar ab bhi hai — user chahe to wahan se
  dusri language chun sakta hai, wo setting save ho jati hai.
- Code ke andar ke comments ab bhi zyadaatar Chinese me hain; ye user ko
  kabhi dikhte nahi, isliye chhode gaye hain (sab same rakhne ki shart).
- Video ki script/voice language alag setting hai (`video_language`),
  wo pehle jaisi hi rakhi hai — app ke andar se chuni jati hai.
