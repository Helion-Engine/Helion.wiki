Different Linux distributions come with different default packages installed, and other config variations.  Thus, it is useful to test Helion across multiple different distributions.

One way to at least test _library compatibility_ is to use containers, so you can host the userland components of multiple different Linux distributions on a single machine without rebooting or needing full-blown VMs.  On Ubuntu-based distributions, the easiest way to do this is with Distrobox, which is a layer that sits on top of Docker or Podman and configures containers to have a high degree of integration with the host--sockets for X11, Wayland, and audio are all accessible from inside the container, allowing it to create UI windows or play sounds.  On other distributions, similar toolkits are available--Fedora offers Toolbox, which does basically the same thing.

At present (September 2025), the following Linux distributions are known to be _testable_ for Helion--you can at least launch the program with audio and video working.  For convenience, I have provided the necessary package-management commands to install the packages required to launch the AppImage build of Helion; you can remove the "fuse" library if you intend to test with the executable directly.  For all of these, my host OS was Kubuntu 25.04.

## Ubuntu 22.04
`sudo apt install fuse libsndfile1 libmpg123-0 libpulse0 libwayland-cursor0 libwayland-egl1 libxkbcommon-x11-0`

## Ubuntu 24.04
`sudo apt install fuse libsndfile1 libmpg123-0 libpulse0`

## Fedora 41
`sudo dnf install fuse libsndfile libao libwayland-cursor libwayland-egl mesa-libEGL`

## Arch
`sudo pacman -Syuu fuse libsndfile libao libxkbcommon`
(Unfortunately, this fails on startup: `OpenTK.Windowing.GraphicsLibraryFramework.GLFWException: EGL: Failed to get EGL display: Success`)