<p align="center">
  <a href="https://jeronimovis.github.io/lessonrender/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo/logo-dark.svg">
      <img src="assets/logo/logo-light.svg" alt="LessonRender" width="380">
    </picture>
  </a>
</p>

<h3 align="center">Turn anything into an interactive English lesson.</h3>

<p align="center">
A YouTube video, your own text, a recording. A free AI writes the exercises,<br>
LessonRender turns them into a page your students can use, and a visual editor lets you change any of it with a click.
</p>

<p align="center">
  <a href="https://jeronimovis.github.io/lessonrender/"><img src="assets/buttons/visit-website.svg" alt="Visit the website" width="280"></a>
  <a href="https://jeronimovis.github.io/lessonrender/lessons/house-tour/"><img src="assets/buttons/try-lesson.svg" alt="Try a finished lesson" width="280"></a>
  <a href="https://github.com/jeronimovis/lessonrender/raw/main/assets/starter-kit.zip"><img src="assets/buttons/download-kit.svg" alt="Download the starter kit" width="280"></a>
</p>

<p align="center">
  <a href="https://jeronimovis.github.io/lessonrender/lessons/living-on-your-own/">
    <img src="assets/lesson-preview.png" alt="The same LessonRender lesson, Living on Your Own, in three of its styles: Editorial, Neon and Modern Pastel" width="820">
  </a>
</p>

---

## Who it's for

Made by an English teacher, for English teachers.

- **Teachers who love authentic material.** An interview, a house tour, a podcast, a news story, cut into the clips you need.
- **Every level, A1 to C2.** Clips, words, grammar and tasks fit your learners: slow, clear stretches for beginners, irony and implied meaning for a proficiency group.
- **Groups with a field.** Architects, nurses, university students, teenagers who play video games. Say who your learners are, and the vocabulary and discussion follow.
- **Teachers who don't code.** Choices in a form, a prompt to copy, a lesson to paste. A free AI is enough.
- **In class, online or at home.** Project it, share your screen on Zoom, or send the link for homework. It works on phones too.
- **Teachers on a budget.** Free and open source. It runs on free hosting, or straight from a folder on your computer.

## What your students get

- **Clips that start and stop where you choose**, from YouTube, MP3 or MP4, with the transcript folded underneath.
- **Fifteen kinds of activity** that check themselves: gaps, true or false, multiple choice, matching, ordering, word formation, key word transformations and more.
- **Help when they're stuck**: a word bank to open, and an answer key at the end.
- **Reading texts, images, timers**, useful-language boxes, role cards and timelines.
- **Thirteen styles**, from a quiet newspaper page to bright neon, each in light, mid and dark. They work on phones, projectors and paper.

And for you: teacher's notes, folded away at the bottom of the page.

## Three pages and a text file

| Page | What it does |
|---|---|
| [`wizard.html`](https://jeronimovis.github.io/lessonrender/online/wizard.html) | **Create.** Turns a YouTube video, your own text or your own recording into a prompt for any AI, with `SKILL.md`. It explains each step as you go, and **Alt+T** changes its colour. |
| [`index.html`](https://jeronimovis.github.io/lessonrender/online/) | **Show.** Turns the lesson into the page your students use. |
| [`editor.html`](https://jeronimovis.github.io/lessonrender/online/editor.html) | **Edit.** Changes the lesson with a click and saves it back to `data.md`. |

The lesson itself is `data.md`: plain text with a simple mark for each exercise, so any AI can write it in a minute, even a free one.

<table>
  <tr>
    <td width="50%"><img src="assets/before-data-md.png" alt="A lesson file in plain text: a part title, an exercise, a YouTube clip and true or false sentences"></td>
    <td width="50%"><img src="assets/after-lesson.png" alt="The same lesson in LessonRender: the exercise with its YouTube clip"></td>
  </tr>
  <tr>
    <td align="center"><b>data.md</b> · what the AI writes</td>
    <td align="center"><b>index.html</b> · what your students see</td>
  </tr>
</table>

## The editor

<p align="center"><img src="assets/editor.png" alt="The LessonRender editor: the exercises and their forms on the left, and a live preview of the lesson on the right" width="820"></p>

The lesson on one side, piece by piece, and the page your students will see on the other. Press **Edit** in any lesson, or **Ctrl+E**.

- **Every part, exercise and element** in its own place: move, edit, add or delete.
- **Forms** to trim a clip second by second, flip a true or false, or pick the correct option.
- **About thirty elements** to add, from video and gap fills to role cards, timers and teacher's notes.
- **Mistakes fix themselves**: unclosed tags, curly quotes, stray lines. Anything the editor can't decide is marked where it is.
- **Saves to the file**: straight back to `data.md` in Chrome and Edge, as a download in other browsers.
- **Faithful**: the file stays exactly as it was except for what you change.

## Get it

- **[Online](https://jeronimovis.github.io/lessonrender/online/wizard.html)**: the wizard, LessonRender and the editor in your browser. Best for YouTube lessons.
- **[Flash kit](https://github.com/jeronimovis/lessonrender/raw/main/assets/starter-kit-flash.zip)**: `index.html`, `wizard.html`, `editor.html` and `SKILL.md` in one folder.
- **[Starter kit](https://github.com/jeronimovis/lessonrender/raw/main/assets/starter-kit.zip)**: the same, plus an example lesson with its audio and video.

## Where a lesson opens

Browsers limit what a page can load, so each way of opening a lesson can play different things.

| The lesson has | On your computer | [LessonRender online](https://jeronimovis.github.io/lessonrender/online/) | Your own website |
|---|:---:|:---:|:---:|
| Text and exercises only | ✓ | ✓ | ✓ |
| Your own images, audio or video | ✓ | ✗ | ✓ |
| YouTube clips | ✗ | ✓ | ✓ |
| Your recordings and YouTube together | ✗ | ✗ | ✓ |

LessonRender keeps no scores and asks for no logins. It is a few small pages that open in any browser and run on cheap or free hosting, such as GitHub Pages.

## Examples

- **[Living on Your Own](https://jeronimovis.github.io/lessonrender/lessons/living-on-your-own/)**: a B2 lesson with three clips from a YouTube video about renting your first apartment.
- **[House tour](https://jeronimovis.github.io/lessonrender/lessons/house-tour/)**: a complete C1 lesson for architects, made from a YouTube house tour.
- **[Feature guide](https://jeronimovis.github.io/lessonrender/lessons/feature-guide/)**: a lesson about the engineering of Venice that shows every activity, with how each one is written.
- **Grammar through a video game**: an A1 student switched off whenever grammar came up. He plays Rust, so an AI wrote a 300-word text about the game in the present simple and present continuous, and the lesson was made from it. He laughed through half the class.

<p align="center"><img src="assets/rust-lesson.png" alt="A LessonRender lesson in the concrete style: What Rust fans like about the game" width="420"></p>

## For the curious

- **[Reference](https://jeronimovis.github.io/lessonrender/assets/LessonRender-reference.html)**: every tag, option and style, with the code beside the working result.
- **[Specification](assets/LessonRender-spec.md)**: the complete notation, written for AI assistants.
- **[SKILL.md](ai/SKILL.md)**: teaches any AI assistant to write LessonRender lessons, at any level from A1 to C2.
- **How it works**: `index.html` reads the lesson text and builds the page inside the browser. The editor's preview is a copy of `index.html`, so it shows the lesson exactly as students will see it. The only outside resources are Google Fonts and, for YouTube clips, the YouTube player.

```
lessonrender/
├── index.html      the website
├── online/         LessonRender, the wizard and the editor, online
├── lessons/        living-on-your-own/, house-tour/ and feature-guide/
├── starter-kit/    the files inside starter-kit.zip
├── ai/             SKILL.md
└── assets/         logo, screenshots, kits, reference, specification
```

## Licence

[MIT](LICENSE). Free to use, change and share.

Made by [Jerónimo Visñovezky](https://jeronimov.org), English teacher.
