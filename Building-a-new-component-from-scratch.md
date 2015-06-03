Before setting out to build a new component, challenge the requirement. Building a component requires a lot of design thinking, wireframing, sketching, CSS: it's a non-trivial task. Most importantly, each new component risks watering down the visual and interactive branding guidelines that tie the company's design brand together.

Building a new component is done in these steps:

1. Get the content;
2. Architect the content;
3. Sketch the component using the Content Architecture from 2.;
4. Wireframe the component using Balsamiq;
5. Decide on the YAML for the component;
6. Build the component's ERB (using other components where possible);
7. Build the component's SCSS;
8. Visually test the component (including on mobile devices).

Each of these steps will be covered now.

### 1. Get the content

See [Planning a New Page](https://github.com/makersacademy/main-site/blob/master/planning-pages.md) in the `main-site` repo.

### 2. Architect the content

See [Planning a New Page](https://github.com/makersacademy/main-site/blob/master/planning-pages.md) in the `main-site` repo.

### 3. Sketch the component using the content architecture

See the [Developer Guide](https://github.com/makersacademy/components/blob/master/developer-guide.md)

Now create a ticket for the component, and add your sketch to the ticket as a comment.

### 4. Wireframe the component using Balsamiq

It might seem redundant to wireframe a component you've just sketched - it's not. A wireframe, and wireframe comments, acts as both a sanity check and a guide for your erb and SCSS later down the line.

Go to [the Makers Wireframes](https://makersacademy.mybalsamiq.com/projects/newsitewireframes/grid) and log in. If you are not a member of Makers Academy, you will need to sign up for Balsamiq.

Clone the mockup of a similar component to the one you wish to build. Then edit both the layout and comments for the mockup until it looks right across both desktop and mobile. Use existing comments and the 'callout' element to guide what you comment on, but generally this should include:

- Responsive considerations (how does it reflow for mobile?)
- SCSS suggestions (is it clear there will be padding on this component? Make a note if so! Max-widths?)
- Modifier suggestions (will this component have variations? Make them clear with notes!)

Once you have made a mockup, paste the link to the mockup into the ticket you made at stage 3. You could also paste the mockup image and the mockup notes in there too, in case anyone can't log in to Balsamiq.

### 5. Decide on the YAML for the component

Now that you have a component wireframe and a content architecture, you have a strong idea of which bits of content should go where in the component. Build a yaml file such that you can pass these bits of content into the template you are about to build. 

Prefer consistent naming, and check other components' naming conventions. For example, we try to use `text` for any text-based entities, and `link` for any URLs.

Once you have some proposed yaml, drop it into the ticket you made at stage 3. Other developers will likely have comments about how to modify the yaml you suggest to make it easier to read.

### 6. Build the component ERB

Now you have a wireframe and the yaml, you can build the erb for the component. Where possible, try to use existing components instead of raw HTML - take a look at how other components are built.

When setting up a component's erb file, name it `_component.erb`, where 'component' is your new component's name. Then, put it in either the `templates`, `groups`, or `atoms` directory within the `source/components` directory.

A basic file for a new component should always include:

```erb
<% component = "component-name" # rename this to your component's name %>

<!-- component HTML -->
<element class="<%= component_classes(component, locals) # this will set up all the BEM classes for your component %>" >
  <!-- rather than building whole new bits of HTML, try to re-use pre-existing components -->
  <%= partial :"groups/title-group", locals: { ... } %>
  <%= partial :"groups/cta-group", locals: { ... } %>
</element>
```

Once you have built the component, add the YAML file to :construction: **DIRECTORY WHERE WE ARE PUTTING ALL THE YAMLS???** and fill it with sample, or default, data. This partial will now automatically be rendered in to the [Component Glossary]() :construction:, so you can see it in action and style it there.

Commit the new erb file and update the ticket with your progress.

### 7. Build the component SCSS

Now to style the component. If you have built the component using other partials, much of the work has been done for you. However, there will always be a couple of fixes required.

Make a new `_component.scss` file (where 'component' is the name of your new component) and put it in the `templates`, `groups`, or `atoms` directory within the `source/sass` directory. Now `@include` the file in `screen.scss`.

A component's SCSS file should be structured like this:

```scss
/* Description of the component */
/* Modules:

- Every
- Component
- Variant

*/

.component-class {
  /* --- structure --- */
  /* e.g. widths, paddings */

  /* --- theming --- */
  /* e.g. color, borders -> see _mixins.scss and _variables.scss */

  /* --- mobile --- */
  /* @include respond-to from _mixins.scss */
}

.component-class--modifier {
  /* overrides for .component-class when it has this modifier */
}

.parent-class__component-class {
  /* overrides for .component-class when it is within .parent-class */
}

```

Once you have written the component SCSS, update the ticket and move on.

### 8. Visually test the component

Your component is ready! The last steps are to check:

- The component appears in the Component Glossary;
- The component renders properly at both desktop and mobile widths, and at regular and shallow-screen heights;
- The component's locals (draw from the YAML) appear in the Component Glossary.

You're done! Update the ticket, and submit a PR for review.