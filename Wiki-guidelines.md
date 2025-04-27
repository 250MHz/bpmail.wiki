This page collects editing guidelines that define how editors should create certain kinds of pages.

## Writing style
* Use serial commas.
* Use American English.
* Prefer third person and passive voice.
* Use lead-in sentences before blocks of code.

The above rules don't apply when quoting from a source outside of the wiki.

## Editing
* Never use level 1 section headings (`<h1>`).
* If a page has more than three headings (regardless of section level), add a table of contents with the following format:
  ```
  ## Contents
  * [Some h2 section](#some-h2-section)
    * [A h3 section](#a-h3-section]
    * [Another h3 section](#another-h3-section)
  * [Other h2 section](#other-h2-section)
  ```
  In general, the maximum header depth to be included in the table of contents should not exceed `<h3>`.
* Use sentence case (usually only the first word and proper names are capitalized) for page titles and section headings.
* Explain your changes. The more radical or controversial an edit is, the greater the expectation for an edit summary is.
* Use [discussions](https://github.com/250MHz/bpmail/discussions) to handle disagreements. Avoid edit wars.

## Man pages
As of April 24, 2025, GitHub does not support rendering mdoc. bpmail man pages should be made available in a rendered format in the wiki. The following describes the process for creating a wiki page, using an imaginary "progname.1" mdoc document for illustration:

1. Convert mdoc to HTML with [mandoc(1)](https://man.openbsd.org/mandoc.1):
```
mandoc -I os= -K utf-8 -mdoc -T html -O fragment progname.1
```
2. Copy the output from running `mandoc` into a wiki page titled "progname(1)". Select "Markdown" as the "Edit mode".
3. Remove OS names and redundant `<td>` elements at the head and foot. For example:
```diff
<table class="head">
  <tr>
    <td class="head-ltitle">PROGNAME(1)</td>
-    <td class="head-vol">FreeBSD General Commands Manual</td>
+    <td class="head-vol">General Commands Manual</td>
    <td class="head-rtitle">PROGNAME(1)</td>
  </tr>
</table>
...
<table class="foot">
  <tr>
    <td class="foot-date">April 24, 2025</td>
-    <td class="foot-os"></td>
  </tr>
</table>
```
4. If there are `<cite>` elements, keep the content of the element but remove the `<cite>` tags. Add links for references to man pages that are available in this wiki.
```diff
<section class="Sh">
<h1 class="Sh" id="SEE_ALSO"><a class="permalink" href="#SEE_ALSO">SEE
  ALSO</a></h1>
-<p class="Pp"><a class="Xr">bpmailsend(1)</a></p>
+<p class="Pp"><a class="Xr" href="bpmailsend(1)">bpmailsend(1)</a></p>
-<p class="Pp"><cite class="Rs"><span class="RsA">Lewis Carroll</span>,
+<p class="Pp"><span class="RsA">Lewis Carroll</span>,
    <i class="RsB">Alice's Adventures in Wonderland</i>,
    <i class="RsI">Macmillan and Co.</i>, <span class="RsC">London</span>,
-    <span class="RsD">1865</span>.</cite></p>
+    <span class="RsD">1865</span>.</p>
</section>
```
5. Try to make `<a>` elements for options and lists into navigation anchor points. GitHub enables [custom anchors](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#custom-anchors) with the `name` attribute.
```diff
-  <dt id="EXIT_SUCCESS"><a class="permalink" href="#EXIT_SUCCESS"><code class="Dv">EXIT_SUCCESS</code></a></dt>
+  <dt id="EXIT_SUCCESS"><a class="permalink" href="#EXIT_SUCCESS" name="EXIT_SUCCESS"><code class="Dv">EXIT_SUCCESS</code></a></dt>
  <dd>Successful program execution.</dd>
```
* If the `name` value is prefixed with "#", the custom anchor does not work.
* Don't add `name` attributes for `<a>` elements which direct users to a different page or website.

Additional points:
* The `class` attributes are redundant and can be removed if desired.
* The `<a>` tags around section headers are redundant because GitHub adds section links for headings. Do not remove these tags because the rendering will change. This increases maintenance burden to keep all man page wiki pages consistent.
* If GitHub supports rendering mdoc in the future, the man page wiki pages should be removed, and the wiki should direct users looking for man pages to the mdoc files themselves.