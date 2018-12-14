1- In React Devtools for Chrome, inspect the element to style.

2 - Look for the component in the src components folder (https://github.com/styleguidist/react-styleguidist/tree/master/src/rsg-components)

3 - Look for the file _component_nameRenderer_ and find the object that has to be styled.

4 -In the styleguide.config.js add a new object named _component_name_ (WITHOUT RENDERER), with a child object named like the one that has to be styled. Add the styles there.

Example:
 
For the element preview-0-61, inspecting with React Devtools we see its under PlaygroundRenderer component, so in styleguide.config.js we add:
Playground: {
preview: {
  position: 'relative !important',
  padding: '50px',
  background: '#f2f2f2'
 }
}

For the elements that are not inside a 'Renderer' element (ie: 'content') we place the styles inside the 'styles' object in the styleguide.config.js file.

https://react-styleguidist.js.org/docs/cookbook.html#how-to-change-styles-of-a-style-guide


### How to use a different component name to be displayed in the sidebar

At the beginning of the component add:

/**

The only true button.
@visibleName This is your new name 🐙 */

