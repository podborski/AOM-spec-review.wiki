In order to use LaTeX-like formulas you can add the following lines to the bottom of `footer.include` file.

```html
<script>
MathJax = {
  loader: {
     load: ['[tex]/tagFormat']
  },
  tex: {
    packages: {'[+]': ['tagFormat']},
    tags: "all"
  },
};
</script>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3.0.1/es5/tex-mml-chtml.js"></script>
```

> The `MathJax` global object configures the MathJax environment. Check out the links bellow to see how you can configure or extend the TeX parser

- https://docs.mathjax.org/en/latest/input/tex/extensions.html
- https://docs.mathjax.org/en/latest/web/configuration.html#configuring-mathjax

After that you can write your formulas like this:

```
When \(a \ne 0\), there are two solutions to \(ax^2 + bx + c = 0\) and they are
\[x = {-b \pm \sqrt{b^2-4ac} \over 2a}.\]
```

which will render as:

<img width="824" alt="Screenshot 2023-08-10 at 10 49 24" src="https://github.com/podborski/AOM-spec-review/assets/7467169/b4a8da35-bf0b-4bba-bc9c-063103c1f2cc">


Supported TeX commands: https://docs.mathjax.org/en/latest/input/tex/macros/index.html