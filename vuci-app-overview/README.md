# Overview Vuci application

This vuci application extends vuci-based fronted with an alternative router dashboard.


## Installation 
Download RutOS SDK/OpenWRT repo.
Make sure that you use vuci frontend framework.
RutOS SDK can be accessed here: [SDK](https://wiki.teltonika-networks.com/view/Software_Development_Kit)

1. `make menuconfig` then `make` (make sure it compiles successfully)
2. Put the vuci-app-component to feed/vuci/applications/
3. Link feed/vuci/applications/vuci-app-component to /packages/feeds/vuci/vuci-app-component 
4. `make menuconfig`
5. Enable application inside menuconfig: menu -> vuci-> applications -> vuci-app-overview
6. `make package/vuci-app-overview/compile`
7. Obtain the ipk file and install on the router.

## Alternate installation 

Prerequisite: needs a router with vuci frontend.

1. Copy `dist/app.js` to router as `/www/views/vuci-app-overview.js`
2. Copy `files/menu.json` to router as `/usr/share/vuci/menu.d/vuci-app-overview.json`

## Building

Requires RutOS SDK. 
Navigate to feed/vuci/build-app.
Place the `*.vue` files in `src/` folder under build-app.

<code>
npm install
npm run build
</code>


If successful you will obtain built application as library in `dist/app.common.js`.

If you want application in an `ipk` package format, then make sure you have vuci application under with latest build under `feed/vuci/applications/vuci-app-overview` and menuconfig configured (see installation section). Then leverage sdk by running  `make package/vuci-app-overview/compile`. Package will be found under build directory.


## Note

In order for vuci application to remeber card layout order and display, an `/etc/config/vuci_overview_task` need to be created.

To do so simply log into the router (or get shell access another way) and run following command as root:

<code>
touch /etc/config/vuci_overview_task
</code>

## Result

![Overview Screenshot](screenshots/overview.png)

