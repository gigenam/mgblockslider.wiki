[Leer en español](https://github.com/gigenam/mgblockslider/wiki/Inicio)

# Welcome to the MG Block Slider Wiki!

Here you can learn how to use and customize this simple plugin.

## Index

- [First setup](#first-setup)
- [Options](#options)
  - [Slides](#slides)
- [Advanced customization](#advanced-customization)
  - [Thumbnails](#thumbnails)
- [Translations](#translations)

<br>

## First setup

Once you installed and activated, you can go to a page or post or widgets section.
Inside, just add a new block and go to the **multimedia** category, or start
searching for **mg block...**

First thing you will see is a blank block with the option to modify the title
and a **+** icon. The title is important not only for organization, also to add
a unique ID to the slider. With unique names/IDs you can add multiple sliders in
the same content.

After that, it's time to add your first **slide** clicking in the **+** icon.
You can add as many slides as you want, but be careful, too many can impact in
the performance of your site.

After that, it's time to add your first block inside the **slide**. Click on the
**+** icon and select one of the pre-selected blocks to use. What happend, you 
can't find a specific block? Don't worry, you are seeing the _recommended_, but 
to access _any_ block, you can use a **group** or **columns** or any other block
that let you add any children.

Again. You can add as many blocks inside a **slide**, but for images or videos
is recommended one per slide.

Now, if you want to add another **slide**, just click on the parent block and
click on the **+** icon in the bottom right corner.

This thing can be very large and occupy a lot of space in your editor, right? No
problem. That's why are two arrows in the top corners of the main slider block.

The **right arrow** compact all the slides until you touch in one of them to edit.
And compacts it again when you click outside.

The **left arrow** will activate the super compact mode, and you will see only 
the slider title (here comes very handy to add a custom name).

After this first configuration, you can save and check how it looks in your site.
Next Step, options and configurations.

<br>

## Options

You have a slider ready and working. Now it's time to change things to make it a
bit more personal.

Select the main block and go to the **Setting panel** in the right (if you don't
see it, click in the cog icon in the top right corner of the editor).

Now you have a couple of panels. Let's star for top to bottom (excluding help).

<br> 

### Navigations

**Navigation arrows**: Add or remove the previous and next arrows.

**Auto hide arrows**: Show the arrows only when put the mouse cursos over. Or
when you click it on mobiles.

**Vertical arrows**: Allows you to control the orientation of the arrows. can be 
useful if vertical animations are selected. 

**Arrows type**: You can select three. Default, square, and circle.

**Pagination dots**: Add or remove one dot navigation per slide at the bottom.

**Auto hide dots**: Show the dots only when put the mouse cursor over. Or when 
you click it on mobiles.

**Paginations type**: You can select four. Circles, squares, circle with background
and squares with background.

**Floating paginations**: You can add the controls inside the slider.

**Position** (pagination): Select in which part of the slider you want to add the 
controls ( top | right | bottom | left ).

**Thumbnails navigation**: If you have images or videos, you can show a navigation
at the bottom, with little previews for each slide.

**Auto hide thumbs**: Show the thumbs only when put the mouse cursor over. Or
when you click it on mobiles.

**Swipe navigation**: Change the slides with your fingers on touch devices or
with left and right keyboard arrows.

<br> 

### Animations

**Auto start animations**: Start the slide animations after the page is loaded.

**Stop animations on hover**: Stop the animation when put the mouse cursor over.
Or when you click it on mobiles.

**Vertical animations**: By default, the animations runs horizontal. Check this
for vertical animations.

**Animation type**: You can select four animations. Swipe, fade, card, and no
animations (this last one is mostly for accessibility, just change slide instantly).

**Transition type**: You can select the default CSS transitions like linear, ease,
etc. And custom for using `steps()` or `cubic-bezier()`. Learn more about
[here](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-timing-function#syntax)
and check out [cubic-bezier.com](https://cubic-bezier.com/) for easy copy and
paste transitions.

**Duration between slides**: How many seconds you want to wait between slides.
Always make this value bigger than the animation speed.

**Animation speed**: How many seconds the transition will be. Always make this
value lower than the duration between slides.

<br>

### Media

**Pause content when losing focus**: Stop animations when the slider is not visible.
For example, you scroll down enough. In case you have videos with autoplay, this
is going to pause when the slide changes and is no more in focus.

**Wait videos to finish**: Prevent the auto animation when you have videos with
autoplay. It will wait until the video finish and then will change slide.

<br>

### Theme

You can change between white and dark controls.

**Auto minimum height**: All the slides will have the same height. This will
determine by the tallest.

In case you want to add multiple blocks in a single slide with **auto minimum height**
active, first add a **group** block to prevent problems. With this option on, 
every direct child of the slide will have 100% height.

<br>

### Lightbox

**Open content on a lightbox**: You can open the slides in a full screen lightbox.

**How to open the lightbox**: Select how to interact with the slides. Touching in
any place of the current slide, or adding a `+` button. The button is useful when
you have videos, because if you click on the slides, you will play/pause it.

**Navigation arrows**: If you active the navigations, you can cycle though slides
in full screen.

**Show slides counter**: Show a counter on the top lef corner with 
"current slide"/"total slides". Ex: 2/6.

<br>

### Advanced

**Restore everything to default**: Restore all the options to the default values.
Changes will apply after you save.

<br>

## Slides

The slides don't have any custom option If you want to add background, spacing,
etc. Do it in the inner blocks you add.

For example, add a paragraph and set up the custom styles in that block. Want
more separation between the slider and content? Add a group block or similar
and configure the spacing, alignments, etc.

<br>

## Advanced customization

Ok, you tweak every option, but there is something you don't like, or your client
wants something more personal. Let's tweak a bit of CSS to change the arrows, for
example.

If you see the source files, you will find SVG images, but there are used as
background and you can't change the color. `fill` doesn't work. This is a personal
decision so you can modify very easy, you just need to create your images
(in any format), and just add one single line of code.

Lets supposed you have your child theme to make all the modifications and want
custom arrows. Add your image to that theme and in the CSS styles add this:

```css
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__control__arrow {
  /* default styles. */
  background: url("path/to/image.ext") no-repeat center/contain;

  /* only change the image. */
  background-image: url("path/to/image.ext");

  /* add background. */
  background-color: #123456;
}
```

In the case of arrows, by default, the left arrow has a `transform: rotate(180deg)`.
So you can add only one image, but you can change this too:

```css
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__control__arrow--prev {
  transform: rotate(0);
}
```

Simple and easy. No `!important`, touching JavaScript or PHP.

Now, let's say you are an advanced developer in terms of CSS and you feel that this
help was a waste of time, you can see this in half a minute with the Browser 
developer tools. Did you know that you can create your own animations too?

The swipe, fade, and cards animations are all made in CSS. Let me show you with
the swipe (or slide) example, so you can modify as you like.

```css
/** Sorry for the long selectors, is to prevent problems. */

.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__container.is-slide .wp-block-mg-block-slider-slide__prev {
  transform: translate3d(-100%, 0, 0);
}
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__container.is-slide .wp-block-mg-block-slider-slide__next {
  transform: translate3d(100%, 0, 0);
}
```

Just search in the `slider.css` file for:

- `.wp-block-mg-block-slider-slider__container.is-slide`
- `.wp-block-mg-block-slider-slider__container.is-fade`
- `.wp-block-mg-block-slider-slider__container.is-cards`

As you can see, this slider work with three principal classes in terms of transitions.

- You have the current slide (`.wp-block-mg-block-slider-slide__current`)
- the previous slide (`.wp-block-mg-block-slider-slide__prev`)
- and the next slide (`.wp-block-mg-block-slider-slide__next`)

With this three classes you can make all kind of animations. Have fun!

<br>

### Thumbnails

When you add content without images and the [thumbnails](#navigations) navigation
is active, or when you have videos, you'll see a generic preview for each type.
To change it, go to the `img` folder inside the plugin, copy the images `img-thumb.jpg`
and `video-thumb.jpg` and paste them in your theme. Then you just need to add
the next CSS styles:

```css
/** Images */
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__thumbnails .wp-block-mg-block-slider-slider__thumb--img {
  background: url("path/to/img-thumb.jpg") no-repeat center/cover;
}

/** Videos */
.wp-block-mg-block-slider-slider .wp-block-mg-block-slider-slider__thumbnails .wp-block-mg-block-slider-slider__thumb--video {
  background: url("path/to/video-thumb.jpg") no-repeat center/cover;
}
```

<br>

## Translations

There are lots of languages and variations, and you can create your own with a
couple of copy and paste.

To create new translations you need 3 files, 1 for the editor and two for the
front-end site.

Let's start with the editor, the controls. Go to the plugin folder and you will
find a `language` folder. Copy and paste the `mg-block-slider-es_AR-mg-block-slider-slider-editor-script.json`
and change the language code in the name. For example, if you are from Germany:
`mg-block-slider-de_DE-mg-block-slider-slider-editor-script.json`

Then, open the file and change the `lang` attribute in the line 10 with `de_DE`
and all the Spanish strings.

Now for the front end. The easy way to do this is with the application [PoEdit](https://poedit.net).
Open the `mg-block-slider-es_AR.po` and save it with your language code (Again, 
with German, `mg-block-slider-de_DE.po`). Edit all strings and save. After that, 
you need to have another file with `.mo` extension.

Alternative, you can use [Loco Translate](https://wordpress.org/plugins/loco-translate/)
inside your WordPress installation for the `.po` and `.mo` files.