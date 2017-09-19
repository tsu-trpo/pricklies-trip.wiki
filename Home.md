Welcome to the pricklies-trip wiki!

Хак с CMake:
```
##################
echo "Update cmake"
mkdir -p /localfolder/github
pushd /localfolder/github
git clone https://github.com/Kitware/CMake.git
cd CMake
./bootstrap --prefix=~/bin && make && make install
popd
```

После этого добавить в .bashrc:
```
export PATH="~/bin/....:$PATH"
```
