---
layout: post
title: Title of the post
date: 2026-12-01 10:00:00-0800
description: One line that appears under the title in the blog list.
tags: photography
categories: life
thumbnail: assets/img/posts/example-1.jpg # optional small image in the blog list
---

<!--
  TEMPLATE. Files in _drafts/ are never published.
  To use it: copy this file to _posts/, rename it YYYY-MM-DD-short-title.md,
  put the images in assets/img/posts/ (lower-case .jpg or .png), and edit the text.
-->

A paragraph of text. Plain Markdown works: **bold**, _italic_, [links](https://example.com).

One wide image:

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/posts/example-1.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    A caption for the image above.
</div>

Two images side by side:

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/posts/example-2.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/posts/example-3.jpg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>

More text.
