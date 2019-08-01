1. If the icons are exported from Sketch, open them in illustrator, expand all shapes and clean up the groups so that structure remains minimal
2. Open the icons with a code editor 
3. Remove the fill from the shapes that wants to be colored via css (if there is any)
4. Move the classes inside the <style> tag to be inlined in their respective elements
5. In the command line run 'npm run icons' to be added cleaned and added in the sprite
6. Check that they look good in the styleguide and publish it