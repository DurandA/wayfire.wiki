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

Export `WF_PREFIX`, `PATH` and `PKG_CONFIG_PATH` variables in _~/.profile_:
```sh
export WF_PREFIX=/opt/wayfire
export PATH=$WF_PREFIX/bin:$PATH
export PKG_CONFIG_PATH=$WF_PREFIX/lib/pkgconfig:$WF_PREFIX/share/pkgconfig:$WF_PREFIX/lib/x86_64-linux-gnu/pkgconfig
```

Reload _~/.profile_.
```sh
source ~/.profile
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

### Wayland
```sh
cd ~/src
git clone https://gitlab.freedesktop.org/wayland/wayland
cd wayland && ./autogen.sh --prefix=$WF_PREFIX --disable-documentation && make && make install
```

### Wayland Protocols
```sh
cd ~/src
git clone git://anongit.freedesktop.org/wayland/wayland-protocols
cd wayland-protocols && ./autogen.sh --prefix=$WF_PREFIX && make && make install
```

### LibXCB
```sh
cd ~/src
git clone git://anongit.freedesktop.org/xcb/libxcb
cd libxcb && ./autogen.sh --prefix=$WF_PREFIX && make && make install
```

### wlroots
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

## Create a startup script

Create an empty log file with user permissions.
```sh
sudo touch /var/log/wayfire.log
sudo chown $USER:$USER /var/log/wayfire.log
```

Create a new file in _/usr/local/bin/wayfire_ with the following content:
```sh
#!/bin/bash
 
prefix=/opt/wayfire
log_file=/var/log/wayfire.log
 
export PATH="$prefix"/bin:$PATH
export XDG_DATA_DIRS="$prefix"/share:$XDG_DATA_DIRS
export GTK_THEME=Adwaita:dark
export GDK_BACKEND=wayland
export QT_QPA_PLATFORM=wayland
export LD_LIBRARY_PATH="$prefix"/lib:"$prefix"/lib/x86_64-linux-gnu/
exec "$prefix"/bin/wayfire "$@" &> "$log_file"
```