For local development use [yalc](https://github.com/wclr/yalc) which will allow you to install packages to a destination project from your local file system.

Steps:

- `npm i -g yalc` OR `yarn global add yalc` - install yalc globally on your machine
- `yalc publish`- On the source project (eslint-config-ten-speed-react) root directory (where package.json is)
- `yalc add @10speed/eslint-config-ten-speed-react` - on the destination project where you would like to use it
- `yalc update` - on the destination project after you update the `eslint-config-ten-speed-react` and want to debug changes
- `yalc remove --all` - After you're done debugging, to revert to npm hosted packages.

For more advanced techniques read [yalc](https://github.com/wclr/yalc) documentation.

