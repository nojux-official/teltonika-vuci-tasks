## Description
It manipulates /etc/config/vuci_components_task file inside a router. The goal is to understand how to leverage Vuci components and interact with configs.

## Installation 
Download RutOS SDK/OpenWRT repo.
Make sure that you use vuci frontend framework .

1. Put the vuci-app-component to feed/vuci/applications/
2. Link feed/vuci/applications/vuci-app-component to /packages/feeds/vuci/vuci-app-component 
3. `make menuconfig`
4. Enable application inside menuconfig: menu -> vuci-> applications -> vuci-app-components
5. `make package/vuci-app-components/compile`
6. Obtain the ipk file and install on the router.

## Usage

Make sure that `/etc/config/vuci_components_task` exists on the router (can be empty).

Open router configuration page, usually at `http://192.168.1.1`.
Application can be accessed from the drawer under `examples -> components` if installation performed correctly.

## Screenshots


![Interfaces Screenshot](screenshots/interfaces.png)


![Interfaces Modal Screenshot](screenshots/modal.png)

