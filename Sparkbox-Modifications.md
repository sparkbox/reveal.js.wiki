All slides are written via Markdown and stored in the `/markdown` directory. 

Once a markdown file is added, go ahead and add it to the [`Gruntfile.coffee` concat task](https://github.com/sparkbox/reveal.js/blob/master/Gruntfile.coffee).


A typical markdown slide looks like this:

```markdown
<!-- .slide: data-background="#1e1e1e" -->

# Productivity Strain

- The best time to create a shortcut for an obtuse task is the moment you imagine that it could be faster. <!-- .element: class="fragment" -->
- It's probably billable time. <!-- .element: class="fragment" -->
- Hone your skills. <!-- .element: class="fragment" -->
```

A few important things about our slides:

- The line number for the opening comment (`<!-- .slide: -->`) is significant. `ln. 2` will make the slide a new slide to the right, `ln. 1` will make a new slide vertically.
- `data-background` controls the background color of the slide. To match our Sparkbox theme use `#50b7c5` for a blue background and `#1e1e1e` for a black background. Both of these colors also trigger reveal.js's `.has-light-background` or `.has-dark-background` detection.
- Using inline styles like `<!-- .element: style="font-family: Courier" -->` is the best way to fine tune an individual line in your markdown.
- The class `.footer-line` (`# Traditional Pain <!-- .element: class="footer-line" -->`) will add a "footer" to a slide. The content of that footer can be changed in [`css/theme/source/sparkbox.scss`](https://github.com/sparkbox/reveal.js/tree/master/css/theme/source/sparkbox.scss).

Additionally, adding the option `outline: true` to [`index.html`](https://github.com/sparkbox/reveal.js/blob/master/index.html) will outline the actual dimensions of your presentation.
