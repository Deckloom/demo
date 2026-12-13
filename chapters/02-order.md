---
name: Reorder chapters
cover: media/covers/sequence.avif
---

<!-- .slide: class="story feature" data-background-image="media/covers/sequence.avif" data-background-opacity="1" data-text-feather="0" -->

# Reorder chapters

Drag chapters into the order you want.

Note: Start with the complete talk. Open Map to move a question ahead of its answer.


<!-- .slide: class="walk replay-images" -->

## Open the chapter map

![Clicking Map in the top bar opens the chapter overview.](media/openmap.avif)

Click **Map** beside the presentation name, or press **O**.

Note: Use Map to see the running order before you start rearranging chapters.


<!-- .slide: class="walk replay-images" -->

## Drag chapters into place

![Move a chapter in the feature tour.](media/order.avif)

Drag a chapter by its handle. Only this presentation changes.

Note: Drag the handle to a gap between chapters. Drop on a chapter instead to nest it. This change only rearranges the feature tour.


<!-- .slide: class="walk replay-images" -->

## New presentation from selection

![Choose two chapters, right-click, name the presentation and locate Save to index](media/newtalk.avif)

**Ctrl-click** chapters, then right-click one of them. Choose **New presentation from selection…**

Note: Use Command-click on Mac. For one chapter, just right-click it. The same shortcut works on chapter headings in the Map. Name the talk, review its order and choose Save to index. It reuses the original Markdown files.


<!-- .slide: class="walk replay-images" -->

## Hide optional chapters

![The optional final chapter moves into Hidden chapters.](media/hide.avif)

Hover over a chapter and click the bin. **Hidden chapters** keeps it available for later.

Note: The file stays on disk. Right-click a hidden chapter and choose Restore to bring it back.

<style>
.card:is(.story,.walk) {container-type:inline-size}
.card.story .paper {width:min(100%,65rem)}
.card.story .content {font-size:clamp(1rem,min(3.35cqw,5.1dvh),2.6rem);line-height:1.35;text-wrap:pretty}
.card.story .content :is(h1,h2) {margin:0 0 .4em;font-size:clamp(1.6rem,min(7.5cqw,10dvh),5.5rem);text-wrap:balance;line-height:1.06}
.card.story .content p {margin:.5em 0;max-width:51ch}
.card.story.photo .paper {text-align:left;margin-top:auto;padding-bottom:3vmin}
.card.story.photo .content h1 {max-width:21ch;text-wrap:balance;font-size:clamp(1.85rem,min(8cqw,10dvh),6.2rem)}
.card.story.photo .content p {font-size:1.08em;max-width:36ch;line-height:1.32}
.card.story.intro .content h1 {font-size:clamp(2.8rem,min(12cqw,16dvh),8.65rem);margin-bottom:.23em;letter-spacing:-.045em}
.card.story.intro .content p {font-size:1.12em;max-width:40ch}
.card.story .content pre {font-size:.89em;background:var(--ink);color:var(--panel);padding:1em;border-radius:.45em;line-height:1.35;margin:.9em 0;white-space:pre-wrap}
.card.story .content pre code {background:none;padding:0}
.card.story.lesson .content p {font-size:1.19em}
.card.story.lesson .content h2 {font-size:clamp(1.4rem,min(6cqw,8dvh),4.6rem)}
.card.walk.exhibit {container-type:size;padding:clamp(10px,2.4vmin,32px);background:var(--panel)}
.reading .card.walk.exhibit{height:100%}
.card.walk.exhibit .paper {width:100%;height:100%;max-width:none;min-height:0}
.card.walk.exhibit .content {height:100%;display:grid;align-content:center;align-items:center;justify-items:center;grid-template-columns:100%;grid-template-rows:auto minmax(0,auto) auto;gap:min(2.5cqh,3cqw)}
.card.walk.exhibit .content h2 {grid-area:1/1;align-self:end;margin:0;text-wrap:balance;font-size:min(7.5cqw,6.6cqh);line-height:1.04;text-align:center;max-width:29ch}
.card.walk.exhibit .content .exhibit-media {grid-area:2/1;width:min(100%,117cqh);aspect-ratio:16/9;margin:0;min-height:0;box-shadow:0 6px 24px #182f211c,0 0 0 1px #18382033;border-radius:8px;overflow:hidden}
.card.walk.exhibit .content .exhibit-media img {width:100%;height:100%;max-height:100%!important;object-fit:contain}
.card.walk.exhibit .content p:last-child {grid-area:3/1;margin:0;max-width:44ch;font-size:min(4.5cqw,4cqh);line-height:1.36;text-align:center;text-wrap:balance}
@container (min-aspect-ratio:1.75) {
.card.walk.exhibit .content {grid-template-columns:26% 71%;grid-template-rows:1fr 1fr;gap:4cqh 3%;padding-inline:1cqw}
.card.walk.exhibit .content .exhibit-media {grid-area:1/2/3/3;width:min(100%,174cqh)}
.card.walk.exhibit .content h2 {text-align:left;justify-self:start;align-self:end;font-size:min(3.55cqw,9.3cqh);line-height:1.06}
.card.walk.exhibit .content p:last-child {grid-area:2/1;text-align:left;justify-self:start;align-self:start;font-size:min(1.82cqw,5cqh);text-wrap:pretty}
}
.card.story:not(.photo) {padding:clamp(12px,3.8vmin,46px) 5vw}
.card.story:not(.photo) .content {font-size:clamp(1rem,min(3.2cqw,4.55dvh),2.3rem)}
.card.story .content pre {margin:.55em 0;padding:.75em}
@media(max-height:520px){.card.story {padding:3vmin 5vmin}.card.story .content{font-size:clamp(.85rem,4.1dvh,1.2rem)}.card.story.photo .paper{margin-block:auto}.card.story .content h2{font-size:min(6cqw,8dvh)}}
@media (max-height:520px) {
 .card.story:not(.photo){padding-block:1.5dvh}
 .card.story:not(.photo) .content{font-size:min(3.9dvh,3.8cqw);line-height:1.19}
 .card.story:not(.photo) .content p{margin-block:.29em}
 .card.story:not(.photo) .content h2{margin-block:0 .2em;font-size:min(6cqw,6.6dvh)}
 .card.story:not(.photo) .content pre{margin-block:.4em;padding:.6em;line-height:1.2}
}
.card.story.intro.photo {background-size:cover,100% auto;background-color:#fbfcf7;container-type:size}
.card.story.intro.photo .paper {margin:auto 0;padding:0;width:48%}
.card.story.intro.photo .content h1 {font-size:min(9.4cqw,17cqh)}
.card.story.intro.photo .content p {font-size:min(3.1cqw,6cqh)}
@container(max-aspect-ratio:1.16){
.card.story.intro.photo .paper {width:100%;margin-top:auto;margin-bottom:3cqh}
.card.story.intro.photo .content h1 {font-size:12cqw}
.card.story.intro.photo .content p {font-size:4.7cqw}
}
@media(max-aspect-ratio:1.05){.card.story.intro.photo{background-size:cover,auto 57%;background-position:right top}}
.card.story.portable .paper {padding-left:24%;position:relative}
.card.story.portable .paper:before {content:".html";position:absolute;left:1%;top:50%;transform:translateY(-50%);width:18%;aspect-ratio:4/5;display:grid;place-items:center;clip-path:polygon(0 0,68% 0,100% 26%,100% 100%,0 100%);background:linear-gradient(#98cca4,#98cca4) right top/32% 26% no-repeat,#163f32;color:#f5faea;font:bold min(3.8cqw,5.6vh) monospace;border-radius:.34em}
.card.story.portable .content h2{font-size:min(6cqw,8dvh)}
.card.story.portable .content p:last-child{color:#59645f;font-size:.81em;font-weight:600;white-space:pre-wrap}
@media(max-width:610px) and (orientation:portrait){
.card.story.portable .paper{padding:9rem 0 0}
.card.story.portable .paper:before{top:0;transform:none;width:6rem;font-size:1.28rem}
.card.story.portable .content h2{font-size:8cqw}
.card.story.portable .content p:last-child{font-size:3.85cqw}
}
@media(max-height:520px){.card.story.photo:not(.intro) .content h1{font-size:min(6cqw,8dvh)}}

.card.story:is(.write,.length){background:radial-gradient(ellipse at top right,#245f50,transparent 65%),#0e342c;color:#f5fff4;--accent:#a7f4c9}
.card.walk.portrait.exhibit .content .exhibit-media{width:min(100%,29cqh);aspect-ratio:390/844}.card.story.write .content pre{background:#09241e;color:#b9ffcf;border:1px solid #609a84;border-left:.3em solid #ffc475;box-shadow:0 10px 24px #001c1830}
.card.story.write .content pre:before{content:"●  ●  ●     slides.md";display:block;color:#ffcd8b;font-size:.57em;margin-bottom:.6em}
.card.story.portable{background:linear-gradient(115deg,#89d5b3,#d6f6d6 65%,#ffe4a9);color:#10372e}
.card.story.reuse{background:#fbfcf7 var(--photo) right center/100% auto no-repeat;color:#f7fff0;--accent:#ffc780}
.card.story.reuse.photo .paper{margin:auto 0;width:48%;padding:0}
.card.story.reuse .content h2{font-size:min(5.2cqw,7.3dvh)}
.card.story.reuse .content p{font-size:.84em}.card.story.reuse .content strong{color:#ffd08c}
.card.story.length .content p{margin-block:1em}
.card.story.length .content strong{color:#abf2be}
.card.story.length .content p:last-child strong{color:#ffd08c}
.card.story.length .content p:after{content:"";display:block;margin-top:.4em;height:1.05em;width:24%;background:linear-gradient(90deg,#abf2be 48%,transparent 48% 52%,#abf2be 52%);border-radius:.12em}
.card.story.length .content p:last-child:after{width:99%;background:linear-gradient(90deg,#ffd08c 92%,transparent 92%) left center/12.5% 100% repeat-x}
@media(max-height:520px){.card.story.length .content p{margin-block:.45em}.card.story.write .content pre:before{display:none}}
@media(max-aspect-ratio:1/1){.card.story.reuse.photo .paper{width:100%;margin:auto 0 0}.card.story.reuse{background-size:auto 50%;background-position:right top}.card.story.reuse .content h2{font-size:7cqw}.card.story.reuse .content p{font-size:1em}}
.card.story.heading-demo .content :is(h1,h2,h3,h4){line-height:1.2;margin:.19em 0;font-weight:700;font-family:inherit}
.card.story.heading-demo .content h1{font-size:min(9cqw,8dvh)}
.card.story.heading-demo .content h2{font-size:min(7cqw,6.6dvh)}
.card.story.heading-demo .content h3{font-size:min(5.8cqw,5.6dvh)}
.card.story.heading-demo .content h4{font-size:min(4.5cqw,4.6dvh)}
.card.story.heading-demo code{color:var(--accent)}
.card.story.fragment-code .content pre{font-size:min(3.55cqw,3dvh);line-height:1.13;margin:.45em 0;white-space:pre-wrap;overflow-wrap:anywhere}
.card.story.fragment-code .content h2{font-size:min(7cqw,6dvh)}
.card.story.feature.photo{background-size:cover,100% auto;background-position:right center;container-type:size}
.card.story.feature.photo .paper{margin:auto 0;width:49%;padding:0}
.card.story.feature.photo .content h1{font-size:min(6.7cqw,14cqh);line-height:1.04}
.card.story.feature.photo .content p{font-size:min(3cqw,7cqh)}
@media(max-aspect-ratio:1/1){
.card.story.feature.photo{background-size:cover,auto 51%;background-position:right top;background-color:#fbfcf7}
.card.story.feature.photo .paper{width:100%;margin:auto 0 4cqh}
.card.story.feature.photo .content h1{font-size:9cqw}
.card.story.feature.photo .content p{font-size:4.7cqw}
}

#viewport .card.story.photo{background-color:#fbfcf7}
#viewport .card{border:0;box-shadow:none;border-radius:0}
.card:is(.story,.walk){background-color:#fbfcf7;color:#122d26;box-shadow:none}
.card:is(.story,.walk):not(.photo){background:#fbfcf7}
.card:is(.story,.walk) .content,.card.story.photo .content{color:#122d26;--accent:#147755;--bold-color:#147755;font-family:Arial,sans-serif;text-shadow:none}
.card:is(.story,.walk) .content :is(h1,h2,h3,h4){font-family:Arial,sans-serif;letter-spacing:-.04em;color:#122d26;text-shadow:none}
.card:is(.story,.walk) .content p{color:#395a50;text-shadow:none}
.card.story .content p strong{color:#147755}
.card.story .content pre,.card.story.write .content pre{background:#edf4ee;color:#153a30;box-shadow:none;border:0}
.card.story.write .content pre:before{color:#417468}
.card.story.length .content p:after{background:linear-gradient(90deg,#15805e 48%,transparent 48%) left center/50% 100% repeat-x}
.card.story.length .content p:last-child:after{background:linear-gradient(90deg,#15805e 92%,transparent 92%) left center/12.5% 100% repeat-x}
.card.walk.exhibit .content .exhibit-media{box-shadow:0 12px 30px #172e3526,0 0 0 1px #bfd4c8}
@container(min-aspect-ratio:1.45){
.card.walk.exhibit .content{grid-template-columns:34% 63%;grid-template-rows:1fr 1fr;gap:3cqh 3%;padding-inline:1cqw}
.card.walk.exhibit .content .exhibit-media{grid-area:1/2/3/3;width:min(100%,165cqh)}
.card.walk.exhibit .content h2{justify-self:start;align-self:end;text-align:left;font-size:min(4.5cqw,8cqh)}
.card.walk.exhibit .content p:last-child{grid-area:2/1;text-align:left;justify-self:start;align-self:start;font-size:min(2.2cqw,4.7cqh)}
}

.card.syntax-pair{container-type:size;background:#f8faf4;border:0;color:#173b31;padding:3vmin;font-family:Arial,sans-serif}
.reading .card.syntax-pair{height:100%}
.card.syntax-pair .paper{width:100%;height:100%;max-width:none}
.card.syntax-pair .content{display:grid;height:100%;grid-template-columns:repeat(2,minmax(0,1fr));grid-template-rows:auto minmax(0,1fr) auto;gap:3cqh 2cqw;text-align:left}
.card.syntax-pair .content>h2,.card.syntax-pair .content>p{grid-column:1/-1;margin:0;font:700 min(5cqw,9cqh)/1.1 Arial}
.card.syntax-pair .content>p{font:400 min(2.4cqw,5cqh)/1.2 Arial}
.card.syntax-pair .content>:is(pre,blockquote){position:relative;display:flex;flex-direction:column;justify-content:center;min-height:0;margin:0;border:1px solid #c8dcd1;background:white;border-radius:1.6cqw;padding:10cqh 2cqw 2cqh;color:#173b31;font-style:normal;gap:1cqh}
.card.syntax-pair .content>pre{background:#e2efe8}
.card.syntax-pair pre code{font:500 min(2cqw,4cqh)/1.3 monospace;white-space:pre-wrap;overflow-wrap:anywhere;background:none;padding:0;color:inherit}
.card.syntax-pair.dense pre code{font-size:min(1.61cqw,3.3cqh)}
.card.syntax-pair .content>:is(pre,blockquote):before{content:"MARKDOWN";position:absolute;top:3cqh;left:2cqw;font:700 min(1.6cqw,3.5cqh) Arial;letter-spacing:.13em;color:#356955}
.card.syntax-pair .content>blockquote:before{content:"PREVIEW"}
.card.syntax-pair blockquote :is(h1,h2,h3,h4,p){margin:0;font:700 min(4.5cqw,9cqh)/1.15 Arial}
.card.syntax-pair blockquote .r-fit-text{max-width:100%;font-size:min(9cqw,17cqh)!important}
.card.syntax-pair blockquote h2{font-size:min(3.7cqw,7cqh)}
.card.syntax-pair blockquote h3{font-size:min(3cqw,6cqh)}
.card.syntax-pair blockquote h4{font-size:min(2.4cqw,5cqh)}
.card.syntax-pair blockquote p{font:400 min(3cqw,6cqh)/1.25 Arial}
.card.syntax-pair.media-pair .content>blockquote{flex-direction:row;align-items:center}
.card.media-pair blockquote p{width:48%;height:100%;min-height:0;display:flex;align-items:center}
.card.media-pair blockquote :is(img,video){width:100%!important;height:100%!important;max-height:100%!important;display:block;margin:0!important;object-fit:contain}
@container(max-aspect-ratio:1/1){
.card.syntax-pair .content{grid-template-columns:100%;grid-template-rows:auto 1fr 1fr auto;gap:1.4cqh}
.card.syntax-pair .content>:is(pre,blockquote){padding:5cqh 4cqw 1cqh}
.card.syntax-pair .content>:is(pre,blockquote):before{font-size:3cqw;top:1.5cqh;left:4cqw}
.card.syntax-pair .content>h2{font-size:7cqw}
.card.syntax-pair .content>p{font-size:4cqw}
.card.syntax-pair pre code{font-size:min(4cqw,2.7cqh)}
.card.syntax-pair.dense pre code{font-size:min(3.3cqw,2.15cqh)}
.card.syntax-pair blockquote p{font-size:5cqw}
}

.card.chapter-name .chapter-label{font:600 .58em Arial;text-transform:uppercase;letter-spacing:.1em;color:#487362}
.card.chapter-name blockquote strong{display:block;border-radius:.5em;background:#dceddb;color:#18392f;padding:.65em;font-size:.81em}
.card.chapter-name blockquote h1{background:#f5f8ee;text-align:center;padding:.5em;border-radius:.3em}
.card.chapter-name .content>pre:before{content:"MARKDOWN  /  01-intro.md";text-transform:none}
</style>
