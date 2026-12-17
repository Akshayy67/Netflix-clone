<div align="center">

# Netflix Landing Page Clone

**A static HTML and CSS recreation of the Netflix India sign-up landing page, built as a front-end practice project.**

[![Live demo](https://img.shields.io/badge/Live_demo-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://cosmic-puppy-5ead6b.netlify.app/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)

**[View it live](https://cosmic-puppy-5ead6b.netlify.app/)**

</div>

---

## What it does

- **Hero section** over a full-width background image, with the logo, a Hindi/English language selector, a Sign in button, the "from ₹149" headline, and an email field with a **Get Started** button.
- **Four feature rows** that alternate image and text: Enjoy on your TV, Download your shows to watch offline, Watch everywhere, and Create profiles for kids.
- **FAQ section** with six questions.
- **Footer** with four columns of links and a second language selector.

> This is a static page: the email form doesn't submit, the FAQ items don't expand, and the layout uses fixed pixel widths, so it's built for desktop screens.

## Built with

- **HTML5** and **CSS3**: flexbox throughout, and a background image positioned absolutely behind the hero
- **Google Fonts**: Roboto (Poppins is loaded too, but the stylesheet's later `font-family` rule makes Roboto the one that renders)
- Hosted on **Netlify**

## Run it locally

There's no build step or dependency to install.

```bash
git clone https://github.com/Akshayy67/Netflix-clone.git
cd Netflix-clone
```

Then open `index.html` in a browser.

## How it works

- **`index.html`** contains the hero (`.main`, with `.bgimg` behind it), the feature rows (`.main2`), the FAQ list (`.faq`) and the footer (`.fotter`).
- **`style.css`** lays out each row with flexbox and places the background image at `z-index: -1` under the hero content.
- **`images/`** holds the background, logos and device images used in the feature rows.

---

<sub>Built for learning only. Not affiliated with or endorsed by Netflix.</sub>
