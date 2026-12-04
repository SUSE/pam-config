# pam-config

pam-config is a command line utility to maintain the common PAM
configuration files included by most PAM application configuration
files. It can be used to configure a system for different network or
hardware based authentication schemes. pam-config can also
add/adjust/remove other PAM modules and their options.

## Contributing

```bash
sudo zypper install meson ninja gcc gettext-tools libeconf-devel docbook-xsl-stylesheets
```

```bash
cd pam-config
meson setup build --prefix=/tmp/pam-config
meson compile -C build
```

