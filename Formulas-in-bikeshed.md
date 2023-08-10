In order to use LaTeX-like formulas you can add the following two lines to your `header.include` file.

```html
<script>
MathJax = {
  tex: {
    tags: "aml"
  },
};
</script>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3.0.1/es5/tex-mml-chtml.js"></script>
```

> The `MathJax` global object configures the MathJax environment. Check out the links bellow to see how you can configure or extend the TeX parser

- https://docs.mathjax.org/en/latest/input/tex/extensions.html
- https://docs.mathjax.org/en/latest/web/configuration.html#configuring-mathjax

Also include the following line in your `<pre>` tag in `index.bs` to be able to include these scripts in the `<head>` tag.

```html
Local Boilerplate: header yes
```

After that you can write your formulas like this:

```
When \(a \ne 0\), there are two solutions to \(ax^2 + bx + c = 0\) and they are
\[x = {-b \pm \sqrt{b^2-4ac} \over 2a}.\]
```

which will render as:

<img width="569" alt="image" src="https://github.com/podborski/AOM-spec-review/assets/40244254/7bc96dfa-ea5a-4ac1-ab85-3af8c49e823e">


Supported TeX commands: https://docs.mathjax.org/en/latest/input/tex/macros/index.html