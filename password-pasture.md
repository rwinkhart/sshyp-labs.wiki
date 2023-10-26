password-pasture is the official GTK4 GUI client for sshyp. password-pasture is targeting mobile Linux usage, such as the PinePhone or Librem 5. 

All testing is done on [postmarketOS](https://postmarketos.org/) w/[Phosh](https://gitlab.gnome.org/World/Phosh/phosh) at 200% scaling on the [PinePhone](https://www.pine64.org/pinephone/) (non-Pro) Beta Edition (Convergence).

password-pasture is currently not in a usable state (many of the buttons in the UI are not even bound to any functions) and is considered highly experimental. 

It has not been updated for compatibility with newer versions of sshyp (last updated for v1.1.x), and as such, all it can successfully do on modern versions is list and synchronize your sshyp entries. Development may continue at a later date, but this is yet undecided.

If you want to help test, clone the repository and use the build.sh script in the [password-pasture directory](https://github.com/rwinkhart/sshyp-labs/tree/main/extensions/password-pasture).