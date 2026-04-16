# 🌐 HTML & CSS — Learning Repository

![HTML5](https://img.shields.io/badge/HTML-5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS-3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

> A comprehensive hands-on collection of HTML and CSS exercises covering everything from basic document structure and semantic tags to advanced CSS layout techniques, animations, and visual effects.

---

## 📁 Folder Structure

```
HTML-CSS/
│
├── html/                          # Core HTML concepts
│   ├── heading.html               # Heading tags h1–h6
│   ├── paragraph.html             # Paragraph & text blocks
│   ├── text formatting 1.html     # Bold, italic, underline, etc.
│   ├── text formatting 2.html     # Extended text formatting
│   ├── text style.html            # Inline text styling
│   ├── list tag.html              # Ordered & unordered lists
│   ├── table.html                 # HTML tables
│   ├── image.html                 # Embedding images
│   ├── link tag.html              # Hyperlinks & anchor tags
│   ├── form tag 1.html            # Basic HTML forms
│   ├── form tag 2.html            # Advanced form inputs
│   ├── iframe.html                # Embedding external pages
│   ├── audio.html                 # HTML5 audio element
│   ├── video.html                 # HTML5 video element
│   ├── address&abbr.html          # Semantic: address & abbreviation
│   ├── quotation.html             # blockquote, q, cite tags
│   ├── sub&sup.html               # Subscript & superscript
│   ├── bdo tag.html               # Bi-directional override
│   ├── marquee tag.html           # Scrolling text (marquee)
│   ├── commenting.html            # HTML comments best practices
│   └── Audio/
│       └── Desi kalakar.mp3       # Sample audio asset
│
└── css/                           # CSS styling & layout
    ├── index.html / indeex.css    # Main CSS demo
    ├── border.html / .css         # Border properties
    ├── padding.html / .css        # Padding & box model
    ├── width&overflow.html / .css # Width, overflow handling
    ├── font.html / .css           # Font family, size, weight
    ├── text style.html / .css     # Text alignment, decoration
    ├── color gradient.html / .css # Linear & radial gradients
    ├── css bg.html / .css         # Background images & colors
    ├── opacity.html / .css        # Opacity & transparency
    ├── list.html / .css           # Styling lists
    ├── table.html / .css          # Styling HTML tables
    ├── display.html / .css        # Block, inline, flex display
    ├── div .html / .css           # Div containers & layout
    ├── float.html / .css          # Float & clear
    ├── position.html / .css       # Static, relative, absolute, fixed
    ├── outline.html / .css        # Outline vs border
    ├── shadow.html / .css         # Box-shadow & text-shadow
    ├── transform.html / .css      # 2D/3D transforms
    ├── transition.html / .css     # CSS transitions & easing
    ├── pseudo class elements.html # :hover, :focus, ::before, ::after
    ├── icons.html / .css          # Icon fonts / icon usage
    └── sprite img.html / .css     # CSS image sprites
```

---

## 🧠 Topics Covered

### 🔷 HTML

| Category | Topics |
|---|---|
| **Document Structure** | Headings, paragraphs, comments, semantic tags |
| **Text Formatting** | Bold, italic, underline, sub, sup, BDO |
| **Lists** | `<ul>`, `<ol>`, `<li>`, `<dl>` |
| **Tables** | Rows, columns, headers, colspan/rowspan |
| **Forms** | Input types, labels, buttons, select, textarea |
| **Media** | Images, audio, video, iframe, marquee |
| **Links** | Internal, external, anchor links |
| **Semantic Tags** | `<address>`, `<abbr>`, `<blockquote>`, `<cite>` |

### 🔷 CSS

| Category | Topics |
|---|---|
| **Box Model** | Margin, padding, border, width, overflow |
| **Typography** | Font family/size/weight, text alignment, decoration |
| **Colors & Backgrounds** | Solid colors, gradients, background images, opacity |
| **Layout** | Display (block/inline/flex), float, positioning |
| **Visual Effects** | Box-shadow, text-shadow, outline |
| **Transforms** | `translate()`, `rotate()`, `scale()`, `skew()` |
| **Transitions** | `transition`, `ease`, `duration`, hover effects |
| **Pseudo-classes** | `:hover`, `:focus`, `:nth-child`, `::before`, `::after` |
| **Advanced** | CSS image sprites, icon fonts, overflow handling |

---

## ⚙️ Prerequisites

- Any modern web browser — Chrome, Firefox, Edge, Safari
- Optional: [VS Code](https://code.visualstudio.com/) with the **Live Server** extension for real-time preview

---

## 🚀 Getting Started

### 1. Clone or download the repository

```bash
git clone https://github.com/your-username/html-css.git
cd HTML-CSS
```

### 2. Open any file in a browser

Simply double-click any `.html` file, or use VS Code's Live Server:

```
Right-click the .html file → "Open with Live Server"
```

### 3. Explore paired files

Each CSS topic has a matching `.html` and `.css` file — open the HTML file in the browser and edit the CSS to see changes live.

---

## 💡 Example — CSS Transition on Hover

```html
<!-- transition.html -->
<div class="box">Hover over me</div>
```

```css
/* transition.css */
.box {
    width: 150px;
    height: 150px;
    background-color: steelblue;
    transition: background-color 0.4s ease, transform 0.4s ease;
}

.box:hover {
    background-color: tomato;
    transform: scale(1.1);
}
```

---

## 📌 Notes

- Each `.html` file is linked to its own `.css` file for isolated, topic-specific learning.
- Media assets (`Video.mp4`, `.mp3`) are included to demonstrate HTML5 media embedding.
- CSS sprite technique is demonstrated with actual image assets.
- Recommended learning order: **HTML basics → Text/Lists/Tables/Forms → CSS Box Model → Layout → Effects → Animations**

---

## 👨‍💻 Author

**Ashik** — BSc in Computer Science & Engineering  
*Building the web, one tag at a time.*

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

