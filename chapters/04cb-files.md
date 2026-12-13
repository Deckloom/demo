---
name: How Deckloom stores your talks
cover: media/covers/files.avif
---

<!-- .slide: class="story feature" data-background-image="media/covers/files.avif" data-background-opacity="1" data-text-feather="0" -->

# Your files stay yours

Deckloom saves chapter order in a separate index file. Your Markdown stays unchanged.

Note: Ordering and hiding chapters changes the presentation. Saving an edit inside a chapter, including a new slide order, does change its Markdown.


<!-- .slide: class="story fragment-code" -->

## One folder, many talks

```
Talks/
  intro.md
  results.md
  questions.md
  media/
    chart.avif
  deckloom-index.md
```

One file per chapter. One shared media folder.

Note: Keep chapter files at the top level. Use relative paths for images and video. Deckloom treats the index as a list of presentations, not another chapter.


<!-- .slide: class="story" -->

## What goes in the index?

**Quick update**　 Intro → Results

**Full talk**　 Intro → Results → Questions

One index remembers both versions. Both read the same results.md.

Note: Deckloom maintains the list of chapters, order, nesting, hidden chapters and settings for each saved talk. Reordering chapters does not move files or duplicate media.


<!-- .slide: class="story" -->

## Save the order, keep the originals

Choose **Save & export → Save presentation as…**

Name the talk and save **deckloom-index.md** beside your chapters.

Reopen the folder to see your talks in the Library.

Note: If the browser downloads the index, put the updated file in the folder under its exact name. Export index also downloads the current collection. Browser storage alone does not travel with the folder.
