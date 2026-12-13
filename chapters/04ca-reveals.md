---
name: Step-by-step reveals
cover: media/covers/reveal-cover.avif
---

<!-- .slide: class="story lesson" -->

## Reveal one point at a time

Press **Space** twice.

<!-- .element: class="fragment" -->

First, show the **question**.

<!-- .element: class="fragment" -->

Then reveal the **answer**.

Note: Each hidden block is called a fragment. Press Space to show one block at a time in Slides or Presentation view. Scroll view shows everything.


<!-- .slide: class="syntax-pair dense" -->

## Fragments in Markdown

```
<!-- .element: class="fragment" -->

The **question**.

<!-- .element: class="fragment" -->

The **answer**.
```

> <span class="fragment">The **question**.</span>
> 
> <span class="fragment">The **answer**.</span>

Press **Space**. Press again for the answer.

Note: Press again for the answer. Compare the source with the preview.


<!-- .slide: class="syntax-pair " -->

## Choose a reveal for one line

```
<!-- .element: class="fragment typewriter" -->

Watch me type.
```

> <span class="fragment typewriter">Watch me type.</span>

Press **Space**. This line overrides the default effect.

Note: This line overrides the default effect. Compare the source with the preview.


<!-- .slide: class="syntax-pair dense" -->

## Reveal two points together

```
<!-- .element: class="fragment fade-up" data-fragment-index="1" -->

One chapter.

<!-- .element: class="fragment fade-up" data-fragment-index="1" -->

Many talks.
```

> <span class="fragment fade-up" data-fragment-index="1">One chapter.</span>
> 
> <span class="fragment fade-up" data-fragment-index="1">Many talks.</span>

Press **Space**. Matching indexes reveal both lines together.

Note: Matching indexes reveal both lines together. Compare the source with the preview.


<!-- .slide: class="syntax-pair " -->

## Fit text to the slide

```
<!-- .element: class="fragment r-fit-text" -->

# Welcome
```

> # <span class="fragment r-fit-text">Welcome</span>

Press **Space**. The next slide shows the full-size result.

Note: The next slide shows the full-size result. Compare the source with the preview.


<!-- .slide: class="story" -->

<!-- .element: class="fragment r-fit-text" -->

# Welcome

Note: The heading scales to fit the available space. Go back one step to hide it again.
