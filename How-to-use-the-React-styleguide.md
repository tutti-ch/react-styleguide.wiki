### Steps:

1- Checkout styleguide from GitHub (https://github.com/tutti-ch/react-styleguide)

2- Install it using command
   `npm install`

3- Run it using command
   `npm run dev`

4- Commit and push

5- Publish it running `npm run dist:publish`

6- Go to the react branch and update the version using `npm update tutti-ch-styleguide`. Note: this updates one version at a time. If needs to be updated more than one needs to be done manually (ask Javas / Marcello)

7- Commit and push in the react branch.
   
To add new icons and recompile, stop server and `npm run dev`. `npm run dist:publish`.

To find location of files; check out the readme file part at the top of the component in the style guide.
The wrappers for the styleguide are in styleguide/components.

### Tip: How to edit styleguide locally without having to push-publish-update all the time

Edit the files in tutti-web/node_modules to get a fast preview. Once finished, copy paste the changes into the styleguide and follow the process explained previously
