manga-maker — Claude Code skill

Apni kahani batao, poora manga ban jaata hai. Claude Code story bible, characters, page-by-page script,
panel layouts, art, speech bubbles, SFX aur PDF/CBZ export tak sab khud karta hai.

Language: English, Hindi (Devanagari) ya Hinglish • Black-and-white ya colour • LTR ya RTL

1. Install

Option A — personal (sab projects mein):

mkdir -p ~/.claude/skills
unzip manga-maker.skill -d ~/.claude/skills/
# result: ~/.claude/skills/manga-maker/SKILL.md

Option B — sirf ek project mein:

mkdir -p .claude/skills
unzip manga-maker.skill -d .claude/skills/

Requirements:

pip install -U pillow        # Pillow >= 10 (zaroori)
pip install requests         # sirf tab, jab OpenAI/Gemini se art generate karna ho

2. Quick start

Claude Code kholo aur bolo:

"Ek manga banao: ek 16 saal ka ladka board exams ke tension mein chai tapri par ek lesson seekhta hai.
Hinglish, black-and-white, 10 pages."

Claude pehle 5 chhote sawal poochega (language, length, look, art source), phir ye karega:

Phase
Kya hota hai
Output
0
Intake + project folder banana
init_project.py
1
Story bible
bible/story_bible.md
2
Characters + art style lock
bible/character_sheet.md, characters/*.png ✋
3
Chapter outline (har page ka beat)
bible/chapter_outline.md
4
Page scripts → pages.json + validation
pages.json
5
Storyboard (grey boxes + bubbles) ✋
output/storyboard/
6
Panel art + lettering
art/, output/pages/
7
Export
output/book/*.pdf, .cbz, contact sheet

✋ = Claude yahan ruk kar tumse approval maangta hai. Story badalna sabse sasta storyboard stage par hai,
art banne se pehle.

3. Art ke 3 raaste

Raasta
Kya chahiye
Kharcha
Manual (default)
Kuch nahi. Claude art/PROMPTS.md banata hai; tum prompts kisi bhi image tool mein paste karke file art/p01_02.png jaise naam se save karo
Free
API
OPENAI_API_KEY ya GEMINI_API_KEY (env var) + pip install requests
Tumhare account se, har panel = 1 image
Apni drawings
PNG/JPG art/ folder mein
Free

API se pehle sirf page 1 chalao, dekho, phir baaki. Model name error aaye to:
MANGA_OPENAI_MODEL / MANGA_GEMINI_MODEL env var se badlo.

4. Scripts (manual use)

SKILL_DIR = jahan skill install hui hai (jaise ~/.claude/skills/manga-maker).

python SKILL_DIR/scripts/init_project.py my-manga --title "Chai Tapri" --lang hinglish
python SKILL_DIR/scripts/validate_project.py my-manga
python SKILL_DIR/scripts/render_pages.py my-manga --storyboard      # preview, bina art ke
python SKILL_DIR/scripts/generate_art.py my-manga --characters --backend manual
python SKILL_DIR/scripts/generate_art.py my-manga --backend openai --pages 1
python SKILL_DIR/scripts/generate_art.py my-manga --only p03_02 --force --backend gemini
python SKILL_DIR/scripts/render_pages.py my-manga                   # final lettered pages
python SKILL_DIR/scripts/export_book.py my-manga                    # PDF + CBZ + contact sheet
python SKILL_DIR/scripts/layouts.py                                 # saare layouts ki list

5. Project folder

my-manga/
├── bible/        story_bible.md, character_sheet.md, chapter_outline.md, page_script.md
├── characters/   approved character sheets
├── art/          panel images (p01_01.png ...), PROMPTS.md
├── fonts/        .ttf / .otf files
├── pages.json    poora manga data ke roop mein
└── output/       storyboard/, pages/, book/

pages.json ka poora format: references/page-schema.md aur assets/schema/pages.schema.json.
Ek chalta hua example: assets/example/chai-tapri/pages.json.

6. Fonts aur Hindi

• Fonts apne project ke fonts/ folder mein daalo (Google Fonts, free):
Comic Neue (dialogue), Bangers / Anton (SFX, shout, title),
Noto Sans Devanagari / Hind / Mukta / Baloo 2 (Hindi).
• Hindi text ke liye Pillow mein libraqm hona chahiye:
python -c "from PIL import features; print(features.check('raqm'))" → True.
False ho to pip install -U pillow.
• Agar Hindi ki jagah ▯▯▯ dikhe, to Devanagari font missing hai.
• Hinglish (Roman letters) mein koi special font nahi chahiye.

7. Troubleshooting

Problem
Solution
ERROR: layout has N panels but M given
pages.json mein panels ki sankhya layout se match karo
Art mein letters/gibberish
Prompt mein "absolutely no text" dohrao; scene mein signboards/books mat rakho
Character ka chehra badalta hai
Character sheet approve karo, --only pXX_YY --force se panel dobara banao
Bubble chehre par aa gaya
pos / width badlo ya line chhoti karo (max 22 words)
API se connection error
Network check karo, ya manual mode use karo
Missing art ka warning
Renderer grey placeholder bana deta hai; art/ mein file daalo

8. Limits aur legal

• AI art mein characters ki consistency perfect nahi hoti; character sheets aur reference images se kaafi behtar hoti hai.
• Hindi lettering aur API backends is skill ke bundled tests mein live verify nahi hue; apne system par ek page se test karo.
• Original characters/world hi banao. Existing manga/anime/comic ke characters, names ya catchphrases copy mat karo.
• Kisi living artist ka naam lekar "us style mein" mat banao; look ko neutral shabdon mein describe karo.
• Publish karne se pehle platform ki AI-art disclosure policy aur image provider ke terms check karo.
• Reference scans (jaise tumhare diye pages) sirf layout aur lettering seekhne ke liye hain.

9. Skill ke andar kya hai

manga-maker/
├── SKILL.md                     workflow (Claude yehi padhta hai)
├── read.md                      ye file
├── scripts/                     layouts, fonts, init, validate, generate_art, render_pages, export_book
├── references/                  manga-craft, image-prompting, fonts-and-lettering, materials-checklist, page-schema
└── assets/                      templates/, schema/, example/
