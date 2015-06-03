What are modifiers? They are variations on component layouts.

For example, here is a `.title-group`, rendered without any modifiers:

![Title Group without `modifiers`](https://github.com/makersacademy/components/blob/master/wiki-assets/title-group.png)

Here is a `.title-group` with the `--left` modifier (so the class is `.title-group.title-group--left`):

![Title Group with `--left` modifier](https://github.com/makersacademy/components/blob/master/wiki-assets/title-group--left.png)

Here is a `.title-group` with the `--right` modifier (so the class is `.title-group.title-group--right`):

![Title Group with `--right` modifier](https://github.com/makersacademy/components/blob/master/wiki-assets/title-group--right.png)

### Cool. How do I do that?

When rendering a partial, pass a `modifiers` array (or, if you only have one, just pass a `modifiers` string) containing all the modifiers you wish to apply. For the title groups above:

```erb
<%= partial :"groups/title-group", locals: {
  modifiers: "right" # or "left"
} %>
```

### How does the component know to use the modifier?

Check the `component_classes(component, locals)` helper. As you can see, each modifier adds another class to a component, with the class name `.component-class--modifier`.