---
layout: about
title: About
permalink: /

profile:
  align: right
  images: # files in assets/img/; one is shown per visit, alternating on each open or refresh
    - me_1.jpg
    - me_2.jpg
  image_circular: false # crops the image to make it circular
  more_info: > # shown under the photo
    <p>Ph.D. Candidate in <a href='https://cse.ucsd.edu/'>Computer Science and Engineering</a>, UC San Diego</p>

selected_papers: false # the selected papers are shown on the Publications page instead
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 6 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false # set to true to list recent blog posts on this page
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a Ph.D. student in Computer Science and Engineering at UC San Diego, advised by Prof. [Tajana Šimunić Rosing](https://cseweb.ucsd.edu/~trosing/) in the System Energy Efficiency Lab ([SEELab](http://varys.ucsd.edu/)). I work on computer architecture and hardware-software-algorithm co-design for privacy-preserving computing.

Most of my research is about making computation on encrypted data fast enough to be practical. I build accelerators and systems for fully homomorphic encryption (FHE): a unified accelerator for hybrid FHE schemes (UFC, MICRO 2024), in-storage acceleration for large-data FHE applications (FHEIns, DATE 2026, and Rosemary), and encrypted database pattern search (PATHE, ICCAD 2025). More recently I have been working on confidential computing for large language models (MANTLE, DATE 2027). Earlier, I worked on mapping neural networks onto processing-in-memory architectures (OverlaPIM and Fast-OverlaPIM). The papers are on the [publications]({{ '/publications/' | relative_url }}) page.

I spent the summer of 2026 with the Cryptography team at Microsoft Research, and the summer of 2024 at NVIDIA working on GPU architecture simulation for deep learning. Before the Ph.D., I received B.S. degrees in Computer Engineering and Applied Mathematics from UC San Diego in 2023.

Away from research I take photographs and make ceramics; I share both, along with longer notes, on the [blog]({{ '/blog/' | relative_url }}).
