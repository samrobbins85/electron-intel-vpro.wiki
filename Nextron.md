This application is built with [Nextron](https://github.com/saltyshiomix/nextron) this allows for using [Next.js](https://nextjs.org/) within an [Electron](https://www.electronjs.org/) application. 

You can find the commands for running and building in the `package.json` file. To start a development server run `nextron` and to build the application run `nextron build`. 

The configuration for the electron build is found in `electron-builder.yml`, the details as to how to configure it can be found [here](https://www.electron.build/). The important keys to note here are under `win` and `extraFiles`

## win

The details for this section can be found [here](https://www.electron.build/configuration/win) the `target` key determines how the application is built. I have decided to choose "portable" so it doesn't install on the user's computer, but this can be changed. The publish key is related to the CI/CD features covered in the **action electron builder** section of this documentation.

## extraFiles
This allows for bundling additional files in the application. This is important as this program relies on the `PlatformDiscovery.exe` file, so it can all be bundled in one application.


