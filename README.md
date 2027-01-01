# DOING IT MAJOR 2027, Blood language edition

This is a small native desktop demonstration of the 2027 personal planning dashboard, written in Blood using the native `ui` library.

## What the demo includes

- A 2027 personal command-centre screen.
- A life-vision panel.
- Five interactive priorities with completion switches and a progress bar.
- A savings panel using Zambian Kwacha, with a K60,000 annual target and K1,500 monthly baseline.
- A daily commitment check-in.

The demo keeps its state in memory while the application is running. It does not yet include the browser edition's full data model, persistent local storage, JSON backup and restore, journal, reviews, wishlist, learning plan or business records. Those are follow-on implementation tasks, not features to assume are already present.

## Blood setup

Blood is currently pre-alpha and its syntax and package APIs may change before 1.0. Use the official instructions for your operating system:

https://github.com/anomalyco/blood

The supplied installer command is for macOS and Linux shells. Windows support is experimental and uses a separate PowerShell bootstrap. Check the official Windows guide before installing on Windows.

## Running this example

The source uses Blood's native UI package. The simplest way to inspect and run it is from a Blood checkout that contains the first-party `ui` package:

1. Install Blood and clone `https://github.com/anomalyco/blood`.
2. Copy `main.blood` into `pkg/ui/examples/doing_it_major.blood`.
3. From the Blood repository root, run `blood check ui.doing_it_major`.
4. Run `blood run ui.doing_it_major.main`.

Native UI prerequisites are platform-specific. The official repository currently documents Xcode Command Line Tools 16.3 or newer on macOS. Linux requires Clang 19 or newer, a Vulkan driver, `wgpu-native` v29 in `/usr/local`, and development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig.

## Important verification note

This source was authored against the official Blood native UI checklist example and current Blood language guidance. The Blood compiler is not installed in the file-generation environment, so this source has not been compiled or run here. Run the check and test commands on a supported machine and resolve any version-specific API changes before relying on it.
