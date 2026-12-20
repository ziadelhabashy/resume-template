# 📄 Printable resume page

> **Printable Resume Page – Free HTML CV Template**. A clean one-page resume website that looks good on phones and prints perfectly to an A4 PDF.

A clean, simple resume you can send as a link and also save as a neat one-page PDF. Experience and education on the left, skills, languages and certificates on the right. On a phone it stacks into one column.

**Live demo:** https://ziadelhabashy.github.io/resume-template/

![Preview](preview.png)

## Edit it right in your browser

Open the [live demo](https://ziadelhabashy.github.io/resume-template/) and click any text to change it: your name, job titles, dates, bullet points and section titles. Press **Enter** in a list to add a new line. For skills, click the skills box and type them with commas between them; they turn back into tags when you click away. Your edits are saved in that browser, so you can close the tab and come back. **Start over** brings back the sample resume. When you're done, click **Save as PDF**.

## Or host your own copy in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the **EDIT THIS** block, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block near the bottom:

```js
const CONFIG = {
  NAME: 'Your Name',
  ROLE: 'Product Designer',
  CONTACT: [ { label: 'you@example.com', url: 'mailto:you@example.com' }, ... ],
  SUMMARY: '...',
  EXPERIENCE: [
    { title: '...', company: '...', place: '...', when: '2024 – Present', points: ['...', '...'] },
    ...
  ],
  EDUCATION: [ ... ],
  SKILLS: ['Figma', ...],
  LANGUAGES: [ { name: 'English', level: 'Fluent' }, ... ],
  EXTRA_TITLE: 'Certificates',
  EXTRA: ['...']
};
```

- **To make a PDF:** open your page, click **Save as PDF** (or press Ctrl+P / Cmd+P) and pick **Save as PDF**. The buttons and grey background are hidden in the PDF.
- **No date or web link on the PDF:** the template already hides them. If your browser still adds them, open **More settings** in the print window and untick **Headers and footers**.
- It is set up for A4 paper. For US Letter, change `size: A4` to `size: letter` in the CSS.
- Keep it to one page for the best PDF. Long resumes flow onto a second page without cutting a job in half.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free templates

- [Restaurant Menu with QR Code](https://github.com/ziadelhabashy/restaurant-menu-template) · [live demo](https://ziadelhabashy.github.io/restaurant-menu-template/)
- [Coming Soon Page with Countdown](https://github.com/ziadelhabashy/coming-soon-template) · [live demo](https://ziadelhabashy.github.io/coming-soon-template/)
- [Link in Bio Page](https://github.com/ziadelhabashy/link-in-bio-template) · [live demo](https://ziadelhabashy.github.io/link-in-bio-template/)

## Keywords

resume template, cv template, html resume, printable resume, resume to pdf, online cv, personal resume website, free html template
