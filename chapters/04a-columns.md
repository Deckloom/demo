---
name: Side by side in Markdown
cover: media/covers/columns.avif
---

<!-- .slide: class="story feature" data-background-image="media/covers/columns.avif" data-background-opacity="1" data-text-feather="0" -->

# Side by side in Markdown

Compare two ideas on one slide.

Note: One short comment separates the columns. You can use it in a regular Markdown editor.


<!-- .slide: class="syntax-pair column-example" -->

## One comment starts a new column

```markdown
## 5 minutes
Show the idea.

<!-- column -->

## 30 minutes
Try it together.
```

<!-- .element: class="fragment" -->

<blockquote><div><h2>5 minutes</h2><p>Show the idea.</p></div><div><h2>30 minutes</h2><p>Try it together.</p></div></blockquote>

Press **Space** to see the result. Add another `<!-- column -->` for a third column.

Note: Leave one blank line on each side of the comment. The next slide uses the separator directly.


## 5 minutes

Show the idea.

**Press Space** to compare.

<!-- column -->

<!-- .element: class="fragment" data-fragment-index="1" -->

## 30 minutes

<!-- .element: class="fragment" data-fragment-index="1" -->

Try it together.

Note: Both lines on the right share a fragment index. Open Edit to see how they appear together.


## The Map

![Map with chapter previews](media/imwide.avif)

<!-- column -->

## A chapter in motion

![Moving a chapter across the Map](media/map.webm)

Note: The left column holds a still image and the right plays a video. Swap the Markdown blocks to switch sides. Narrow screens stack them in reading order.


## Write

Start with **one idea**.

<!-- column -->

## Arrange

Add `<!-- column -->` between ideas.

<!-- column -->

## Present

Resize the window to see the layout adapt.

Note: This slide uses two separators. The columns wrap when space runs out. Each column can contain headings, lists, media and fragments.

<style>
.card.column-example .content>blockquote{display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:2cqw}
.card.column-example blockquote h2{color:#147755;font-size:min(3cqw,5.5cqh)}
.card.column-example blockquote p{font-size:min(2.35cqw,4.8cqh);margin-top:.6em}
@media(max-aspect-ratio:1/1){
.card.column-example blockquote h2{font-size:5.2cqw}
.card.column-example blockquote p{font-size:4.2cqw}
}
</style>
