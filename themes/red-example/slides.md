<!-- .slide: class="title center" data-background-color="#ee0000" -->

# Presentation title, at most two lines

### Optional subheading

<p class="muted">Presenter name · Role · December 2026</p>

Note:
Title slide: class "title center" and a red background. Use "#151515" for a black one.

---

<!-- .slide: class="divider center" -->

<p class="marker">Part 1</p>

## What we'll discuss today

### The four parts of this deck

Note:
Divider: class "divider center". The ## is red, with a short red rule above it.

---

<p class="marker">Content</p>

## Slide title, at most one line

### Optional subheading

A short paragraph that frames the slide. Keep it to one or two lines.

- First point, with a **key word**
- Second point
  - A detail under it
- Third point

Note:
Content slide: ## title, ### red subheading, then a paragraph or bullets.

--

## Headline number

<p class="big">3.2×</p>

<p class="muted">What the number measures, and against what</p>

Note:
Big number: p.big, with a p.muted context line.

--

## A table

| Case | Before | After |
| --- | ---: | ---: |
| Small input | 26.6 µs | 9.4 µs |
| Large input | 48.0 µs | 9.1 µs |
| Worst case | 8.44 ms | 3.89 ms |

Note:
Header has a thick rule; rows are striped. Right-align numeric columns.

--

## Code

```rust
fn main() {
    println!("hello");
}
```

Note:
Code uses the highlight plugin's monokai style.

--

## A flow

<div class="flow">
  <div>Client</div>
  <div class="accent">Filter<small>checks each request</small></div>
  <div class="fragment">Backend</div>
  <div class="off back fragment">Controller<small>proposed</small></div>
</div>

Note:
Flow: div.flow with one div per box; each box draws the arrow that points to it.
Box classes: accent (red), off (dashed, not built yet), back (arrow points left), fragment (appears on the next step, with its arrow).

--

## A quote

> A short quote that makes one point, in the speaker's own words.
>
> — Name, Role

Note:
Blockquote: large text with a red opening mark.

---

<!-- .slide: data-background-color="#292929" -->

<p class="marker">Dark</p>

## The same layouts on a dark slide

### Set data-background-color="#292929"

- Text turns white
- Bullets and big numbers stay red

<p class="big">42</p>

Note:
Any dark data-background-color switches the text to white.

---

<!-- .slide: class="title center" data-background-color="#151515" -->

# Thank you

<p class="muted">Contact or project link</p>
