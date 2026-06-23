Be sure to check [[Build]] for generic instructions.

> If all you want to do is run EmptyEpsilon on a Chromebook:
> * If it supports running Android apps, it might be easier to just [install and run the Android build](https://daid.github.io/EmptyEpsilon/#tabs=5).
> * If it supports the Crostini Linux compatibility layer, it might be easier to just [setup Flatpak](https://flatpak.org/setup/Chrome%20OS) and install EmptyEpsilon from [FlatHub](https://flathub.org/apps/io.github.daid.EmptyEpsilon).

**Current as of 2023-01-07 on ChromeOS latest**

## Requirements

You can build and run EmptyEpsilon on a ChromeOS device if it supports the [Linux development environment](https://sites.google.com/a/chromium.org/dev/chromium-os/chrome-os-systems-supporting-linux). This includes devices using Intel, AMD, or ARM processors.

If it does, then you must first [set up Linux on your ChromeOS device](https://support.google.com/chromebook/answer/9145439?hl=en):

1. Open the Settings app.
1. Under the Advanced settings heading, select Developers.
1. If "Linux development environment" is an option, select "Turn on".
1. Follow the instructions in the window that appears.

You should now have a Terminal app that loads a Debian 10 (Buster) environment.

## Build latest version

Follow the instructions in [Build\Linux\Debian](https://github.com/daid/EmptyEpsilon/wiki/Build-%E2%80%90-Linux-%E2%80%90-Debian).

## Troubleshooting

To use the ChromeOS device as an EmptyEpsilon server, you must [set up port forwarding](https://chromeos.dev/en/web-environment/port-forwarding) on it.

1. Start the Linux development environment by opening the Terminal app and selecting `penguin`.
1. Open the Settings app.
1. Under the Advanced settings heading, select Developers.
1. Select "Linux development environment".
1. Follow the instructions in the window that appears.
1. Select "Port forwarding".
1. Add forwards for the server port (35666 by default) for both TCP and UDP. Make sure the new ports are toggled on to enable forwarding.

The IP address displayed in the EmptyEpsilon interface won't be correct for clients. Use the IP address in your "Network" settings instead.

1. Open the Settings app.
1. Select "Network".
1. Select the network your device is connected to.

The device's actual IP address is listed on this screen.