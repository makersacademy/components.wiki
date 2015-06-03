Like [modifiers](https://github.com/makersacademy/components/wiki/Modifiers), Parents affect the layout of components. Unlike modifiers, which affect a component directly, `parent` affects the layout of descendants from a particular component.

For example, here is a `slider` component, containing `media-component` components:

![media-component with a parent of slider](https://github.com/makersacademy/components/blob/master/wiki-assets/slider__media-component.png)

Here, the `media-component` is laid out differently. Instead of the image taking up 31.8% of the width of the block, and the title area taking up 68.2%, the ratio is reversed. Likewise, a `title-group` normally limits the max-width of a `blockquote` atom to 29em - here the limit has been removed.

This is happening because the `media-component` knows that the `slider` is its parent. When rendering the `media-component` within the `slider`, this happened:

```erb
<%= partial :"templates/media-component", locals: {
  parent: "slider"
} %>
```

This will give the `media-component` an extra BEM class of `slider__media-component`. This class is used to lay out the `media-component` when (and only when) it is the direct descendant of a `slider`.

##### How does this happen?

Again, take a look at the `component_classes(component, locals)` helper method. If the `locals` include a `parent` key, it will create an extra class, in the form `.parent-component__rendered-component`.

##### Some caveats

Since all components set the value of `component` in the first line of their ERB, like this:

```erb
<% component = "component-name" # the first line of any component ERB %>
```

It is common for the `parent` key of the `locals` passed to descendant components to follow the form:

```erb
<%= partial :"templates/media-component", locals: {
  parent: component # This was already declared in line 1
} %>
```