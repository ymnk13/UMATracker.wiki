#Python + Numpy + Scikit-learn + pandas + Numba
```sh
brew install python3 --framework
brew install pyqt5 --with-python3

brew install llvm
# パスはバージョンに応じて適時書き換えて下さい(.bash_profileに追記すること)
export LLVM_CONFIG=/usr/local/Cellar/llvm/3.5.1/bin/llvm-config

pip3 install llvmlite
pip3 install numpy enum34 funcsigs scipy sklearn pandas
pip3 install numba
```
#VapourSynth
```sh
brew install automake libtool yasm libass ffms2

git clone https://github.com/sekrit-twc/zimg.git
cd zimg
./autogen.sh
./configure --enable-x86simd
make
sudo make install
cd ../

pip3 install cython
git clone https://github.com/vapoursynth/vapoursynth.git
cd vapoursynth
./autogen.sh
./configure
make
sudo make install
python3 setup.py install
```
#OpenCV
```sh
brew install tbb
```
Install CMake.

Then, download OpenCV and configure with CMake.

Check WITH_CUDA, WITH_OPENCL, WITH_OPENCLAMDBLAS and WITH_OPENCLAMDFFT options **OFF**.

Check WITH_TBB option **ON**.

Set Python options as follow.
![](https://c2.staticflickr.com/2/1514/23895962902_b7868e08af_b.jpg)

Press the configure button some times, the output about Python should be as follow.
![](https://c2.staticflickr.com/6/5692/23921435441_cce001a4c9_b.jpg)

```sh
cd opencv-3.1.0/build/
make -j2
sudo make install
```

#Shapely
```sh
brew install geos
pip3 install shapely
```
#Networkx
```sh
pip3 install networkx==1.9.1
```