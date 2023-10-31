| Section 03 Info | |
| :--- | ----------- |
| Meeting Time   | Tues 9:30am - 12:00pm EST |
| Location   | Room 408 |
| Contact | [ellen.nickles@nyu.edu](mailto:ellen.nickles@nyu.edu)<br>On weekdays I aim to respond within 24 hours |
| Student Hours  | Mon 1:00pm – 3:00pm Zoom<br>Tue 1:00pm – 3:00pm Zoom or In person (Coding Lab)<br>[Sign up here](https://calendar.google.com/calendar/selfsched?sstoken=UUJBXzVpUFp3azhlfGRlZmF1bHR8MDk4NDA1OWMzNzEyMThhZjVkMTgzYWI3YmUxMWNmY2M)|
| Support | [Resident office hours](https://itp.nyu.edu/help/office-hours/) (schedule) <br>[The Coding Lab](https://codinglab.itp.io/) (schedule or drop-in help)<br>[How to ask code-related questions: examples](https://github.com/ITPNYU/ICM-2021-Code/wiki/Example-Questions) | 
| Additional Materials  | [Submit creative assignments](https://forms.gle/S9tmvpGnukQ2TszW7)<br>[Assignment responses](https://docs.google.com/spreadsheets/d/1F9BnjuL5E5pQlCdC39Edf3TqifXJjRpuKlkNkJkvu1c/edit?resourcekey#gid=389962032)<br>[Our Miro board](https://tinyurl.com/icm23-on-miro)<br>[Course syllabus](https://github.com/ITPNYU/ICM-2023-Code)<br>p5.js [Reference](https://p5js.org/reference/) / [Web Editor](https://editor.p5js.org/)<br>The Coding Train's [Intro to p5.js](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)<br>Allison Parrish’s [Creative Coding Notes](https://creative-coding.decontextualize.com/)<br>xin xin's [Intro to p5.js](https://www.youtube.com/playlist?list=PLT233rQkMw761t_nQ_6GkejNT1g3Ew4PU)<br>Qtv's [Creative Coding tutorials in Chinese](https://www.youtube.com/channel/UCzMs9qg50AW2LEpLDzHT5NA/videos) ([also on bilibili](https://space.bilibili.com/442343394))<br>[HappyCoding.io](https://happycoding.io/)

## Contents

- [About Our
  Course](https://github.com/ITPNYU/ICM-2023-Media/wiki/Homework-Ellen/#about-our-course)
- [Week 8 • Oct 31 • Images, Pixels, Color](https://github.com/ITPNYU/ICM-2023-Media/wiki/Homework-Ellen#week-8--oct-31--images-pixels-color)
- Week 9 • Nov 7 • Video and Body Point Estimation
- Week 10 • Nov 14 • Sound
- Week 11 • Nov 21 • Some Text, Mostly Data
- Week 12 • Nov 28 • Final Project Proposals
- Week 13 • Dec 5 • Final Project User Testing
- Week 14 • Dec 12 • Final Project Presentations

## About Our Course

### Goals

Upon completion of the second half of the ICM course, Media, we will be able to:

- apply fundamental programming concepts to generate and manipulate media
  including images, video, sound, text, and data.
- experiment with media-specific, computational techniques and apply them to our
  creative work.

### Format

ICM Media is a seven-week course that meets once a week in person at the scheduled time. We will have assignments to do before each class, and these assignments will build towards a final exercise to share at the end of the seven weeks.

This course embraces an active-learning approach with the belief that programming is best understood by doing. In keeping with this approach, class time will be structured as a workshop and seminar instead of a lecture, relying heavily on group discussion and participation. Weekly tutorials before class sessions will introduce computational media topics. During class, supplemental code examples will be presented and discussed before hands-on work together. Time will also be allotted to share our weekly assignments. Examples and assignments will iteratively build upon lessons learned in preceding classes.  

I encourage you to reach out to me outside of class to ask questions, share ideas/feedback, and discuss topics in detail.

### Weekly Assignment Guidelines

All assignments will be posted on this page, and all are required. Unless otherwise stated, assignments are **due the night before class** so that I have a chance to review your questions before we meet. All assignments are expected to be submitted by the stated deadline. If you anticipate any challenges meeting the deadline, please reach out to me so that we can consider your options together.

#### Reading and Video Tutorials

Before class, read and/or watch the assigned tutorials about computational media topics and programming techniques to practice together when we meet in class.

#### Weekly Worksheet

There are worksheets* (linked below) to practice techniques introduced in this course. You are expected to add links to your p5 sketches directly in these documents.

#### Creative Assignments and Documentation

There are also open-ended exercises to explore the topics for creative expression. You are expected to document your process, include a link to your p5 sketch, and answer these questions:

- What did you do?
- What worked?
- What didn’t work, and what steps did you take to try to solve the issue?
- Did any code-related questions come up for you?
- Be sure to
  [cite](https://github.com/ITPNYU/ICM-2023-Media#statement-of-academic-integrity)
  (link to) any sources that you used.

Submit these assignments using [our homework form](https://forms.gle/S9tmvpGnukQ2TszW7)*.

Here is the spreadsheet with [everyone's responses](https://docs.google.com/spreadsheets/d/1F9BnjuL5E5pQlCdC39Edf3TqifXJjRpuKlkNkJkvu1c/edit?resourcekey#gid=389962032)*.

A big part of learning at ITP is learning from each other. Share your work and in return you'll see everyone else's!

*Log in to your NYU account to access the document.

**If you are struggling with the weekly assignments, put your energy into writing about what didn't work and how you tried to solve it. It is totally okay to vent your frustrations. Document your work to reference later and to help you synthesize what you did and tried to do.

## Week 8 • Oct 31 • Images, Pixels, Color

### In class

- More presentations
- Overview of ICM Media
- Image files
- Objects with images
- Pixel regions
- Pixel manipulation

### Examples

- Syllabus resources
  - [Pixels as Data](https://github.com/ITPNYU/ICM-2023-Media/blob/master/weeks/01_pixels.md)
  - [Computational
    Color](https://github.com/ITPNYU/ICM-2023-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)
- Media resources
  - [Supported media type and formats](https://developer.mozilla.org/en-US/docs/Web/Media/Formats)
  - [Pxhere](https://pxhere.com/) | [Unsplash](https://unsplash.com/) |
    [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page) or your
    own?
- p5 examples
  - Rotating shapes demo series
     - [`translate()`](https://editor.p5js.org/enickles/sketches/iO6eLwHF5)
     - [`translate()` + `rotate()`](https://editor.p5js.org/enickles/sketches/AG1qUgCeq)
     - [`translate()` + `rotate()` + `push()` + `pop()`](https://editor.p5js.org/enickles/sketches/BXOH0Rr2F)
     - [`translate()` + `rotate()` with multicolor squares](https://editor.p5js.org/enickles/sketches/nQ64Yb-kG)
  - [All the ways to create
    images](https://docs.google.com/document/d/13pGhsnoejJ0ul5add8TpQqGbdZdnILw3xBOM_I53yxA/edit)
  - [Getting started with image
    files](https://editor.p5js.org/enickles/sketches/lYPFjCm3Q)
  - [Animating images](https://editor.p5js.org/enickles/sketches/uyKCj60qp)
  - [Objects with the same
    image](https://editor.p5js.org/enickles/sketches/wfByT46nj)
  - [Working with many
    images](https://editor.p5js.org/enickles/sketches/M9zeJDplU)
  - [Pixel and pixel region
    info](https://editor.p5js.org/enickles/sketches/jBVC0nR3O)
  - [Objects of pixel
    regions](https://editor.p5js.org/enickles/sketches/3LnRaojSa)
  - [Demonstrating alpha](https://editor.p5js.org/enickles/sketches/4Of5VFSVk)
  - [Canvas pixel array](https://editor.p5js.org/enickles/sketches/RCv3mcg7m)
  - [Image pixel array - change pixel
    color](https://editor.p5js.org/enickles/sketches/vOAIJ5XyT)
  - [Pixelated image using pixel array - just get pixel
    color](https://editor.p5js.org/enickles/sketches/wz1nTGnbJ)
  - Color (if we have time)
    - [Color functions](https://editor.p5js.org/enickles/sketches/ndi2_RD4_)
    - [Walking color space with HSB and
      mouseX](https://editor.p5js.org/enickles/sketches/cMXkUYa3D)
    - [Simple palette
      generator](https://editor.p5js.org/enickles/sketches/BFv381r6_)
    - [Computational
      color](https://github.com/ITPNYU/ICM-2023-Media/blob/master/weeks/02_pixels.md#examples-for-computational-color)
- Related projects
  - [gämma by p1xelfool](https://feralfile.com/exhibitions/gamma-mev)
  - [Kim Asendorf](https://teh.kim/)
  - [Joiri Minaya’s
    #dominicanwomangooglesearch](http://www.joiriminaya.com/dominicanwomengooglesearch)
  - [Photomontage by Sohei
    Nishino](https://www.nytimes.com/interactive/2021/10/06/magazine/sohei-nishino-waves-photographs.html)*
  - [Four Artworks by Kensuke Koike, Photographs by Tommy Kha for The Myth of
    Asian American
    Identity](https://www.nytimes.com/2021/10/05/magazine/asian-american-identity.html)*
  - [The Constructed Self by Karen
    Navarro](https://www.karennavarroph.com/the-constructed-self)
  - [The Moment We Meet by Hsin-Chien
    Huang](https://www.youtube.com/watch?v=AvHYZO3yKD4)
  - [Joiners by David
    Hockney](https://www.google.com/search?q=David+Hockney%E2%80%99s+%E2%80%9CJoiners%E2%80%9D&client=firefox-b-1-d&source=lnms&tbm=isch&sa=X&ved=2ahUKEwiyz_m4idPsAhVEMt8KHRFxA_kQ_AUoAXoECA4QAw&biw=1304&bih=938)
  - [Garbage Selfie by Jenny Odell](https://www.jennyodell.com/garbage.html)
  - [Pushin' Pusheen Pixels by August
    Luhrs](https://github.com/itpresidents/icm-help-sessions-2020/blob/master/session-06/session-06-example.md)
  - [2D Water Ripple Coding
    Challenge](https://thecodingtrain.com/challenges/102-2d-water-ripple) ([p5
    version by Lisa
    Jamhoury](https://editor.p5js.org/enickles/sketches/fQw37M5rs))
  - First 1/3 of [Coding Train Coding Challenge: Slitscan Time Displacement
    Effect](https://thecodingtrain.com/challenges/164-slitscan) using the
    [`copy()`](https://p5js.org/reference/#/p5.Image/copy) function with images
  - *Free NYTimes subscription via
    [NYU](https://guides.nyu.edu/blog/NYU-Libraries-Launches-Free-Access-to-New-York-Times-and-Wall-Street-Journal)

### Assignment due the night before our next class

- PRACTICE • [Week 8
  Worksheet](https://docs.google.com/document/d/1f0HFWWNNzt9QrELW-fZXIkU_mBpIqoemOQfFJEsbgvc/edit)
- CREATE • PARTS OF A WHOLE
  - Create and/or manipulate an image (or images) using pixel regions and/or
    individual pixels to create an alternative reality than depicted in the
    source image(s). Describe in 1-3 keywords how the result feels different
    from the source image(s). Write a [blog
    post](https://github.com/ITPNYU/ICM-2023-Media/wiki/Homework-Ellen#creative-assignments-and-documentation)
    documenting your process and result. Work with any kind of imagery you want.
    Whatever you choose, you might consider these [elements of a
    photograph](https://github.com/ellennickles/xphoto-s23/blob/main/resources/photograph-elements.md)
    in your computational approach:
    - Techniques and attributes: Light, focus, time, motion, vantage point/point
      of view, framing, cropping, composition
    - Composition: Shape, line, angle, color and tone, pattern, depth, overall
      composition
    - Content: Subject, background, foreground, people, story, mood/feeling,
      symbol/metaphor, style, genre, artist's intention/purpose, meaning
  - Submit on [our homework form](https://forms.gle/S9tmvpGnukQ2TszW7).
- READ
  - [Working with video](https://creative-coding.decontextualize.com/video/)
    tutorial by Allison Parrish
- WATCH
  - [Coding Train Video
    11.1](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig)
    on capturing your webcam ~10min
  - Video with machine learning pose estimation using ml5.js. Please note that a
    new version of the ml5 project is currently underway, but this documentation
    for the earlier version is still a useful introduction to the concepts:
    - Coding Train videos [Beginner's Guide to Machine Learning with
    ml5.js](https://thecodingtrain.com/tracks/ml5js-beginners-guide/ml5/0-introduction/1-introduction)
    and [Pose Estimation with
    PoseNet](https://thecodingtrain.com/tracks/ml5js-beginners-guide/ml5/7-posenet/1-finding-keypoints)
    ~40min
    - Coding Train video [Teachable Machine: Images and
    Snake](https://codingtrain.github.io/website-archive/TeachableMachine/)
    ~30min
    - [A visual and intuitive understanding of deep learning from Octavio
    Good](https://www.youtube.com/watch?v=Oqm9vsf_hvU) (0:00 - 9:40) ~10min
  - (OPTIONAL) [Coding Train: Live Video and createCapture](https://thecodingtrain.com/tracks/pixels/pixels/createCapture)
    on video photo booths, pixel mirrors, painting with pixels, and slit-scan
    video ~1hr 20min
