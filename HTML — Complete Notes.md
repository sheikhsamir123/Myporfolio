# HTML — Complete Notes and Practical Reference

**Subject:** HyperText Markup Language  
**Purpose:** Understanding, writing, and structuring web pages independently  
**Standard:** Modern HTML (HTML Living Standard)

---

## Color key and roadmap

Use the colored chapter banners to spot topic changes quickly. The tables throughout these notes summarize element roles, attributes, and common decisions.

| Color | Part | Focus |
|---|---|---|
| <span style="color:#1D4ED8">🟦 Blue</span> | 1 — Foundation | HTML basics and syntax |
| <span style="color:#4338CA">🟪 Indigo</span> | 2 — Document structure | The HTML document and its core regions |
| <span style="color:#047857">🟩 Green</span> | 3 — Element categories | Element types and display behavior |
| <span style="color:#0E7490">🟦 Teal</span> | 4 — Element reference | Common HTML elements and their uses |
| <span style="color:#B45309">🟧 Amber</span> | 5 — Attributes | Element configuration and metadata |
| <span style="color:#7E22CE">🟣 Purple</span> | 6 — Nesting rules | Parent-child relationships and content models |
| <span style="color:#BE185D">🟥 Pink</span> | 7 — Browser interpretation | Hierarchy, parsing, and semantics |
| <span style="color:#15803D">🟩 Green</span> | 8 — Writing principles | Rules of thumb for authoring HTML |
| <span style="color:#A16207">🟨 Gold</span> | 9 — Page building | Combining elements into real pages |
| <span style="color:#C2410C">🟠 Orange</span> | 10 — Further knowledge | Useful details and frequently overlooked concepts |
| <span style="color:#BE123C">🟥 Rose</span> | 11 — Common mistakes | Misconceptions and errors to avoid |
| <span style="color:#475569">⬛ Slate</span> | 12 — Quick reference | Choosing elements and planning page structures |
| <span style="color:#0369A1">🟦 Sky</span> | 13 — Checklist | Before, during, and after writing |
| <span style="color:#6D28D9">🟪 Violet</span> | 14 — Mental model | A repeatable way to reason about HTML |

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #2563EB; background-color:#EFF6FF; color:#1D4ED8;">🟦 PART 1 — FOUNDATION: UNDERSTANDING HTML</span>

## 1. What is HTML?

HTML stands for **HyperText Markup Language**.

It is the standard markup language used to describe the structure and meaning of content on web pages.

Break down the name:

- **HyperText:** Text that can contain links to other documents or resources.
- **Markup:** A system of annotations that identifies different parts and purposes of content.
- **Language:** A defined set of syntax rules and elements understood by browsers.

HTML is NOT a programming language in the traditional sense. It does not independently provide general-purpose logic, loops, conditions, or computation.

It describes what content exists and what that content represents.

### What does HTML actually do?

Suppose you want to create a webpage containing:

- A heading
- A paragraph
- An image
- Navigation links
- A form

HTML identifies and structures these components.

CSS controls their appearance and layout.

JavaScript provides dynamic behavior and interaction.

| Technology | Main responsibility |
|---|---|
| HTML | Structure and meaning |
| CSS | Appearance and layout |
| JavaScript | Behavior and logic |

**Important:** HTML is not responsible for making a website visually attractive. A browser has default rendering styles, but the primary purpose of HTML is to define the document structure.

## 2. What are tags, elements, and attributes?

These three terms are related but are NOT interchangeable.

### 2.1 Tags

A tag is a markup instruction written inside angle brackets (`< >`).

Examples:

```html
<h1>
</h1>

<p>
</p>

<img>
```

There are generally two types of tags:

**Opening tag:**

Identifies where an element begins.

```html
<p>
```

**Closing tag:**

Identifies where an element ends.

```html
</p>
```

The forward slash `/` indicates a closing tag.

### 2.2 Elements

An HTML element is the complete structural unit, consisting of its opening tag, content, and closing tag, where applicable.

Example:

```html
<p>This is a paragraph.</p>
```

Here:

- `<p>` = opening tag
- `This is a paragraph.` = content
- `</p>` = closing tag
- Everything together = paragraph element

An element can also contain other elements.

```html
<p>
    This is a paragraph with
    <strong>important text</strong>.
</p>
```

The `<strong>` element is nested inside the `<p>` element.

### 2.3 Attributes

Attributes provide additional information, configuration, or behavior to an element.

Example:

```html
<a href="https://example.com">Visit Website</a>
```

Here:

- `<a>` = element's opening tag
- `href` = attribute name
- `"https://example.com"` = attribute value
- `Visit Website` = content

Attributes are generally written inside the opening tag.

### 2.4 Difference between tag, element, and attribute

| Term | Meaning |
|---|---|
| Tag | Markup notation such as `<p>` |
| Element | Complete HTML structural unit |
| Attribute | Additional property or configuration of an element |
| Content | Text or nested elements inside an element |

**Common misconception:** An HTML element and its tag are not the same thing. A tag is the notation used to create an element.

## 3. Basic HTML syntax

General syntax:

```html
<tagname attribute="value">
    Content
</tagname>
```

Example:

```html
<h1 class="main-heading">
    My Portfolio
</h1>
```

Rules:

1. Element names are written inside angle brackets.
2. Most elements have opening and closing tags.
3. Attributes are written in the opening tag.
4. Attribute values should generally be enclosed in quotation marks.
5. Elements must be properly nested.
6. HTML is generally case-insensitive for standard tag names, but lowercase is the recommended convention.
7. Attribute names are generally case-insensitive in HTML, but lowercase is conventional.
8. Text content can be case-sensitive.
9. Spaces and indentation improve readability but do not usually change the document's structure.
10. The browser interprets HTML according to defined parsing rules, not simply according to indentation.

### 3.1 Correct nesting

```html
<p>
    This is <strong>important</strong> text.
</p>
```

### 3.2 Incorrect nesting

```html
<p>
    This is <strong>important text.
</p>
</strong>
```

Why is it incorrect?

The `<strong>` element begins inside `<p>`, but it is not closed before the paragraph ends.

The browser may attempt to repair malformed HTML, but browser error recovery should never be treated as correct coding practice.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #4F46E5; background-color:#EEF2FF; color:#4338CA;">🟪 PART 2 — HTML DOCUMENT STRUCTURE</span>

## 4. Basic HTML document

Every ordinary HTML page follows a standard document structure.

```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>My Portfolio</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <h1>Welcome to My Portfolio</h1>

    <p>This is my first webpage.</p>

</body>

</html>
```

Let's understand every component.

### 4.1 `<!DOCTYPE html>`

Purpose: Declares that the document uses modern HTML.

```html
<!DOCTYPE html>
```

It is not an HTML element or an ordinary tag.

Why is it needed?

Historically, browsers had different rendering modes. The modern doctype tells browsers to use standards mode rather than quirks mode.

It must appear at the beginning of the document.

### 4.2 `<html>`

Purpose: Root element of the HTML document.

```html
<html lang="en">

</html>
```

Every other HTML element belongs inside it.

`lang="en"` identifies the primary language of the document as English.

Other examples:

```html
<html lang="ne">
<html lang="en-US">
<html lang="en-GB">
```

Why is `lang` important?

- Helps screen readers pronounce content correctly.
- Helps browsers and search engines identify the document language.
- Supports language-specific text processing.

### 4.3 `<head>`

Purpose: Contains document metadata and resource references.

```html
<head>

    <title>My Website</title>

    <meta charset="UTF-8">

</head>
```

It generally contains information about the document rather than the visible main content.

Common children:

- `<title>`
- `<meta>`
- `<link>`
- `<style>`
- `<script>`
- `<base>`

### 4.4 `<title>`

Purpose: Defines the document title.

```html
<title>My Portfolio</title>
```

It normally appears in:

- Browser tabs
- Browser window titles
- Bookmarks
- Search engine results, where applicable

Important: `<title>` belongs inside `<head>`, not `<body>`.

### 4.5 `<meta>`

Purpose: Provides metadata about the document.

Example:

```html
<meta charset="UTF-8">
```

This specifies the document's character encoding.

Another example:

```html
<meta name="description"
      content="My personal portfolio website">
```

This provides a description of the webpage.

### 4.6 `<link>`

Purpose: Establishes a relationship between the HTML document and an external resource.

Most common use: Connecting CSS.

```html
<link rel="stylesheet" href="style.css">
```

Other use:

```html
<link rel="icon" href="favicon.ico">
```

### 4.7 `<body>`

Purpose: Contains the document's visible page content and interactive elements.

```html
<body>

    <h1>Hello</h1>

    <p>Welcome to my website.</p>

</body>
```

Examples of body content:

- Headings
- Paragraphs
- Images
- Links
- Navigation
- Forms
- Tables
- Videos
- Sections
- Articles

**Document hierarchy:**

```text
DOCTYPE
   |
   HTML
   |
   |---- HEAD
   |      |
   |      |---- TITLE
   |      |---- META
   |      |---- LINK
   |      |---- STYLE
   |
   |---- BODY
          |
          |---- HEADER
          |---- NAV
          |---- MAIN
          |---- SECTION
          |---- FOOTER
```

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #059669; background-color:#ECFDF5; color:#047857;">🟩 PART 3 — ELEMENTS AND THEIR CATEGORIES</span>

## 5. Types of HTML elements

HTML elements can be classified according to their structure and their purpose.

There are several classifications. Do not confuse one classification with another.

### 5.1 Container elements (normal elements)

These elements generally have opening and closing tags and can contain content.

Example:

```html
<div>
    <p>Hello World</p>
</div>
```

Other examples:

```html
<section></section>
<article></article>
<header></header>
<footer></footer>
<p></p>
<h1></h1>
```

### 5.2 Void elements

Void elements cannot contain child elements or text content.

They do not have closing tags.

Examples:

```html
<img src="photo.jpg" alt="My photo">

<br>

<hr>

<input type="text">

<meta charset="UTF-8">
```

The standard void elements are:

| Element | Main purpose |
|---|---|
| `<area>` | Defines a clickable area in an image map |
| `<base>` | Sets the base URL for relative URLs |
| `<br>` | Creates a line break |
| `<col>` | Defines table column properties |
| `<embed>` | Embeds external content |
| `<hr>` | Thematic break |
| `<img>` | Embeds an image |
| `<input>` | Creates an input control |
| `<link>` | Links an external resource |
| `<meta>` | Defines metadata |
| `<source>` | Specifies media resources |
| `<track>` | Provides timed text tracks for media |
| `<wbr>` | Suggests a possible line-breaking position |

**Important:** Do not write:

```html
<img src="photo.jpg"></img>
```

Correct:

```html
<img src="photo.jpg" alt="A landscape">
```

The following is also accepted by HTML parsers:

```html
<img src="photo.jpg" alt="A landscape" />
```

However, the slash is unnecessary in HTML. It does not turn the element into an XML-style self-closing element.

### 5.3 Block-level and inline elements

This is an important traditional distinction concerning default browser layout.

**Block-level behavior:**

An element generally begins on a new line and occupies the available width of its containing block by default.

Examples:

- `<div>`
- `<p>`
- `<h1>` to `<h6>`
- `<section>`
- `<article>`
- `<header>`
- `<footer>`
- `<ul>`
- `<ol>`
- `<form>`

Example:

```html
<h1>Heading</h1>
<p>First paragraph</p>
<p>Second paragraph</p>
```

These normally appear on separate lines.

**Inline behavior:**

An element generally flows within the surrounding line of text and occupies only the space required by its content.

Examples:

- `<a>`
- `<span>`
- `<strong>`
- `<em>`
- `<b>`
- `<i>`
- `<small>`
- `<code>`
- `<sub>`
- `<sup>`

Example:

```html
<p>
    Learn <strong>HTML</strong> and
    <a href="https://developer.mozilla.org/">CSS resources</a>.
</p>
```

Both inline elements remain within the paragraph's text flow.

**Important modern distinction:**

Block and inline are primarily CSS display behaviors, not the fundamental content-model categories of HTML.

CSS can change an element's display:

```css
span {
    display: block;
}

div {
    display: inline;
}
```

Changing display does not change the element's HTML semantics or its permitted children.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #0891B2; background-color:#ECFEFF; color:#0E7490;">🟦 PART 4 — COMPLETE HTML ELEMENT REFERENCE</span>

## 6. Document and metadata elements

| Element | Primary purpose | Secondary uses / important points |
|---|---|---|
| `<html>` | Root of the document | Sets document language |
| `<head>` | Holds metadata | Connects stylesheets and scripts |
| `<body>` | Holds page content | Main visible and interactive document area |
| `<title>` | Defines page title | Browser tabs and bookmarks |
| `<meta>` | Provides metadata | Encoding, viewport, description |
| `<link>` | Connects external resources | CSS, icons, resource hints |
| `<style>` | Contains internal CSS | Page-specific styling |
| `<base>` | Defines base URL | Controls relative URL resolution |
| `<script>` | Adds JavaScript | Application logic and interaction |
| `<noscript>` | Fallback when scripting is unavailable | Alternative content |

Examples:

```html
<head>
    <title>Student Portfolio</title>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <link rel="stylesheet" href="style.css">

    <script src="script.js" defer></script>
</head>
```

## 7. Structural and semantic elements

These elements organize the major parts of a webpage.

### 7.1 `<header>`

Purpose: Represents introductory content for a page or section.

Typical uses:

- Website logo
- Website title
- Navigation
- Search bar
- Introductory information

```html
<header>
    <h1>My Portfolio</h1>

    <nav>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
    </nav>
</header>
```

Secondary use: A separate `<header>` can belong to an `<article>` or `<section>`.

It does not mean that the element must always be at the top of the page.

### 7.2 `<nav>`

Purpose: Represents a major navigation section.

```html
<nav>
    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>
```

Secondary uses:

- Main website menu
- Table of contents
- Pagination
- Navigation between major sections

Do not use `<nav>` for every group of links. It is intended for significant navigation blocks.

### 7.3 `<main>`

Purpose: Represents the dominant content of the document.

```html
<main>
    <h1>Welcome</h1>
    <p>This is the main content.</p>
</main>
```

Important rules:

- Normally only one visible `<main>` per document.
- It should not be nested inside `<header>`, `<footer>`, `<article>`, `<aside>`, or `<nav>`.
- It excludes content repeated across pages, such as common navigation and site footers.

### 7.4 `<section>`

Purpose: Represents a thematic section of a document.

```html
<section id="about">
    <h2>About Me</h2>
    <p>I am a computer engineering student.</p>
</section>
```

Secondary uses:

- Skills section
- Education section
- Contact section
- Product information section

Important: A section should generally have a heading.

Use `<section>` when the content forms a meaningful thematic grouping, not merely because you want a container for CSS.

### 7.5 `<article>`

Purpose: Represents self-contained, independently reusable content.

```html
<article>
    <h2>My First Project</h2>
    <p>A description of the project.</p>
</article>
```

Common uses:

- Blog posts
- News articles
- Forum posts
- Product cards
- Comments
- Independent project descriptions

Difference between `<article>` and `<section>`:

- `<article>` represents independently distributable content.
- `<section>` represents a thematic part of a larger document.

### 7.6 `<aside>`

Purpose: Represents content indirectly related to the surrounding content.

```html
<aside>
    <h3>Related Information</h3>
    <p>Additional resources about HTML.</p>
</aside>
```

Secondary uses:

- Sidebar
- Related articles
- Additional notes
- Advertisements
- Supplementary information

### 7.7 `<footer>`

Purpose: Represents footer information for its nearest sectioning ancestor or the page.

```html
<footer>
    <p>Copyright © 2026 My Portfolio</p>
</footer>
```

Secondary uses:

- Author information
- Contact information
- Copyright
- Related links
- Social media links

A footer is not restricted to the bottom of the entire document. An article can have its own footer.

### 7.8 `<address>`

Purpose: Represents contact information for the nearest article or document.

```html
<address>
    Contact: example@email.com
</address>
```

Do not use it simply to mark every geographical address or arbitrary text.

### 7.9 `<h1>` to `<h6>`

Purpose: Represent six levels of headings.

```html
<h1>My Portfolio</h1>

<h2>About Me</h2>

<h3>Education</h3>

<h4>Academic Background</h4>
```

Hierarchy:

- `<h1>` = highest heading level
- `<h2>` = subsection
- `<h3>` = subsection within `<h2>`
- `<h4>` = subsection within `<h3>`
- `<h5>` = subsection within `<h4>`
- `<h6>` = lowest heading level

Important:

Do not choose headings solely because of their visual size. Use them according to document structure.

CSS controls their appearance.

### 7.10 `<hgroup>`

Purpose: Groups a heading with associated secondary text, such as a subtitle or tagline.

```html
<hgroup>
    <h1>My Portfolio</h1>
    <p>Computer Engineering Student</p>
</hgroup>
```

Use it when the heading and its associated subtitle form one heading group.

---

## 8. Text content elements

| Element | Primary purpose | Secondary purpose |
|---|---|---|
| `<p>` | Paragraph | Groups related text content |
| `<div>` | Generic container | CSS layout and grouping |
| `<hr>` | Thematic break | Separates topics or scenes |
| `<br>` | Line break | Addresses and poetry |
| `<pre>` | Preserves whitespace | Code and formatted text |
| `<blockquote>` | Extended quotation | Quoted passages |
| `<ol>` | Ordered list | Numbered procedures |
| `<ul>` | Unordered list | Bullet-point lists |
| `<li>` | List item | Menu or list entries |
| `<dl>` | Description list | Glossaries and key-value information |
| `<dt>` | Description term | Term or name |
| `<dd>` | Description details | Definition or value |
| `<figure>` | Self-contained illustrative content | Images, diagrams, code examples |
| `<figcaption>` | Figure caption | Explains or labels a figure |
| `<menu>` | Unordered list of commands/items | Similar to `<ul>` |

### 8.1 `<div>`

One of the most frequently used elements.

Purpose: Generic container for grouping content.

```html
<div class="card">
    <h2>Project One</h2>
    <p>A description of my project.</p>
</div>
```

Secondary uses:

- Grouping elements
- CSS layout
- Creating cards
- Flexbox containers
- Grid containers
- Wrapping multiple elements

A `<div>` has no specific semantic meaning.

Use semantic elements when they describe the content more accurately.

### 8.2 `<span>`

Purpose: Generic inline container.

```html
<p>
    My name is <span class="highlight">Student</span>.
</p>
```

Secondary uses:

- Highlighting particular words
- Applying CSS to part of a sentence
- JavaScript targeting
- Inline grouping

Difference:

| `<div>` | `<span>` |
|---|---|
| Generic flow container | Generic phrasing container |
| Commonly block-displayed | Commonly inline-displayed |
| Groups larger structures | Groups parts of text |

### 8.3 `<p>`

Purpose: Represents a paragraph.

```html
<p>HTML provides the structure of a webpage.</p>
```

Important restriction: A paragraph cannot contain arbitrary block-level structures.

Incorrect:

```html
<p>
    Introduction
    <div>More content</div>
</p>
```

Correct:

```html
<p>Introduction</p>

<div>More content</div>
```

A browser may automatically close a paragraph when it encounters certain block elements. This can create unexpected DOM structures.

### 8.4 `<br>`

Purpose: Creates a line break within text.

```html
<p>
    Kathmandu<br>
    Nepal
</p>
```

Do not use repeated `<br>` elements to create page spacing. Use CSS margins and padding.

### 8.5 `<hr>`

Purpose: Represents a thematic break.

```html
<h2>Education</h2>
<p>My academic background.</p>

<hr>

<h2>Projects</h2>
<p>My technical projects.</p>
```

It is not simply a decorative horizontal line, even though browsers commonly render it that way.

### 8.6 Lists

**Unordered list:**

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

**Ordered list:**

```html
<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ol>
```

**Nested list:**

```html
<ul>
    <li>Programming
        <ul>
            <li>Python</li>
            <li>Java</li>
        </ul>
    </li>

    <li>Web Development</li>
</ul>
```

The `<li>` element belongs inside `<ul>`, `<ol>`, or `<menu>`.

### 8.7 Description list

Used when a term is associated with a description or value.

```html
<dl>

    <dt>HTML</dt>
    <dd>Markup language for webpage structure.</dd>

    <dt>CSS</dt>
    <dd>Stylesheet language for webpage presentation.</dd>

</dl>
```

This is useful for glossaries, specifications, and metadata.

### 8.8 `<figure>` and `<figcaption>`

```html
<figure>

    <img src="project.jpg"
         alt="Screenshot of my project">

    <figcaption>
        My first web development project.
    </figcaption>

</figure>
```

A figure is self-contained content that can be referenced as one unit.

The caption is optional, but when used, `<figcaption>` must be a child of `<figure>`.

---

## 9. Inline text semantic elements

These elements are especially important because they communicate the meaning or purpose of particular text.

| Element | Primary purpose | Secondary use |
|---|---|---|
| `<strong>` | Strong importance | Important warnings |
| `<em>` | Stress emphasis | Emphasizing words |
| `<b>` | Draws attention without extra importance | Keywords |
| `<i>` | Text in an alternate voice or mood | Technical terms, foreign phrases |
| `<u>` | Non-textual annotation | Annotated text |
| `<mark>` | Highlighted/relevant text | Search results |
| `<small>` | Side comments or fine print | Copyright information |
| `<del>` | Deleted text | Revised content |
| `<ins>` | Inserted text | Document changes |
| `<s>` | No longer accurate or relevant text | Old prices |
| `<sub>` | Subscript | Chemical formulas |
| `<sup>` | Superscript | Mathematical powers |
| `<code>` | Computer code | Inline programming terms |
| `<pre>` | Preformatted text | Code blocks |
| `<kbd>` | User input | Keyboard shortcuts |
| `<samp>` | Program output | Terminal output |
| `<var>` | Variable | Mathematical or programming variables |
| `<abbr>` | Abbreviation | Acronyms |
| `<cite>` | Title of a creative work | Book or article titles |
| `<q>` | Short inline quotation | Quoted phrases |
| `<dfn>` | Defining instance of a term | Technical definitions |
| `<time>` | Machine-readable date/time | Event dates |
| `<data>` | Machine-readable value | Product identifiers |
| `<bdi>` | Isolates bidirectional text | Mixed-language content |
| `<bdo>` | Overrides text direction | Special text direction |
| `<wbr>` | Optional word-break opportunity | Long unbroken strings |

### Important differences

**`<strong>` vs `<b>`**

```html
<strong>Warning: Important information.</strong>

<b>HTML</b> is a markup language.
```

- `<strong>` communicates importance.
- `<b>` draws attention without communicating the same importance.

**`<em>` vs `<i>`**

```html
<p>You <em>must</em> understand this.</p>

<p>The term <i>et al.</i> is used in academic writing.</p>
```

- `<em>` indicates stress emphasis.
- `<i>` indicates an alternate voice, mood, or classification of text.

**`<del>` vs `<s>`**

```html
<p>Price: <del>Rs. 2000</del> Rs. 1500</p>

<p><s>Registration is open.</s></p>
```

- `<del>` represents deleted content.
- `<s>` represents content that is no longer accurate or relevant.

**`<sub>` and `<sup>`**

```html
<p>H<sub>2</sub>O</p>

<p>x<sup>2</sup></p>
```

**`<code>`, `<pre>`, and `<kbd>`**

```html
<p>Use <code>print()</code> in Python.</p>

<pre>
for i in range(5):
    print(i)
</pre>

<p>Press <kbd>Ctrl</kbd> + <kbd>S</kbd>.</p>
```

These elements describe different types of text, not merely different fonts.

---

## 10. Links and navigation

### 10.1 `<a>` — Anchor element

Purpose: Creates hyperlinks.

Syntax:

```html
<a href="URL">Link Text</a>
```

Examples:

**External link:**

```html
<a href="https://www.google.com">
    Google
</a>
```

**Internal page link:**

```html
<a href="about.html">About</a>
```

**Jump to a section:**

```html
<a href="#projects">View Projects</a>

<section id="projects">
    <h2>My Projects</h2>
</section>
```

**Email link:**

```html
<a href="mailto:example@email.com">
    Email Me
</a>
```

**Telephone link:**

```html
<a href="tel:+9779800000000">
    Call Me
</a>
```

**Open in a new tab:**

```html
<a href="https://example.com"
   target="_blank"
   rel="noopener">
    Open Website
</a>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `href` | Destination URL |
| `target` | Where to open the linked resource |
| `rel` | Relationship/security information |
| `download` | Suggests downloading the resource |
| `hreflang` | Language of linked resource |
| `type` | Hint about linked resource's media type |
| `title` | Advisory information |

Target values:

- `_self`: Current browsing context; default.
- `_blank`: Usually opens a new tab or window.
- `_parent`: Parent browsing context.
- `_top`: Top-level browsing context.

Important distinction:

`href` is what makes an anchor a link. An `<a>` without `href` does not behave as an ordinary hyperlink.

---

## 11. Image and multimedia elements

### 11.1 `<img>`

Purpose: Embeds an image.

Syntax:

```html
<img src="image.jpg" alt="Description">
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `src` | Image location |
| `alt` | Text alternative |
| `width` | Image width |
| `height` | Image height |
| `loading` | Loading strategy |
| `srcset` | Alternative image sources |
| `sizes` | Expected display size for responsive images |
| `usemap` | Associates an image with an image map |
| `ismap` | Indicates a server-side image map |

Example:

```html
<img src="profile.jpg"
     alt="My profile photograph"
     width="250"
     height="250"
     loading="lazy">
```

**Why is `alt` important?**

- Screen readers use it to communicate meaningful image information.
- It provides a text alternative if an image cannot be displayed.
- It helps users understand image content without seeing it.

For purely decorative images:

```html
<img src="decoration.png" alt="">
```

### 11.2 `<picture>`

Purpose: Provides alternative image resources depending on conditions such as viewport size or supported image format.

```html
<picture>

    <source
        media="(max-width: 600px)"
        srcset="mobile.jpg">

    <source
        type="image/webp"
        srcset="desktop.webp">

    <img src="desktop.jpg"
         alt="A landscape">

</picture>
```

Important: `<picture>` is not an image itself. The `<img>` element provides the actual displayed image and fallback.

### 11.3 `<source>`

Purpose: Supplies alternative media sources.

It can be used inside `<picture>`, `<audio>`, and `<video>`.

### 11.4 `<audio>`

Purpose: Embeds audio playback.

```html
<audio controls>
    <source src="music.mp3" type="audio/mpeg">
    Your browser does not support audio.
</audio>
```

Important attributes:

- `controls`
- `autoplay`
- `loop`
- `muted`
- `preload`
- `src`

### 11.5 `<video>`

Purpose: Embeds video playback.

```html
<video width="500"
       controls
       poster="thumbnail.jpg">

    <source src="video.mp4" type="video/mp4">

    Your browser does not support video.

</video>
```

Important attributes:

- `controls`
- `autoplay`
- `loop`
- `muted`
- `poster`
- `width`
- `height`
- `preload`
- `playsinline`

Autoplay may be restricted by browsers, especially when audio is enabled.

### 11.6 `<track>`

Purpose: Adds timed text tracks to audio/video.

```html
<video controls>
    <source src="lesson.mp4" type="video/mp4">

    <track src="subtitles.vtt"
           kind="subtitles"
           srclang="en"
           label="English">
</video>
```

Uses:

- Subtitles
- Captions
- Descriptions
- Chapters

---

## 12. Table elements

Tables represent tabular data, not general webpage layouts.

Basic structure:

```html
<table>

    <caption>Student Marks</caption>

    <thead>
        <tr>
            <th>Name</th>
            <th>Marks</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Ram</td>
            <td>85</td>
        </tr>

        <tr>
            <td>Hari</td>
            <td>90</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <th>Average</th>
            <td>87.5</td>
        </tr>
    </tfoot>

</table>
```

### Table elements

| Element | Purpose |
|---|---|
| `<table>` | Creates the table |
| `<caption>` | Table title |
| `<thead>` | Header rows |
| `<tbody>` | Main data rows |
| `<tfoot>` | Footer/summary rows |
| `<tr>` | Table row |
| `<th>` | Header cell |
| `<td>` | Data cell |
| `<colgroup>` | Groups table columns |
| `<col>` | Defines column properties |

### Understanding the hierarchy

```text
TABLE
  |
  |---- CAPTION
  |
  |---- THEAD
  |       |
  |       |---- TR
  |              |
  |              |---- TH
  |              |---- TH
  |
  |---- TBODY
  |       |
  |       |---- TR
  |              |
  |              |---- TD
  |              |---- TD
  |
  |---- TFOOT
          |
          |---- TR
                 |
                 |---- TH
                 |---- TD
```

### Important table attributes

| Attribute | Element | Purpose |
|---|---|---|
| `colspan` | `<td>`, `<th>` | Makes a cell span multiple columns |
| `rowspan` | `<td>`, `<th>` | Makes a cell span multiple rows |
| `scope` | `<th>` | Identifies header direction/group |
| `headers` | `<td>`, `<th>` | Associates cells with header cells |
| `span` | `<col>`, `<colgroup>` | Specifies the number of columns represented |

Example:

```html
<table border="1">

    <tr>
        <th>Name</th>
        <th colspan="2">Contact</th>
    </tr>

    <tr>
        <td>Ram</td>
        <td>Email</td>
        <td>Phone</td>
    </tr>

</table>
```

Note: The `border` attribute is obsolete for modern table styling. Use CSS borders instead.

---

## 13. Form elements

Forms collect information from users.

Basic example:

```html
<form action="/submit" method="post">

    <label for="username">Username:</label>

    <input type="text"
           id="username"
           name="username"
           required>

    <button type="submit">Submit</button>

</form>
```

### 13.1 `<form>`

Purpose: Groups controls that submit information.

Important attributes:

| Attribute | Purpose |
|---|---|
| `action` | URL receiving submitted data |
| `method` | HTTP method |
| `enctype` | Encoding used for form submission |
| `target` | Browsing context for response |
| `autocomplete` | Enables/disables autocomplete |
| `novalidate` | Disables built-in validation |
| `accept-charset` | Character encoding |

Common methods:

**GET**

```html
<form action="/search" method="get">
```

Data is generally encoded into the URL query string.

Useful for searches and retrieving information.

**POST**

```html
<form action="/submit" method="post">
```

Data is sent in the request body.

Useful for submitting or changing information.

Important: POST does not automatically encrypt data. HTTPS provides transport encryption.

### 13.2 `<input>`

Purpose: Creates different types of user input controls.

Syntax:

```html
<input type="text" name="username">
```

Important input types:

| Type | Purpose |
|---|---|
| `text` | Single-line text |
| `password` | Password entry |
| `email` | Email address |
| `number` | Numeric input |
| `tel` | Telephone number |
| `url` | URL |
| `search` | Search input |
| `date` | Date selection |
| `time` | Time selection |
| `datetime-local` | Local date and time |
| `month` | Month selection |
| `week` | Week selection |
| `color` | Color selection |
| `checkbox` | Multiple independent selections |
| `radio` | One selection from a group |
| `file` | File upload |
| `range` | Slider |
| `hidden` | Hidden form value |
| `submit` | Submits a form |
| `reset` | Resets form controls |
| `button` | General button |
| `image` | Image-based submit button |

Example:

```html
<input type="email"
       id="email"
       name="email"
       placeholder="Enter email"
       required>
```

### 13.3 `<label>`

Purpose: Provides a text label for a form control.

```html
<label for="email">Email:</label>

<input type="email" id="email" name="email">
```

The `for` attribute must match the control's `id`.

Another valid approach is wrapping the control:

```html
<label>
    Email:
    <input type="email" name="email">
</label>
```

Why is this important?

- Improves accessibility.
- Makes the label clickable.
- Helps screen readers identify form controls.

### 13.4 `<textarea>`

Purpose: Multi-line text input.

```html
<textarea name="message"
          rows="5"
          cols="30"
          placeholder="Write your message">
</textarea>
```

Unlike `<input>`, its initial content is placed between its tags.

### 13.5 `<select>`

Purpose: Creates a selection menu.

```html
<select name="course">

    <option value="html">HTML</option>

    <option value="css">CSS</option>

    <option value="js">JavaScript</option>

</select>
```

### 13.6 `<option>`

Purpose: Defines an option inside a selection list or datalist.

```html
<option value="nepal">Nepal</option>
```

Important attributes:

- `value`
- `selected`
- `disabled`
- `label`

### 13.7 `<optgroup>`

Purpose: Groups related options.

```html
<select name="course">

    <optgroup label="Frontend">
        <option>HTML</option>
        <option>CSS</option>
    </optgroup>

    <optgroup label="Programming">
        <option>Python</option>
        <option>Java</option>
    </optgroup>

</select>
```

### 13.8 `<button>`

Purpose: Creates a clickable button.

```html
<button type="submit">Submit</button>
```

Types:

- `submit`
- `reset`
- `button`

Important: A `<button>` inside a form defaults to `submit` if no valid button type is specified.

Therefore, specify the type deliberately.

### 13.9 `<fieldset>` and `<legend>`

Purpose: Group related form controls and provide a group caption.

```html
<fieldset>

    <legend>Personal Information</legend>

    <label for="name">Name:</label>

    <input type="text" id="name" name="name">

    <label for="age">Age:</label>

    <input type="number" id="age" name="age">

</fieldset>
```

### 13.10 Other form elements

| Element | Purpose |
|---|---|
| `<datalist>` | Suggested values for an input |
| `<output>` | Displays a calculation or result |
| `<progress>` | Shows task completion |
| `<meter>` | Shows a measurement within a known range |
| `<selectedcontent>` | Displays selected option content in supporting customizable selects |

Examples:

```html
<label for="browser">Browser:</label>

<input list="browsers" id="browser">

<datalist id="browsers">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Edge">
</datalist>
```

```html
<progress value="70" max="100"></progress>
```

```html
<meter value="7" min="0" max="10"></meter>
```

**Difference between `<progress>` and `<meter>`:**

- `<progress>` = How much of a task has been completed?
- `<meter>` = How much of a measurable quantity exists within a known range?

---

## 14. Interactive elements

### `<details>`

Creates a disclosure widget that users can open and close.

```html
<details>

    <summary>What is HTML?</summary>

    <p>HTML structures web content.</p>

</details>
```

### `<summary>`

Provides the visible heading or label for `<details>`.

It must be the first summary element child of its `<details>` parent to serve as the disclosure label.

### `<dialog>`

Represents a dialog box or window.

```html
<dialog open>
    <p>Welcome to my website.</p>
</dialog>
```

The `open` attribute makes it non-modal and visible.

JavaScript can open it modally using `showModal()`.

### `<template>`

Stores HTML that is not rendered immediately.

```html
<template id="card-template">

    <div class="card">
        <h2>Title</h2>
        <p>Description</p>
    </div>

</template>
```

JavaScript can clone and insert the template later.

### `<slot>`

Used in Web Components to define insertion points for content.

### `<iframe>`

Embeds another HTML document inside the current page.

```html
<iframe
    src="https://example.com"
    title="Example website">
</iframe>
```

Other embedded-content elements:

| Element | Purpose |
|---|---|
| `<iframe>` | Embeds another browsing context |
| `<embed>` | Embeds external content |
| `<object>` | Represents an external resource |
| `<canvas>` | Provides a drawing surface controlled by scripting |
| `<svg>` | Embeds scalable vector graphics |
| `<math>` | Embeds MathML mathematical notation |

---

## 15. Special elements

These are less frequently used in basic portfolios but are useful to recognize.

| Element | Purpose |
|---|---|
| `<map>` | Defines an image map |
| `<area>` | Defines clickable regions in an image map |
| `<ruby>` | Represents ruby annotations |
| `<rt>` | Ruby annotation text |
| `<rp>` | Fallback parentheses for ruby annotations |
| `<bdi>` | Isolates bidirectional text |
| `<bdo>` | Overrides text direction |
| `<wbr>` | Suggests a line-break opportunity |
| `<data>` | Associates text with a machine-readable value |
| `<time>` | Represents dates and times |
| `<ins>` | Inserted content |
| `<del>` | Deleted content |
| `<portal>` | Not a standard currently usable HTML element; do not confuse it with established elements |

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #D97706; background-color:#FFFBEB; color:#B45309;">🟧 PART 5 — ATTRIBUTES</span>

## 16. What are attributes?

An attribute is a property written in an element's start tag to provide additional information or configure the element.

Syntax:

```html
<element attribute="value">
    Content
</element>
```

Example:

```html
<a href="https://example.com"
   target="_blank">
    Visit Website
</a>
```

Here:

- `href` specifies the destination.
- `target` specifies where the destination should open.

Attributes can affect:

- Element identity
- CSS selection
- Links and resources
- Form behavior
- Accessibility
- Browser behavior
- Media loading
- Validation
- JavaScript interaction

## 17. Types of attributes

There is no single exhaustive formal classification that divides every HTML attribute into a few mutually exclusive types. The following is a practical classification based on how attributes behave.

### 17.1 Global attributes

Global attributes can generally be used on all HTML elements, although some may have no practical effect on certain elements.

| Attribute | Purpose | Example |
|---|---|---|
| `id` | Unique identifier | `id="header"` |
| `class` | Groups elements for CSS/JS | `class="card"` |
| `style` | Inline CSS | `style="color:red"` |
| `title` | Advisory information | `title="More information"` |
| `lang` | Language | `lang="en"` |
| `dir` | Text direction | `dir="rtl"` |
| `hidden` | Hides content | `hidden` |
| `tabindex` | Keyboard focus order | `tabindex="0"` |
| `contenteditable` | Allows content editing | `contenteditable="true"` |
| `draggable` | Controls drag behavior | `draggable="true"` |
| `spellcheck` | Spell-checking hint | `spellcheck="true"` |
| `translate` | Translation hint | `translate="no"` |
| `accesskey` | Keyboard shortcut | `accesskey="s"` |
| `autocapitalize` | Capitalization hint | `autocapitalize="words"` |
| `inputmode` | Suggested virtual keyboard | `inputmode="numeric"` |
| `enterkeyhint` | Virtual keyboard action hint | `enterkeyhint="search"` |
| `inert` | Makes a subtree inactive for interaction | `inert` |
| `slot` | Assigns content to a component slot | `slot="header"` |
| `part` | Exposes shadow-tree parts for styling | `part="button"` |
| `popover` | Configures popover behavior | `popover` |
| `role` | Defines an accessibility role | `role="button"` |
| `data-*` | Custom data | `data-id="25"` |

Some global attributes have more specialized use cases, such as `nonce`, `itemid`, `itemprop`, `itemscope`, `itemtype`, `itemref`, `exportparts`, and `virtualkeyboardpolicy`.

### 17.2 Identity attributes

**`id`**

Identifies an element.

```html
<h1 id="main-title">My Portfolio</h1>
```

Uses:

- CSS targeting
- JavaScript selection
- Internal links
- Form-label association

Example:

```css
#main-title {
    color: blue;
}
```

An `id` should be unique within the document.

**`class`**

Groups elements.

```html
<p class="highlight">First</p>

<p class="highlight">Second</p>
```

CSS:

```css
.highlight {
    color: green;
}
```

One element can have multiple classes:

```html
<div class="card featured active">
</div>
```

### 17.3 URL/resource attributes

These specify the location of resources or destinations.

| Attribute | Common element | Purpose |
|---|---|---|
| `href` | `<a>`, `<link>`, `<area>` | Link destination |
| `src` | `<img>`, `<script>`, `<iframe>`, media | Resource location |
| `srcset` | `<img>`, `<source>` | Alternative image resources |
| `action` | `<form>` | Form submission destination |
| `formaction` | Submit controls | Overrides form action |
| `poster` | `<video>` | Preview image |
| `cite` | `<blockquote>`, `<q>`, edits | Source URL |
| `data` | `<object>` | Resource URL |
| `manifest` | Obsolete | Do not use in modern development |

### 17.4 Boolean attributes

A Boolean attribute has two states:

- Present = true
- Absent = false

Examples:

```html
<input required>

<input disabled>

<input checked>

<video controls></video>
```

Other examples:

- `readonly`
- `multiple`
- `autofocus`
- `selected`
- `hidden`
- `open`
- `loop`
- `muted`
- `defer`
- `async`
- `novalidate`
- `download` (Boolean when present without a value, though it can also take a filename)

Important:

This is valid:

```html
<input required>
```

This is also valid:

```html
<input required="">
```

This is valid:

```html
<input required="required">
```

But this does NOT disable the attribute:

```html
<input required="false">
```

The attribute is still present, so the Boolean state is true.

To disable it, remove it.

### 17.5 Enumerated attributes

These attributes accept one value from a defined set.

Example:

```html
<div contenteditable="true">
    Editable text
</div>
```

Examples of values:

- `contenteditable`: `true`, `false`, `plaintext-only`
- `draggable`: `true`, `false`
- `dir`: `ltr`, `rtl`, `auto`
- `spellcheck`: `true`, `false`

They are not the same as Boolean attributes because their values matter.

### 17.6 Numeric attributes

Accept numbers or numeric ranges.

Examples:

```html
<input type="number"
       min="1"
       max="100"
       step="5">

<progress value="50" max="100"></progress>
```

Common attributes:

- `min`
- `max`
- `step`
- `minlength`
- `maxlength`
- `rows`
- `cols`
- `width`
- `height`
- `start`
- `span`

### 17.7 Token-list attributes

Some attributes accept one or more space-separated tokens.

Example:

```html
<div class="card featured active"></div>
```

Here, the `class` value is a list of three class tokens.

Another example:

```html
<a href="https://example.com"
   rel="noopener noreferrer">
    Visit
</a>
```

### 17.8 Custom data attributes

Syntax:

```html
data-name="value"
```

Example:

```html
<div class="product"
     data-price="500"
     data-category="electronics">
</div>
```

Purpose:

Stores custom data associated with an element.

JavaScript can access it:

```javascript
const product = document.querySelector(".product");

console.log(product.dataset.price);
```

The result is the string `"500"`.

Important: `data-*` is not a replacement for standard HTML attributes or semantic elements.

### 17.9 Event-handler attributes

These attributes associate JavaScript event-handler code with elements.

Examples:

```html
<button onclick="alert('Hello')">
    Click Me
</button>
```

Other event attributes include:

- `onchange`
- `oninput`
- `onsubmit`
- `onmouseover`
- `onkeydown`
- `onload`
- `onfocus`
- `onblur`

Modern best practice: Prefer JavaScript event listeners rather than writing JavaScript directly in HTML attributes.

### 17.10 ARIA attributes

ARIA stands for Accessible Rich Internet Applications.

These attributes provide accessibility information about elements and interactive interfaces.

Examples:

```html
<button aria-label="Close menu">
    X
</button>
```

```html
<nav aria-label="Main navigation">
    ...
</nav>
```

Common ARIA attributes:

| Attribute | Purpose |
|---|---|
| `aria-label` | Accessible name |
| `aria-labelledby` | References another element's label |
| `aria-describedby` | References descriptive content |
| `aria-hidden` | Controls exposure to accessibility APIs |
| `aria-expanded` | Indicates expanded/collapsed state |
| `aria-controls` | Identifies a controlled element |
| `aria-live` | Announces dynamic updates |
| `aria-current` | Identifies the current item |
| `aria-pressed` | Indicates toggle-button state |
| `aria-required` | Communicates required state |
| `aria-invalid` | Communicates invalid state |

Important principle:

Use semantic HTML first. ARIA supplements HTML semantics; it should not unnecessarily replace them.

For example, prefer:

```html
<button>Submit</button>
```

Instead of:

```html
<div role="button">Submit</div>
```

A real button already provides built-in keyboard and interaction behavior.

## 18. Important attribute combinations

Some attributes become useful only when associated with particular elements.

| Combination | Purpose |
|---|---|
| `id` + `for` | Connects a label with a form control |
| `name` + `value` | Supplies a submitted form field |
| `href` + `target` | Defines destination and browsing context |
| `src` + `alt` | Embeds an image and its text alternative |
| `min` + `max` + `step` | Constrains numeric input |
| `required` + `type` | Enables required-field validation |
| `class` + CSS selector | Applies shared styling |
| `id` + `#id` | Links to a specific section |
| `data-*` + JavaScript | Stores and accesses custom data |
| `srcset` + `sizes` | Supports responsive image selection |
| `method` + `action` | Configures form submission |

### 18.1 `id` versus `name`

This distinction is frequently misunderstood.

```html
<input
    type="text"
    id="username"
    name="username">
```

`id`:

- Identifies the element in the document.
- Used by CSS, JavaScript, and labels.
- Should be unique.

`name`:

- Identifies the submitted form field.
- Used when the browser constructs form data.
- Multiple controls may share a name, such as radio buttons.

An element can have an `id` without a `name`, and vice versa.

### 18.2 `class` versus `id`

| Class | ID |
|---|---|
| Reusable | Intended to be unique |
| Multiple elements can share it | One element should have it |
| Selected with `.class` in CSS | Selected with `#id` |
| One element can have multiple classes | One element has at most one ID value |

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #9333EA; background-color:#FAF5FF; color:#7E22CE;">🟣 PART 6 — PARENT, CHILD, AND NESTING RULES</span>

## 19. What are parent and child elements?

When an element is placed inside another element, a parent-child relationship is created.

Example:

```html
<div class="container">

    <h1>My Portfolio</h1>

    <p>Welcome to my website.</p>

</div>
```

Relationships:

- `<div>` = parent
- `<h1>` = child
- `<p>` = child

The `<h1>` and `<p>` are siblings because they share the same parent.

### 19.1 Parent, child, and descendant

Consider:

```html
<div>
    <section>
        <article>
            <h2>Project</h2>
        </article>
    </section>
</div>
```

- `<div>` is the parent of `<section>`.
- `<section>` is the parent of `<article>`.
- `<article>` is the parent of `<h2>`.
- `<h2>` is a descendant of all three outer elements.
- `<div>` is an ancestor of `<h2>`.

A child is directly inside its parent.

A descendant can be at any depth inside an ancestor.

### 19.2 Sibling elements

```html
<section>
    <h2>About</h2>
    <p>Description</p>
    <img src="photo.jpg" alt="Profile">
</section>
```

Here, the heading, paragraph, and image are siblings.

---

## 20. Which elements can be children of which elements?

HTML has formal content models. These specify what kind of content an element is allowed to contain.

The most useful rules are:

### 20.1 Document hierarchy

| Parent | Typical permitted children |
|---|---|
| `<html>` | `<head>`, `<body>` |
| `<head>` | Metadata elements |
| `<body>` | Flow content |
| `<main>` | Flow content, except prohibited nested structures |
| `<header>` | Flow content |
| `<footer>` | Flow content |
| `<nav>` | Flow content, commonly lists and links |
| `<section>` | Flow content, commonly headings and paragraphs |
| `<article>` | Flow content, commonly its own header and footer |
| `<aside>` | Flow content |

### 20.2 List restrictions

| Parent | Direct child elements |
|---|---|
| `<ul>` | `<li>` and permitted script-supporting elements |
| `<ol>` | `<li>` and permitted script-supporting elements |
| `<menu>` | `<li>` and permitted script-supporting elements |
| `<li>` | Flow content |

Correct:

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

Incorrect:

```html
<ul>
    <p>HTML</p>
</ul>
```

The paragraph should be placed inside an `<li>` if it is part of a list item.

### 20.3 Table restrictions

| Parent | Permitted children |
|---|---|
| `<table>` | Caption, column groups, table sections, rows in permitted configurations |
| `<thead>` | `<tr>` |
| `<tbody>` | `<tr>` |
| `<tfoot>` | `<tr>` |
| `<tr>` | `<td>`, `<th>` |
| `<colgroup>` | `<col>` |
| `<td>` | Flow content |
| `<th>` | Flow content |

Incorrect:

```html
<table>
    <p>Student Marks</p>
</table>
```

Correct:

```html
<table>
    <caption>Student Marks</caption>

    <tr>
        <th>Name</th>
    </tr>
</table>
```

### 20.4 Form restrictions

| Parent | Common permitted children |
|---|---|
| `<form>` | Form controls and other flow content |
| `<select>` | `<option>`, `<optgroup>`, and permitted supporting elements |
| `<optgroup>` | `<option>` and permitted supporting elements |
| `<option>` | Text content |
| `<fieldset>` | Form content, with an optional legend in the appropriate position |
| `<label>` | Phrasing content, but no labelable descendant other than its labeled control |
| `<datalist>` | `<option>` elements and permitted supporting content |
| `<textarea>` | Text content only |

Important: A `<label>` cannot contain another labelable form control unrelated to its own labeled control.

### 20.5 Media restrictions

| Parent | Common permitted children |
|---|---|
| `<picture>` | `<source>` followed by `<img>` |
| `<video>` | `<source>`, `<track>`, and fallback content |
| `<audio>` | `<source>`, `<track>`, and fallback content |
| `<figure>` | Flow content and optional `<figcaption>` |
| `<details>` | A `<summary>` followed by additional flow content |
| `<dl>` | Groups of terms and descriptions |

### 20.6 Important forbidden or restricted nesting

These are particularly important to remember.

**1. A paragraph cannot contain arbitrary block structures.**

Incorrect:

```html
<p>
    Hello
    <div>World</div>
</p>
```

**2. A button cannot contain another interactive control.**

Incorrect:

```html
<button>
    Click
    <a href="page.html">Link</a>
</button>
```

**3. An anchor cannot contain another anchor.**

Incorrect:

```html
<a href="page1.html">
    First link
    <a href="page2.html">Second link</a>
</a>
```

**4. A form cannot contain another form.**

Incorrect:

```html
<form>
    <form>
    </form>
</form>
```

**5. A heading should not be used as a generic container.**

Incorrect:

```html
<h1>
    <div>My Heading</div>
</h1>
```

**6. An image cannot contain children.**

Incorrect:

```html
<img>
    <p>Text</p>
</img>
```

**7. A table cell must be inside a table row.**

Incorrect:

```html
<table>
    <td>Data</td>
</table>
```

Correct:

```html
<table>
    <tr>
        <td>Data</td>
    </tr>
</table>
```

**8. A `<li>` must belong to a list container.**

Correct:

```html
<ul>
    <li>Item</li>
</ul>
```

**9. A `<figcaption>` belongs inside `<figure>`.**

**10. A `<summary>` belongs inside `<details>`.**

**11. `<option>` belongs inside `<select>`, `<optgroup>`, or `<datalist>`.**

**12. `<tr>` belongs inside a table section or directly inside `<table>` in permitted table syntax.**

---

## 21. HTML content categories

This is a deeper concept that explains why some nesting combinations are permitted and others are not.

HTML defines several content categories.

| Category | Meaning | Examples |
|---|---|---|
| Metadata content | Provides document metadata | `<title>`, `<meta>`, `<link>` |
| Flow content | General body content | `<div>`, `<p>`, `<section>` |
| Sectioning content | Defines document sections | `<article>`, `<section>`, `<nav>`, `<aside>` |
| Heading content | Defines headings | `<h1>`–`<h6>`, `<hgroup>` |
| Phrasing content | Text-level content | `<span>`, `<a>`, `<em>`, `<strong>` |
| Embedded content | Embeds external or foreign content | `<img>`, `<video>`, `<iframe>` |
| Interactive content | Supports user interaction | `<button>`, `<input>`, `<select>` |

An element can belong to multiple categories.

For example:

- `<a>` is flow content and phrasing content, and it is interactive when it has `href`.
- `<img>` is flow content, phrasing content, and embedded content.
- `<button>` is flow content, phrasing content, and interactive content.

Why does this matter?

Because content models often specify categories rather than individual element names.

For example, a paragraph accepts phrasing content, not arbitrary flow content.

This explains why `<span>` can go inside `<p>`, but `<div>` cannot.

**Important:** Content categories are not the same as block and inline display behavior.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #DB2777; background-color:#FDF2F8; color:#BE185D;">🟥 PART 7 — PRECEDENCE, HIERARCHY, AND BROWSER INTERPRETATION</span>

## 22. Does HTML have a precedence hierarchy?

HTML does not have a universal precedence system like arithmetic or CSS.

For example, there is no rule saying that `<div>` has a higher precedence than `<p>`.

Instead, HTML uses:

1. Document hierarchy
2. Content models
3. Parsing rules
4. Element semantics
5. Attribute-specific rules

### 22.1 Structural hierarchy

Example:

```html
<body>

    <header>
        ...
    </header>

    <main>

        <section>
            ...
        </section>

        <article>
            ...
        </article>

    </main>

    <footer>
        ...
    </footer>

</body>
```

The structure determines parent-child relationships.

### 22.2 Parsing order

Browsers read HTML from the beginning and construct a Document Object Model (DOM).

The DOM is a tree-like representation of the HTML document.

Example:

```html
<div>
    <h1>Hello</h1>
    <p>Welcome</p>
</div>
```

DOM representation:

```text
DIV
 |
 |---- H1
 |      |
 |      |---- "Hello"
 |
 |---- P
        |
        |---- "Welcome"
```

JavaScript and CSS interact with this document structure.

### 22.3 HTML versus CSS precedence

If you are thinking about which style overrides another, that is CSS precedence, not HTML precedence.

For example:

```html
<p id="intro" class="text">Hello</p>
```

```css
p {
    color: blue;
}

.text {
    color: green;
}

#intro {
    color: red;
}
```

The ID selector generally has higher specificity than the class and element selectors.

The text will be red, assuming no competing rules with higher cascade priority.

We will study this properly in CSS.

### 22.4 Semantic priority

When selecting elements, prefer the most meaningful suitable element.

For example:

```html
<div class="navigation">
    ...
</div>
```

Compared with:

```html
<nav>
    ...
</nav>
```

The second communicates that the content is navigation.

This does not mean that `<nav>` overrides `<div>`; it means that `<nav>` carries more accurate semantic meaning for that purpose.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #16A34A; background-color:#F0FDF4; color:#15803D;">🟩 PART 8 — PRINCIPLES FOR WRITING HTML INDEPENDENTLY</span>

## 23. The most important HTML design principles

These principles will help you create new pages without memorizing fixed combinations of tags.

### Principle 1: Think about meaning before choosing a tag

Ask:

"What is this content?"

Examples:

- Is it a heading? Use `<h1>`–`<h6>`.
- Is it a paragraph? Use `<p>`.
- Is it navigation? Use `<nav>`.
- Is it an independent article? Use `<article>`.
- Is it a thematic section? Use `<section>`.
- Is it just a generic wrapper? Use `<div>`.

Do not start by asking which element looks visually appropriate.

### Principle 2: Build from outside to inside

First establish the major page structure.

```html
<body>

    <header></header>

    <main></main>

    <footer></footer>

</body>
```

Then add sections.

```html
<main>

    <section></section>

    <section></section>

    <section></section>

</main>
```

Then add the actual content.

```html
<section>

    <h2>About Me</h2>

    <p>My introduction.</p>

    <img src="profile.jpg" alt="Profile">

</section>
```

This is called working from the outer structure toward the inner content.

### Principle 3: Separate semantic structure from visual design

Use HTML to identify what content represents.

Use CSS to determine:

- Width
- Height
- Color
- Spacing
- Alignment
- Position
- Layout
- Fonts
- Borders

Example:

```html
<section class="about">
    <h2>About Me</h2>
    <p>My introduction.</p>
</section>
```

CSS:

```css
.about {
    background-color: lightgray;
    padding: 20px;
    margin: 20px;
}
```

### Principle 4: Use semantic elements wherever appropriate

Prefer:

```html
<header></header>
<nav></nav>
<main></main>
<section></section>
<footer></footer>
```

When those meanings genuinely describe the content.

Avoid building the entire page out of generic `<div>` elements without a reason.

### Principle 5: Maintain logical heading hierarchy

Example:

```html
<h1>My Portfolio</h1>

<section>
    <h2>About Me</h2>
</section>

<section>
    <h2>Education</h2>

    <h3>University</h3>
</section>
```

Do not use headings simply to make text bigger.

### Principle 6: Keep HTML nesting valid

Every child must be allowed inside its parent.

Before nesting an element, ask:

- What is its content model?
- Does the parent permit this type of child?
- Is the child interactive?
- Does the combination create invalid nested interactive elements?

### Principle 7: Use descriptive attributes

Prefer:

```html
<img src="profile.jpg"
     alt="Profile photograph">
```

Instead of:

```html
<img src="a.jpg" alt="img">
```

Use meaningful IDs and classes:

```html
<section id="projects" class="content-section">
```

### Principle 8: Separate files by responsibility

A typical project:

```text
portfolio/
    |
    |---- index.html
    |
    |---- style.css
    |
    |---- script.js
    |
    |---- images/
```

HTML:

```html
<link rel="stylesheet" href="style.css">

<script src="script.js" defer></script>
```

### Principle 9: Accessibility is part of correct HTML

Consider:

- Meaningful image alternatives
- Proper form labels
- Keyboard accessibility
- Logical heading order
- Descriptive links
- Correct document language
- Native interactive elements

Accessibility is not merely an optional decoration.

### Principle 10: HTML should describe content, not imitate a screenshot

A screenshot tells you how a page looks.

HTML describes what the page contains.

CSS then makes that structure resemble the intended design.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #CA8A04; background-color:#FEFCE8; color:#A16207;">🟨 PART 9 — HOW TO COMBINE ELEMENTS TO BUILD REAL WEB PAGES</span>

## 24. Understanding page construction

Before writing code, divide a page into logical regions.

For example, a portfolio:

```text
PORTFOLIO
   |
   |---- HEADER
   |       |
   |       |---- Logo / Title
   |       |---- Navigation
   |
   |---- MAIN
   |       |
   |       |---- Hero section
   |       |
   |       |---- About section
   |       |
   |       |---- Skills section
   |       |
   |       |---- Projects section
   |       |
   |       |---- Contact section
   |
   |---- FOOTER
           |
           |---- Copyright
           |---- Social links
```

This is the structural blueprint.

### 24.1 Example: Complete portfolio structure

```html
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>My Portfolio</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <!-- Header -->

    <header>

        <h1>My Portfolio</h1>

        <nav>

            <ul>

                <li><a href="#home">Home</a></li>

                <li><a href="#about">About</a></li>

                <li><a href="#skills">Skills</a></li>

                <li><a href="#projects">Projects</a></li>

                <li><a href="#contact">Contact</a></li>

            </ul>

        </nav>

    </header>


    <!-- Main content -->

    <main>

        <!-- Home section -->

        <section id="home">

            <h2>Welcome to My Portfolio</h2>

            <p>
                I am a computer engineering student.
            </p>

            <a href="#projects">View My Projects</a>

        </section>


        <!-- About section -->

        <section id="about">

            <h2>About Me</h2>

            <img src="profile.jpg"
                 alt="My profile photograph">

            <p>
                I am interested in software development
                and artificial intelligence.
            </p>

        </section>


        <!-- Skills section -->

        <section id="skills">

            <h2>My Skills</h2>

            <ul>
                <li>Python</li>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ul>

        </section>


        <!-- Projects section -->

        <section id="projects">

            <h2>My Projects</h2>

            <article>

                <h3>Smart Traffic Management</h3>

                <p>
                    A traffic signal control project.
                </p>

                <a href="project.html">
                    View Project
                </a>

            </article>

        </section>


        <!-- Contact section -->

        <section id="contact">

            <h2>Contact Me</h2>

            <form action="/submit" method="post">

                <label for="name">Name:</label>

                <input type="text"
                       id="name"
                       name="name"
                       required>

                <label for="email">Email:</label>

                <input type="email"
                       id="email"
                       name="email"
                       required>

                <label for="message">Message:</label>

                <textarea id="message"
                          name="message"
                          rows="5">
                </textarea>

                <button type="submit">
                    Send Message
                </button>

            </form>

        </section>

    </main>


    <!-- Footer -->

    <footer>

        <p>Copyright © 2026 My Portfolio</p>

    </footer>

</body>

</html>
```

### 24.2 Why are these elements combined this way?

| Element | Reason |
|---|---|
| `<header>` | Groups introductory page content |
| `<h1>` | Main page heading |
| `<nav>` | Groups major navigation links |
| `<ul>` | Represents the navigation list |
| `<li>` | Represents individual navigation items |
| `<a>` | Provides navigation destinations |
| `<main>` | Identifies dominant page content |
| `<section>` | Separates thematic page areas |
| `<article>` | Groups an independently meaningful project |
| `<img>` | Displays profile image |
| `<form>` | Groups information-submission controls |
| `<label>` | Identifies each form field |
| `<input>` | Collects single-line information |
| `<textarea>` | Collects longer messages |
| `<button>` | Submits the form |
| `<footer>` | Provides closing page information |

This is the fundamental method of constructing HTML: identify the content's meaning, select appropriate elements, and nest them according to their permitted content models.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #EA580C; background-color:#FFF7ED; color:#C2410C;">🟠 PART 10 — UNDERRATED BUT IMPORTANT HTML KNOWLEDGE</span>

## 25. HTML concepts frequently overlooked

### 25.1 HTML is converted into the DOM

The browser does not simply display your source code character by character.

It parses HTML and constructs a DOM tree.

JavaScript can manipulate this tree.

CSS uses selectors to identify elements in this tree.

This is why valid nesting matters.

### 25.2 HTML automatically corrects some invalid markup

Consider:

```html
<p>First paragraph

<p>Second paragraph
```

Browsers may automatically close the first paragraph when they encounter the second.

However, this does not make the source code well-structured.

Never depend on automatic error recovery.

### 25.3 Whitespace is not always meaningful

Example:

```html
<p>Hello       World</p>
```

Browsers normally collapse consecutive HTML whitespace in ordinary text rendering.

The visible result will generally be equivalent to:

```html
<p>Hello World</p>
```

Exceptions include:

- `<pre>`
- Certain whitespace-sensitive elements
- CSS whitespace rules
- Text and scripting contexts

### 25.4 HTML entities

Some characters have special meanings in HTML.

For example, `<` begins a tag.

To display it as text, use character references.

| Character | HTML entity |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| `'` | `&apos;` |
| Space (non-breaking) | `&nbsp;` |
| © | `&copy;` |
| ® | `&reg;` |

Example:

```html
<p>
    5 &lt; 10
</p>
```

Displays:

5 < 10

### 25.5 HTML comments

Comments are ignored as rendered page content.

Syntax:

```html
<!-- This is a comment -->
```

Uses:

- Explaining code
- Identifying sections
- Temporarily disabling ordinary markup

Example:

```html
<!-- Navigation section -->

<nav>
    ...
</nav>
```

Important: Comments are visible in the page source. Never put passwords or secret information in them.

### 25.6 Relative and absolute URLs

An absolute URL contains the full address.

```html
<img src="https://example.com/images/photo.jpg"
     alt="Photo">
```

A relative URL depends on the current document's location.

```html
<img src="images/photo.jpg"
     alt="Photo">
```

Other examples:

```html
<a href="about.html">About</a>

<a href="../index.html">Home</a>

<a href="/contact.html">Contact</a>
```

Understanding paths is essential when organizing multiple HTML files and image folders.

### 25.7 The `defer` attribute

Example:

```html
<script src="script.js" defer></script>
```

It tells the browser to download the external script without blocking HTML parsing and execute it after parsing is complete, before `DOMContentLoaded`.

This is particularly useful when JavaScript needs to access HTML elements.

### 25.8 `async` versus `defer`

```html
<script src="script.js" async></script>
```

`async`:

- Downloads the script asynchronously.
- Executes it as soon as it is ready.
- Does not guarantee execution order between multiple async scripts.

`defer`:

- Downloads without blocking parsing.
- Executes after parsing.
- Preserves order among deferred classic external scripts.

### 25.9 The viewport meta tag

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

It helps the browser establish an appropriate viewport on mobile devices.

Without it, mobile browsers may use a wider virtual layout viewport and scale the page down.

### 25.10 The importance of semantic HTML for SEO

Search engines use many signals to understand web content.

Semantic HTML helps communicate:

- Headings
- Main content
- Navigation
- Articles
- Links
- Images
- Structured information

However, using semantic elements does not automatically guarantee a high search ranking.

### 25.11 HTML validation

HTML validation checks whether your markup follows the HTML specification.

Use the W3C Nu HTML Checker:

https://validator.w3.org/nu/

Validation can identify:

- Missing attributes
- Invalid nesting
- Duplicate IDs
- Incorrect syntax
- Invalid element placement

A page can render in a browser and still contain invalid HTML.

### 25.12 HTML is not case-sensitive in the same way as JavaScript

These tag spellings are generally equivalent in HTML:

```html
<P>Hello</P>

<p>Hello</p>
```

But lowercase is recommended.

Do not transfer this assumption to JavaScript, where identifiers are case-sensitive.

### 25.13 The `loading` attribute

```html
<img src="photo.jpg"
     alt="Landscape"
     loading="lazy">
```

Lazy loading delays loading some resources until they are nearer to the viewport.

Useful for images below the initial visible area.

Avoid unnecessarily lazy-loading the main image or other resources that should appear immediately.

### 25.14 The `rel` attribute

The `rel` attribute describes the relationship between the current document and a linked resource.

Examples:

```html
<link rel="stylesheet" href="style.css">
```

```html
<link rel="icon" href="favicon.ico">
```

```html
<a href="https://example.com"
   rel="noopener noreferrer"
   target="_blank">
    External Website
</a>
```

It is not simply a styling attribute.

### 25.15 The `required`, `pattern`, and validation attributes

```html
<input type="text"
       name="username"
       minlength="3"
       maxlength="20"
       required>
```

Example using a pattern:

```html
<input type="text"
       pattern="[A-Za-z]+"
       title="Enter letters only">
```

These support browser-side form validation.

But client-side validation is not a substitute for server-side validation. Users can bypass browser validation.

### 25.16 HTML entities versus attributes

These are different concepts.

```html
<p title="A &quot;quoted&quot; word">
    Example
</p>
```

An entity represents a character in markup.

An attribute provides information about an element.

### 25.17 HTML nesting is not determined by indentation

This:

```html
<div>
<p>Hello</p>
</div>
```

and this:

```html
<div><p>Hello</p></div>
```

have the same basic structure.

Indentation is for humans.

The actual tags determine the structure.

### 25.18 HTML elements can be styled without adding extra wrappers

Example:

```html
<h2 class="section-title">My Skills</h2>
```

You do not need to put every heading inside several unnecessary `<div>` elements.

Use wrappers when they represent a useful grouping or layout container.

### 25.19 Empty attributes and missing attributes

These are not always equivalent.

For example:

```html
<a href="">Home</a>
```

An empty `href` is different from omitting `href`.

Likewise:

```html
<img alt="">
```

An empty `alt` explicitly communicates that the image is decorative or has no text alternative requirement.

### 25.20 HTML forms submit successful controls

A form control generally needs a `name` to be included in ordinary form submission.

Example:

```html
<input type="text"
       id="username"
       name="username">
```

If `name` is omitted, the control generally does not contribute a named entry to submitted form data.

Disabled controls are also excluded from ordinary form submission.

This distinction matters when designing actual working forms.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #E11D48; background-color:#FFF1F2; color:#BE123C;">🟥 PART 11 — COMMON MISTAKES AND MISCONCEPTIONS</span>

## 26. Mistakes to avoid

| Mistake | Correct understanding |
|---|---|
| Tags and elements mean exactly the same thing | A tag is markup; an element is the resulting structural unit |
| HTML is a programming language | HTML is a markup language |
| Every element needs a closing tag | Void elements do not |
| `<br>` creates spacing | It creates a line break |
| `<div>` is always necessary | Use it only when a generic container is appropriate |
| `<section>` and `<div>` are identical | Section has semantic meaning; div does not |
| `<b>` and `<strong>` are identical | They have different semantics |
| `<i>` and `<em>` are identical | They have different semantics |
| `id` and `class` are interchangeable | They have different identity and reuse purposes |
| Every link must open in a new tab | `_self` is the default |
| A form only needs an input | It also needs appropriate submission behavior and often a name |
| `required="false"` disables required | Presence means true |
| HTML indentation determines hierarchy | Tags determine hierarchy |
| CSS display changes HTML semantics | CSS changes presentation, not semantic meaning |
| Every image needs descriptive alt text | Decorative images should generally have empty alt text |
| Tables should be used for page layout | Tables are for tabular data |
| More nested divs mean better structure | Unnecessary wrappers increase complexity |
| A browser displaying a page means its HTML is valid | Browsers can recover from errors |

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #64748B; background-color:#F8FAFC; color:#475569;">⬛ PART 12 — QUICK REFERENCE FOR PAGE DESIGN</span>

## 27. Which element should I use?

| What you want to create | Recommended element |
|---|---|
| Main document | `<html>` |
| Page metadata | `<head>` |
| Visible page content | `<body>` |
| Page title | `<title>` |
| Main page heading | `<h1>` |
| Subheading | `<h2>`–`<h6>` |
| Paragraph | `<p>` |
| Generic container | `<div>` |
| Inline grouping | `<span>` |
| Website header | `<header>` |
| Navigation menu | `<nav>` |
| Main content area | `<main>` |
| Thematic content area | `<section>` |
| Independent content | `<article>` |
| Sidebar | `<aside>` |
| Footer | `<footer>` |
| Hyperlink | `<a>` |
| Image | `<img>` |
| Image with caption | `<figure>` and `<figcaption>` |
| Video | `<video>` |
| Audio | `<audio>` |
| Bulleted list | `<ul>` |
| Numbered list | `<ol>` |
| List item | `<li>` |
| Definition/glossary | `<dl>`, `<dt>`, `<dd>` |
| Table | `<table>` |
| Table heading | `<th>` |
| Table data | `<td>` |
| Form | `<form>` |
| Single-line input | `<input>` |
| Multiline input | `<textarea>` |
| Dropdown | `<select>` |
| Dropdown option | `<option>` |
| Button | `<button>` |
| Form label | `<label>` |
| Form grouping | `<fieldset>` |
| Form group heading | `<legend>` |
| Progress indicator | `<progress>` |
| Measurement indicator | `<meter>` |
| Expandable content | `<details>` |
| Expandable heading | `<summary>` |
| Dialog | `<dialog>` |
| Embedded document | `<iframe>` |
| Code | `<code>` |
| Preformatted text | `<pre>` |
| Important text | `<strong>` |
| Emphasized text | `<em>` |

## 28. Recommended structure for common websites

### Portfolio

```text
body
 |
 |---- header
 |       |---- h1
 |       |---- nav
 |
 |---- main
 |       |---- section (home)
 |       |---- section (about)
 |       |---- section (skills)
 |       |---- section (projects)
 |       |       |---- article
 |       |       |---- article
 |       |
 |       |---- section (contact)
 |               |---- form
 |
 |---- footer
```

### Blog

```text
body
 |
 |---- header
 |---- nav
 |---- main
 |       |---- article
 |       |       |---- header
 |       |       |---- section
 |       |       |---- footer
 |       |
 |       |---- aside
 |
 |---- footer
```

### Online shopping page

```text
body
 |
 |---- header
 |       |---- nav
 |
 |---- main
 |       |---- section (categories)
 |       |
 |       |---- section (products)
 |               |---- article (product)
 |               |---- article (product)
 |
 |---- footer
```

### Registration page

```text
body
 |
 |---- main
         |
         |---- section
                 |
                 |---- h1
                 |
                 |---- form
                         |
                         |---- fieldset
                         |       |---- legend
                         |       |---- label
                         |       |---- input
                         |
                         |---- button
```

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #0284C7; background-color:#F0F9FF; color:#0369A1;">🟦 PART 13 — FINAL CHECKLIST</span>

## 29. Before writing HTML

1. Identify the purpose of the webpage.
2. Divide the page into major regions.
3. Determine which regions need semantic elements.
4. Identify the content inside each region.
5. Select appropriate headings.
6. Identify lists, links, images, tables, and forms.
7. Plan parent-child relationships.

## 30. While writing HTML

1. Use `<!DOCTYPE html>`.
2. Set the document language.
3. Include character encoding.
4. Include the viewport meta tag.
5. Use a meaningful page title.
6. Link external CSS and JavaScript correctly.
7. Use semantic HTML.
8. Maintain valid nesting.
9. Add appropriate attributes.
10. Provide image alternatives.
11. Connect labels with form controls.
12. Give form controls appropriate names.
13. Keep IDs unique.
14. Close normal elements properly.
15. Do not add closing tags to void elements.

## 31. After writing HTML

1. Check the browser rendering.
2. Inspect the DOM.
3. Check whether all links work.
4. Check image paths.
5. Check form behavior.
6. Check keyboard navigation.
7. Test different screen sizes.
8. Validate the HTML.
9. Remove unnecessary wrappers.
10. Check for invalid nesting and duplicate IDs.

---

# <span style="display:block; padding:0.35em 0.6em; border-left:6px solid #7C3AED; background-color:#F5F3FF; color:#6D28D9;">🟪 PART 14 — THE MENTAL MODEL TO REMEMBER</span>

The most important skill in HTML is not memorizing every tag. It is learning how to translate a webpage idea into a valid document structure.

Use this reasoning process:

**Step 1: Identify the content.**

What does the webpage contain?

**Step 2: Identify the purpose.**

Is it a heading, paragraph, navigation area, independent article, list, image, or form?

**Step 3: Choose the correct element.**

Select the element that best represents that purpose.

**Step 4: Determine the parent.**

Where does this content logically belong?

**Step 5: Check the content model.**

Can the selected element legally be placed inside that parent?

**Step 6: Add attributes.**

Does it need an ID, class, URL, alternative text, name, value, or other configuration?

**Step 7: Combine the elements.**

Build the document from the outer structure toward the inner content.

**Step 8: Verify.**

Check semantics, nesting, accessibility, and browser behavior.

The central principle:

**HTML is a system for describing the meaning and relationships of content. A good HTML document is not merely a collection of tags; it is a logically organized tree of meaningful elements.**

