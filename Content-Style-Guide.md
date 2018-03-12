_This is a placeholder for a content markup guide_

# Content Markup and Styling Guide

## Table of Contents

* [Text and General](#text-and-general)
* [Button Link](#button-link)
* [Images](#images)
* [Blockquotes / Quotations](#blockquotes--quotations)
* [Tables](#tables)
* [Lists](#lists)

## Text and General
- **Avoid using `style=` to apply custom formatting.** Sometimes text comes formatted this way from other sources. WordPress can help you clean it up by toggling the toolbar while in “Visual“ mode (this icon: <img width="22" alt="image" src="https://user-images.githubusercontent.com/133020/36922267-46885742-1e35-11e8-877f-ecd1aa63dc5f.png">) and clicking “Clear formatting” (this icon: <img width="18" alt="image" src="https://user-images.githubusercontent.com/133020/36922424-c6adfca6-1e35-11e8-8911-d8e2a6416dc8.png">). You can tell when there is custom formatting when the text changes font, color, or size in a non-semantic way.
- Avoid centering text.
- Avoid altering text size by means other than applying header hierarchy (e.g.: header 2, 3, 4, and so on).
- Headers should start with level 2 because level 1 is applied by the website automatically.
- Use `strong` for bold, and `em` for italics because they are semantic (avoid the `b` and `i` tags because they are not semantic).
- Use paragraphs (by tapping <kbd>ENTER</kbd> while in WordPress's “Visual” mode) semantically, not for layout (e.g.: add space between two blocks of text). Use _hard line breaks_ (by tapping <kbd>SHIFT</kbd> + <kbd>ENTER</kbd> while in WordPress's “Visual” mode) to separate blocks of text when necessary. See also: https://practicaltypography.com/hard-line-breaks.html

## Button Link

If you need to call out a specific link within a page, make sure it is in its own line and apply a `class="btn"` to the `a` link tag:

```html
<a class="btn" href="//link/to/resource">View the Exhibition</a>
```

Button links will look something like this:

<img width="304" alt="image" src="https://user-images.githubusercontent.com/133020/37001078-5f1983fc-2093-11e8-9add-89a233f89bf2.png">

## Images
- When adding images by URL, make sure to **use `https://` prefixes** because `http://` prefixes will be blocked by some browsers (showing no image). To avoid this issue altogether, it is best to use `//url/to/image.jpg` (without either `http:` or `https:`) since the browser will default to using `https`.

## Blockquotes / Quotations

**Blockquotes should only contain text** (no images or other extraneous elements) and they should follow the pattern below. Use the `q` tag to wrap the quoted text and a `p` tag to wrap the attribution. Notice the absence of “” in the quote (they are added automatically by the browser to texts wrapped by the `q` tag):

```html
<blockquote>
  <q>I was born in slavery in the state of Georgia, my parents having belonged to a
  Cherokee Indian of the name of George Sanders...</q>
  <p>— Eliza Whitmire, a formerly enslaved woman</p>
</blockquote>
```
## Tables

### Schedules

Schedule tables should have `class="schedule"` applied to them and follow the pattern below. Notice the use of `th` for the time slot. Use `rowspan` as necessary, for example when a time slot occupies multiple talks or events:

```html
<table class="schedule">
  <tbody>
    <tr>
      <th>8:15 - 9:00 a.m.</th>
      <td>Check In</td>
    </tr>
    <tr>
      <th rowspan="2">9:00 - 10:30 a.m.</td>
      <td>
        <strong>Welcome</strong>, Jeff Steely, Dean of Libraries, Georgia State University
        <strong>Introductions</strong>
        <strong>Address from DPLA’s Executive Director</strong>, John Bracken
      </td>
    </tr>
    <tr>
      <td>
        <strong>Member Network Meeting</strong> (all attendees welcome, agenda forthcoming)
      </td>
    </tr>
  </tbody>
</table>
```

### Locations in schedules

When indicating locations in schedules, wrap the location text with a `span` of class `location` like so:

```html
<span class="location">Location: Exhibition Hall, 8th Floor</span>
```

Locations will look something like this:

<img width="276" alt="image" src="https://user-images.githubusercontent.com/133020/37294568-72c6db08-25ec-11e8-8fd5-588fd4107a69.png">

## Lists

### Basic Lists

Lists are *not* indented, as can be seen in the secondary navigation (the bullet is left from the edge of the text):

<img width="319" alt="image" src="https://user-images.githubusercontent.com/133020/36873661-1f022b58-1d77-11e8-99de-d9511fe4d1b8.png">

Nested lists *are* indented relative to their parent:

<img width="319" alt="image" src="https://user-images.githubusercontent.com/133020/36874912-c57f7144-1d7b-11e8-9b7e-7d3f496447cb.png">

This happens automatically throughout the websites. An example of nested lists can be seen in [this page](https://pro.dp.la/education/national-history-day).

### Lists of lists

There are two kinds of lists of lists: grid-like and columnar. The grid-like list will read, for sighted users, from left to right, top to bottom, while the columnar list will read top to bottom, left to right, in three columns. In most cases the columnar list will be more “compact” but, if they are very long, will require sighted users more scrolling up and down.

#### Grid-like Lists

When producing very long and nested lists (as in [this page](https://pro.dp.la/community-reps/meet-the-reps)) it may be a good idea to use a grid-like list. To do so just add `class="grid"` to the main `ul`:

```html
<ul class="grid">
  <li>
    <strong>Alabama</strong>
    <ul>
      <li>Maiben Beard</li>
      <li>Laura Gentry</li>
    </ul>
  </li>
  <li>
    <strong>California</strong>
    <ul>
      <li>Krystal Boehlert</li>
      <li>K.E. Hones</li>
      <li>Kelly Riddle</li>
      <li>Andy Rutkowski</li>
      <li>Sonja Sekely-Rowland</li>
      <li>Stacy R. Williams</li>
    </ul>
  </li>
  <li>
    <strong>Colorado</strong>
    <ul>
      <li>Tiffany Clendenin</li>
    </ul>
  </li>
</ul>
```

Grid-like lists will look something like this:

<img width="601" alt="image" src="https://user-images.githubusercontent.com/133020/36917460-e21917f2-1e24-11e8-907a-4b17570fd616.png">

#### Columnar Lists

The markup for these lists is exactly the same as for [grid-like lists](#grid-like-lists) but with `class="column"` instead and will look something like this:

<img width="614" alt="image" src="https://user-images.githubusercontent.com/133020/36998227-2dacec22-208a-11e8-8129-f723e37d822d.png">

### Collapsed Lists
Collapsed lists can be used when lists are very long and more generic (e.g.: lists of names as in [this page](https://pro.dp.la/community-reps/meet-the-reps)). To do so just add `class="collapsed"` to the main `ul`:

```html
<ul class="collapsed">
  <li>Yasmine Abou-El-Kheir</li>
  <li>Andrew Adler</li>
  <li>Lauren Ajamie</li>
</ul>
```

Collapsed lists will look something like this:

<img width="608" alt="image" src="https://user-images.githubusercontent.com/133020/36918749-e5d9f48e-1e28-11e8-99ae-dc4e9ac8a7f0.png">

