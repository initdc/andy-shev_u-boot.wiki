```
sudo apt update

sudo apt install  \
acpica-tools bc bison build-essential  \
device-tree-compiler dfu-util efitools  \
flex gdisk graphviz imagemagick  \
libgnutls28-dev libguestfs-tools  \
liblz4-tool libncurses-dev  \
libpython3-dev libsdl2-dev libssl-dev  \
lz4 lzma lzma-alone openssl pkg-config  \
python3 python3-asteval python3-coverage  \
python3-filelock python3-pkg-resources  \
python3-pycryptodome python3-pyelftools  \
python3-pytest python3-pytest-xdist  \
python3-sphinx-rtd-theme  \
python3-sphinxcontrib.apidoc  \
python3-subunit python3-testtools  \
python3-virtualenv swig uuid-dev

make edison_defconfig
make -j$(nproc) deb-pkg
make -j$(nproc) tar-pkg
```