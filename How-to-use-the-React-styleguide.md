Steps:
1- Checkout styleguide from GitHub (https://github.com/tutti-ch/react-styleguide)

2- Install it using command
  npm install

3- Run it using command
    npm run styleguide-server

4- Before publishing to Github pages
  npm run styleguide-build

5- Commit and push
 
To add new icons and recompile, stop server and run npm install. Then run styleguide-server again.

To find location of files; check out the readme file part at the top of the component in the style guide.
The wrappers for the styleguide are in styleguide/components.
Things to improve in the future:
- Add watcher for the files
