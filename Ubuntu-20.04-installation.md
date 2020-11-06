# Install Wayfire on Ubuntu 20.04

Thanks to _Scott Moreau_ for the original [build instructions](http://blog.northfield.ws/wayfire/) for Ubuntu 18.04.

If you want an installation without X Window or alongside another desktop environment, you can use the [minimal iso image](http://archive.ubuntu.com/ubuntu/dists/focal/main/installer-amd64/current/legacy-images/netboot/mini.iso).

## Install dependencies

```sh
sudo apt install git python3-pip pkg-config libwayland-dev autoconf libtool libffi-dev libxml2-dev libegl1-mesa-dev libgles2-mesa-dev libgbm-dev libinput-dev libxkbcommon-dev libpixman-1-dev xutils-dev xcb-proto python3-xcbgen libcairo2-dev libglm-dev libjpeg-dev libgtkmm-3.0-dev xwayland libdrm-dev libgirepository1.0-dev libsystemd-dev policykit-1
```

```sh
pip3 install meson ninja
```

## Export environment variable

Export `WF_PREFIX`, ~`PATH`~ and `PKG_CONFIG_PATH` variables ~in _\~/.profile_~.
```sh
export WF_PREFIX=/opt/wayfire
export PKG_CONFIG_PATH=$WF_PREFIX/lib/pkgconfig:$WF_PREFIX/share/pkgconfig:$WF_PREFIX/lib/x86_64-linux-gnu/pkgconfig
```

## Sound support (optional)

If starting from a minimal Ubuntu, you will most likely want to add dependencies for sound support.
```sh
sudo apt install libasound2-dev
```

Additionally, a lot of applications will require PulseAudio.
```sh
sudo apt install pulseaudio
```

## Create directories

We will install wayfire in _/opt/wayfire_.
```sh
sudo mkdir $WF_PREFIX; sudo chown $USER:$USER $WF_PREFIX
```

Additionally, create a _src_ folder to hold the source code.
```sh
mkdir ~/src
``` 

## Compile dependencies

### ~Wayland~
```sh
cd ~/src
git clone https://gitlab.freedesktop.org/wayland/wayland
cd wayland && ./autogen.sh --prefix=$WF_PREFIX --disable-documentation && make && make install
```

### ~Wayland Protocols~
```sh
cd ~/src
git clone git://anongit.freedesktop.org/wayland/wayland-protocols
cd wayland-protocols && ./autogen.sh --prefix=$WF_PREFIX && make && make install
```

### ~LibXCB~
```sh
cd ~/src
git clone git://anongit.freedesktop.org/xcb/libxcb
cd libxcb && ./autogen.sh --prefix=$WF_PREFIX && make && make install
```

### wlroots
```sh
sudo apt install libx11-xcb-dev libxcb-xinput-dev libxcb-composite0-dev
```

```sh
cd ~/src
git clone https://github.com/swaywm/wlroots
cd wlroots && meson build --prefix=$WF_PREFIX && ninja -C build && ninja -C build install
```

## Widgets requirements (optional)

```sh
sudo apt install upower libpulse-dev
```

## Compile Wayfire

```sh
cd ~/src
git clone https://github.com/WayfireWM/wf-install
cd wf-install && ./install.sh --prefix $WF_PREFIX --stream master --clean
```
Replace `master` with a release tag (e.g. `--stream 0.4.0`) to use a particular version.

## Link startup script

Create a symlink to use the `startwayfire` command in the terminal without its full path.
```sh
sudo ln -s /opt/wayfire/bin/startwayfire /usr/local/bin/startwayfire
```

# Troubleshoot

### The network widget does not show any connection.

Ubuntu 20.04 uses _netplan_ which is configured to use _networkd_. The WayFire network widget only works with NetworkManager. Make sure that the package `network-manager` is installed and edit `/etc/netplan/01-netcfg.yaml`. Replace `networkd` with `NetworkManager` as render:
```
network:
  version: 2
  renderer: NetworkManager
```