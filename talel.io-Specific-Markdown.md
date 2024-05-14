# Articles Images Slider

Include article images as part of an image slider by wrapping the Markdown syntax for images in a `div` with a `class` attribute set to `gallery` and a `markdown` attribute set to `1`.

The backend Markdown parser will keep the `div` element while still parsing the Markdown as HTML. The `gallery` class name ensures that the frontend `Article` component parses the HTML for rendering in the `ImageSlider` component.

```markdown
<div class="gallery" markdown="1">

![Image 1](URL for image 1)

![Image 2](URL for image 2)

![Image 3](URL for image 3)

</div>
```
