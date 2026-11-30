# Code Refactor

The goal of this challenge is to refactor HTML and CSS for the marketing website of Horiseon Social Solution Services, Inc. The page looks the same as before, but the code underneath is cleaner, easier to maintain and more accessible.

This is the HTML, CSS and Git Challenge from a coding boot camp.

## Live Demo

[View the deployed page](https://jveyhl.github.io/code_refactor/)

## Screenshot

![The refactored Horiseon website, with a navigation bar for Search Engine Optimization, Online Reputation Management and Social Media Marketing over a photo of four people meeting at a table](assets/images/screenshot.png)

## What Changed

| Area | Before (starter code) | After (refactored) |
|---|---|---|
| Page title | `website` | `Horiseon Marketing` |
| Header | `<div class="header">` | `<header class="header">` |
| Navigation links | wrapped in a plain `<div>` | wrapped in `<nav>` |
| Hero banner | `<div class="hero">` | still a `<div>`: it is a decorative CSS background image, so it needs no `alt` text or special element |
| Main content | `<div class="content">` | `<main class="content">` |
| Each service (3) | `<div>` with its own class, such as `search-engine-optimization` | `<section class="content-item">` |
| Benefits sidebar | `<div class="benefits">` with three differently named `<div>`s | `<aside class="benefits">` with three `<section class="benefit">` elements |
| Footer | `<div class="footer">` with an `<h2>` heading | `<footer class="footer">` with an `<h4>` heading, and the CSS selector updated to match |
| Image descriptions | none of the 6 images had `alt` text | all 6 `<img>` elements have `alt` text |
| Navigation anchor | the first link, `#search-engine-optimization`, pointed to an `id` that did not exist | the section now has that `id`, so the link scrolls to it |
| Invalid markup | one image was closed with a stray `</img>` tag | removed |
| CSS | 200 lines, with 18 nearly identical rules | about a quarter shorter, with 6 shared rules |

## Before and After

The examples below come from the repository's history. To see the full original files, open the [starter code commit](https://github.com/jveyhl/code_refactor/tree/f24166b618761b050c306c7bd603a280b4f1ac97), or compare all the changes with [the diff against the current version](https://github.com/jveyhl/code_refactor/compare/f24166b618761b050c306c7bd603a280b4f1ac97...main). Long paragraphs are shortened with `...`, and spacing is tidied in the examples.

### Header and navigation

**Before:** generic `div` containers.

```html
<div class="header">
    <h1>Hori<span class="seo">seo</span>n</h1>
    <div>
        <ul>
            <li>
                <a href="#search-engine-optimization">Search Engine Optimization</a>
            </li>
            ...
        </ul>
    </div>
</div>
```

**After:** `header` and `nav` describe what each part is.

```html
<header class="header">
    <h1>Hori<span class="seo">seo</span>n</h1>
    <nav>
        <ul>
            <li>
                <a href="#search-engine-optimization">Search Engine Optimization</a>
            </li>
            ...
        </ul>
    </nav>
</header>
```

### A service section

**Before:** a `div` with a class name unique to that service, no `id` for the navigation link to reach, and an image with no `alt` text.

```html
<div class="search-engine-optimization">
    <img src="./assets/images/search-engine-optimization.jpg" class="float-left" />
    <h2>Search Engine Optimization</h2>
    <p>
        The dominance of mobile internet use means that users are searching ...
    </p>
</div>
```

**After:** a `section` with an `id` for the link and a shared class, and the image is described.

```html
<section id="search-engine-optimization" class="content-item">
    <img src="./assets/images/search-engine-optimization.jpg" class="float-left" alt="desk with laptop, notebook, coffee and pens on it" />
    <h2>Search Engine Optimization</h2>
    <p>
        The dominance of mobile internet use means that users are searching ...
    </p>
</section>
```

### Benefits sidebar

**Before:** three `div`s with three different class names, and a stray `</img>` closing tag on the last image.

```html
<div class="benefits">
    <div class="benefit-lead">
        <h3>Lead Generation</h3>
        <img src="./assets/images/lead-generation.png" />
        <p>
            Inbound strategies for lead generation require less work ...
        </p>
    </div>
    <div class="benefit-brand">
        ...
    </div>
    <div class="benefit-cost">
        ...
        <img src="./assets/images/cost-management.png"></img>
        ...
    </div>
</div>
```

**After:** an `aside` holding three `section`s that share one class, with descriptive `alt` text.

```html
<aside class="benefits">
    <section class="benefit">
        <h3>Lead Generation</h3>
        <img src="./assets/images/lead-generation.png" alt="a gear being funneled into money" />
        <p>
            Inbound strategies for lead generation require less work ...
        </p>
    </section>
    <section class="benefit">
        ...
    </section>
    <section class="benefit">
        ...
    </section>
</aside>
```

### Footer

**Before:** a `div` with an `h2` heading, sized in the CSS.

```html
<div class="footer">
    <h2>Made with ❤️ by Horiseon</h2>
    <p>
        &copy; 2019 Horiseon Social Solution Services, Inc.
    </p>
</div>
```

```css
.footer h2 {
    font-size: 20px;
}
```

**After:** a `footer` element, and a lower heading level so the headings run `h1`, `h2`, `h3`, `h4` in order. The CSS selector was updated to match, so the heading keeps its original size.

```html
<footer class="footer">
    <h4>Made with ❤️ by Horiseon</h4>
    <p>
        &copy; 2019 Horiseon Social Solution Services, Inc.
    </p>
</footer>
```

```css
/* The footer heading is an h4 so the page's heading levels stay in order
   (h1, h2, h3, h4). The browser's default h4 size is 16px, the same as the
   paragraph text, so the size is set here to keep the heading larger. */
.footer h4 {
    font-size: 20px;
}
```

### CSS: removing repeated rules

**Before:** every service and every benefit had its own copy of the same styles, nine rules for each group. Three of the service rules looked like this, identical apart from the name:

```css
.search-engine-optimization {
    margin-bottom: 20px;
    padding: 50px;
    height: 300px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    background-color: #0072bb;
    color: #ffffff;
}

.online-reputation-management {
    /* the same declarations again */
}

.social-media-marketing {
    /* the same declarations again */
}
```

The same pattern repeated for each service's `img` and `h2`, and for `.benefit-lead`, `.benefit-brand` and `.benefit-cost` with their `h3` and `img`.

**After:** one rule for each shared style.

```css
.content-item {
    margin-bottom: 20px;
    padding: 50px;
    height: 300px;
    font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    background-color: #0072bb;
    color: #ffffff;
}

.content-item img { max-height: 200px; }
.content-item h2 { margin-bottom: 20px; font-size: 36px; }

.benefit { margin-bottom: 32px; color: #ffffff; }
.benefit h3 { margin-bottom: 10px; text-align: center; }
.benefit img { display: block; margin: 10px auto; max-width: 150px; }
```

The selector for the navigation also changed from `.header div` to `.header nav` to match the new markup.

## Accessibility Decisions

- **Heading levels and sizes are separate.** The footer heading is an `h4` because that keeps the page's heading order sequential, which helps screen reader users move through the page. Its size is set in CSS, so changing the heading level did not change how it looks.
- **The hero image is decorative.** The photo of people at a table adds atmosphere but no information, since the page's text says everything a visitor needs. It is a CSS background on a plain `<div>`, which screen readers skip. Giving it `alt` text would only add noise. The six content images next to the headings do have descriptive `alt` text.

## How to View It

Open the [live demo](https://jveyhl.github.io/code_refactor/), or clone the repository and open `index.html` in a browser. No installation is needed.

To see the refactor in the browser, open your browser's DevTools (Command+Option+I on a Mac, Control+Shift+I on Windows) and look at the Elements panel. You will see the semantic elements, the heading order and the image descriptions.

## Built With

- HTML5
- CSS3

## Project Structure

```
code_refactor/
├── assets/
│   ├── css/style.css
│   └── images/          Page images and the screenshot used in this README
└── index.html
```

The starter code kept its files inside a `Develop` folder. They now sit in the top folder.

## Credits

Starter code provided by Xander Rapstine (Xandromus).
