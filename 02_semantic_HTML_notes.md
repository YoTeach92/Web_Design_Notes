# Semantic HTML

## Introduction to Semantic HTML

* Semantics is the meaning of words
* Semantic HTML is giving meaning to the labels of different HTML elements
  * Div elements do **NOT** have semantic meaning
  * All other elements do

--------------------------------------

* Using headers in the right order (outline style) helps your website make sense
  * `<h1>` There is usually only one per page and should come before the content
    * `<h2>` Is your first subheading: Use this to separate different sections of your website
      * `<h3>` Comes after an h2 and should never be directly under an h1

**Example:**
```
<section>
  <h1>freeCodeCamp</h1>
    <h2>Learn Front-End Development</h2>
      <h3>First steps in Front-End Development</h3>
      <h3>Second steps in Front-End Development</h3>
    <h2>Learn Back-End Development</h2>
      <h3>First steps in Back-End Development</h3>
      <h3>Second steps in Back-End Development</h3>
</section>
```
* Use CSS to style larger sized text for effects you want to see; keep headers for organization

## Semantic vs Presentational
* Presentational HTML was based on how it looked and most of these tools have been deprecated (gotten rid of)
* Semantic HTML is more flexible and powerful for SEO and Adaptive technologies (which are required often by ADA)
* Rules:
  * *FONT SIZES, COLOR, and JUSTIFICATION should ALWAYS be set with CSS!!*
* Basic Summary:
  * Presentational HTML was about looks
  * Semantic HTML is about describing the content

## Examples of Semantic HTML
* header - for defining the header of the document, or section
* nav - for sections with navigation links
* section - for grouping related information
* figure - for illustrations and diagrams
    ```
    <header>
      <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
        <!--Add the products link here-->
    
        <a href="#">Contact</a>
      </nav>
    </header>
    ```

### Use of Emphasis for Semantic Meaning
* `<em></em>` will make text *italicized*
 * This should be used to add meaning to the *text* rather than as a style decision
 * It can also be used to set apart a different language *s'il vous plaît* (if you please)
* Another way is to do the following: `i lang="fr">je ne sais quoi</i>` which creates a small element with a different language
 * i element is an idiomatic expression element used to set apart words but **not** give them additional meaning
  * That is the job of *emphasis* discussed above: `<em>`*important words*`</em>`

### Use of B vs Strong
* `<b></b>` is used to "*bring attention*" to text but does NOT demonstrate it's importance
* `<strong></strong>` emphasizes the **importance** of the text

### Description Lists
* Used like a term and definition pair and indents appropriately
* `<dl>` Creates the Description List `</dl>`
 * `<dt>` Is the description term `</dt>`
 * `<dd>` Is the description definition and is indented automatically `</dd>`
```
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>
  <dt>CSS</dt>
  <dd>Cascading Style Sheets</dd>
</dl>
```
* Output will look something like this: 

```
HTML

    HyperText Markup Language

CSS

    Cascading Style Sheets
```

### Quotations
#### Block Quotes
* Block quotes element is used to set apart a section quoted from another source
 * This is just like in your papers you write for school
* `<blockquote>` Quotation from the source `</blockquote>`
* If you have a url source you add it to the opening of the element with the `cite` attribute
 * `<blockquote cite="https://www.website.com/path/to/quotation>` Quotation from the source `</blockquote>`
* If you have multiple paragraphs to quote you simply use the `<p></p>` element for each paragraph

  ```
   <blockquote cite="https://www.website.com/path/to/quotation>
    <p> Quotation from the source </p>
    <p> More quotation </p>
    <p> you get the point </p>
   </blockquote>
  ```
* If you want to show the citation you use `<cite></cite>` as its own element instead of an attribute of blockquote
 * This works best within a div element or some other element to keep them together


```
<div>
  <blockquote cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    Can you imagine what it would be like to be a successful developer? To have built software systems that people rely upon?
  </blockquote>
  <p>—Quincy Larson, <cite>How to Learn to Code and Get a Developer Job [Full Book].</cite></p>
</div>
```

#### Inline Quotes
* used for shorter quotes from sources within the paragraph.
* `<q>` words from the source `</q>`
* Just like blockquote, you can cite within the opening

```
<p>
  As Quincy Larson said,
  <q cite="https://www.freecodecamp.org/news/learn-to-code-book/">
    Momentum is everything.
  </q>
</p>
```


#### Abbreviation Element `<abbr></abbr>`
* Terms like HTML (which is an acronym) need explaining behind the scenese
* By itself `<abbr>` will identify that an acronym or abbreviation has been used
* Along with `title` it will define its meaning
```
<p>
 <abbr title="HyperText Markup Language">
  HTML
 </abbr>
 is the foundation of the web
</p>
```

#### Address Element `<address></address>`
* Works like a div element but with semantic meaning and specific formatting
* `<br>` or the line break element shows the division between the parts of the address
* for phone numbers create an anchor element with the href starting with "tel:+" then the number
* for email contact create an anchor element with the href starting with "mailto:" then the email
```
<address>
  <h2>Company Name</h2>
  <p>
    1234 Elm Street<br />
    Springfield, IL 62701<br />
    United States
  </p>
  <p>Phone: <a href="tel:+15555555555">+1 (555) 555-5555</a></p>
  <p>Email: <a href="mailto:contact@company.com">contact@company.com</a></p>
</address>
```


#### Dates and Times `<time></time>`
* Time element is used to represent time for display
  * Operating solo it just alerts screen readers and gives semantic meaning to the text you input
* `datetime` attribute shares the time value in a machine readable format
 * must be a valid year, valid month, valid time, local date, global date, or valid duration string
 * ISO 8601 format. ISO 8601 is an international standard to represent dates and times.
  * The first part of that value is the year, month and day. The capital T in the value is a separator between the date and time.
  * `2025-11-18T08:53` or YYYY-MM-DD (T separator for time)


|year|-|month|-|day|time separator|hour|:|minute|:|second|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|yyyy|-|mm|-|dd|t|hh|:|mm|:|ss|
|2026|-|01|-|25|t|12|:|03|:|00|



```
<p>The reservations are for <time datetime="20:00">20:00 PM</time> </p>
<p>The graduation will be on <time datetime="2024-06-15T15:00">June 15</time> </p>
```


## Special Situations

### Subscript `<sub></sub>`
* Puts script smaller and lower

### Superscript `<sup></sup>`
* Puts the script smaller and higher (like exponents)
* It is important to note that the superscript element should only be used for typographical reasons.
* If you want to style a piece of text with a raised baseline, then you should use CSS instead of the superscript element.

### Showing Code Snippets Inline `<code></code>`
* Used for code snippets or a small piece inline with the rest of the text.

### Showing Code Blocks `<pre><code>code stuff</code></pre>`
* Use a pre element or preformatted text element
* unlike `<p>`, which collapse multiple spaces and ignore line breaks, `<pre>` preserves all whitespace, tabs, and newlines
 * Fixed-width font. Browsers render <pre> content in a default monospace font where every character takes up the same horizontal space.</pre>
 * Block-level display. It starts on a new line and stretches across the full available width.
 * Leading newline rule. If you place a line break immediately after the opening `<pre>` tag, the HTML parser automatically strips that first newline so your block doesn't start with an unwanted blank line.
 * No automatic line wrapping. Long lines will extend past the edge of the container rather than wrapping, often requiring horizontal scrolling unless styled otherwise with CSS.

### Unarticulated Annotation `<u></u>` (Underline)
* element is used to mark a span of text that has a non-textual annotation
  * meaning it needs to be visually offset from surrounding text without conveying extra vocal emphasis or importance
* Proper Uses:
  * Highlighting spelling mistakes.
    * Wrap misspelled words in `<u>` to mimic how word processors flag typos (often paired with CSS to create a red wavy underline).
  * Marking proper names in Chinese text.
    * In Chinese typography, a proper name mark (zhuānmínghào) is an underline used to identify the names of people, places, or organizations.
  * Grammatical errors
* If you want to style a piece of text with an underline, you should use CSS instead of HTML.
```
<p>
  You can use the unarticulated annotation element to highlight
  <u>inccccort</u> <u>spling</u> <u>issses</u>.
</p>
```
### Strikethrough Element `<s></s>`
* should be used to represent when text is no longer accurate or relevant
* Proper Uses:
  * Outdated Prices & Discounts.
    * Showing an original price next to a new sale price.
  * Sold-Out or Unavailable Items.
    * Crossing off event tickets, limited-edition items, or schedule slots that are no longer available.
 * Superseded Information.
    * Marking old deadlines, retired rules, or outdated announcements while keeping the original text visible for context.

### Ruby element `<ruby></ruby>`
* used to display small text annotations directly above, below, or next to the main text.
* It is completely unrelated to the Ruby programming language; the name comes from a traditional typesetting measurement for very small print.
* Primary Uses
  * East Asian pronunciation guides.
    * Its main purpose is showing how to read logographic characters, such as Japanese furigana above kanji or Chinese pinyin.
  * Language learning and phonetics.
    * It works well for displaying phonetic spellings above unfamiliar foreign words or tricky names.
  * Short inline notes or definitions.
    * You can place brief translations, acronym expansions, or quick context directly over specific words without cluttering the main sentence.

* How It Works
  * A `<ruby>` block wraps the main text along with two companion tags:
    * `<rt>` (Ruby Text). Holds the small annotation text that sits above the base word. 
    * `<rp>` (Ruby Parentheses). Optional fallback tags that wrap parentheses around the `<rt>` text so older browsers or screen readers without ruby layout support still read it cleanly inline

* Example
```
  明日 <rp>(</rp><rt>Ashita</rt><rp>)</rp>
```


## Review & Summary

* Structural hierarchy
 * Heading 1
 * 
  * Heading 2
  * 
   * Heading 3
   *
    * Heading 4
     * Heading 5
      * Heading 6

### Presentational HTML elements: 
* Elements that define the appearance of content.

###Semantic HTML elements:
* Elements that hold meaning and structure.

* **Header element:** used to define the header of a document or section.

* **Main element:** used to contain the main content of the web page.

* **Section element:** used to divide up content into smaller sections.

* **Navigation Section (nav) element:** represents a section with navigation links.

* **Article (article) element:** used to represent self-contained, independent content that can stand alone, such as a blog post or news article.

* **Figure element:** used to contain illustrations and diagrams.

* **Emphasis** (em) element: marks text that has stress emphasis.

* **Idiomatic Text** (i) element: used for highlighting alternative voice or mood, idiomatic terms from another language, technical terms, and thoughts.

* **Strong Importance** (strong) element: marks text that has strong importance.

 * **Bring Attention To** (b) element: used to bring attention to text that is not important for the meaning of the content. It's commonly used to highlight keywords in summaries or product names in reviews.

* **Description List** (dl) element: used to represent a list of term-description groupings.
 * **Description Term** (dt) element: used to represent the term being defined.
 * **Description Details** (dd) element: used to represent the description of the term.

* **Block Quotation** (blockquote) element: used to represent a section that is quoted from another source. This element has a cite attribute. The value of the cite attribute is the URL of the source.

* **Citation** (cite) element: used to attribute the source of the referenced work visually. Marks up the title of the reference.

* **Inline Quotation** (q) element: used to represent a short inline quotation.

* **Abbreviation** (abbr) element: used to represent an abbreviation. To help users understand what the abbreviation is, you can show its full form, a human readable description, with the title attribute.

* **Contact Address** (address) element: used to represent the contact information.
* **Line Break** (br) element: used to create a line break within text, such as splitting the lines of a physical address.

* (Date) **Time** (time) element: used to represent a date and/or time. The datetime attribute is used to translate dates and times into a machine-readable format.

* **ISO 8601 Date** (datetime) attribute: used to represent dates and times in a machine-readable format. The standard format is YYYY-MM-DDThh:mm:ss, with the capital T being a separator between the date and time.
* **Superscript** (sup) element: used to represent superscript text. Common use cases for the sup element would include exponents, superior lettering and ordinal numbers.

* **Subscript** (sub) element: used to represent subscript text. Common use cases for the subscript element include chemical formulas, footnotes, and variable subscripts.

* **Inline Code** (code) element: used to represent a fragment of computer code.
* **Preformatted Text** (pre) element: represents preformatted text

* **Unarticulated Annotation** (u) element: used to represent a span of inline text which should be rendered in a way that indicates that it has a non-textual annotation.

* **Ruby** Annotation (ruby) element: used for annotating text with pronunciation or meaning explanations. An example usage is for East Asian typography.
 * Ruby fallback parenthesis (rp) element: used as a fallback for browsers lacking support for displaying ruby annotations.
 * Ruby text (rt) element: used to indicate text for the ruby annotation. Usually used for pronunciation, or translation details in East Asian typography.

* **Strikethrough** (s) element: used to represent content that is no longer accurate or relevant.

* **tel:** and **mailto:** href schemes: used to create clickable links that open a phone call or compose an email when clicked.

* Internal links: used to link to another section of the page by using href="#id" on an a element and giving the destination element the same id. This is commonly used for skip links, table of contents, or long pages with multiple sections.


