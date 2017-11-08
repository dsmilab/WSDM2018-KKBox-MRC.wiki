Without GPU support, it's easy to install as following:

```
conda install -c conda-forge lightgbm
```

***

With GPU support, 
```
git clone --recursive https://github.com/Microsoft/LightGBM.git
cd LightGBM/python-package
sudo python3 setup.py install --gpu
```
If passing 'device': 'gpu' parameter for training model leads to GOMP_4.0 not found error, update GCC as following:
```
conda install libgcc
```

anaconda >= 3.6
libgcc >= 7.2.0

***

For pre-compile, infer from [issue#458](https://github.com/Microsoft/LightGBM/issues/458):
```
git clone --recursive https://github.com/Microsoft/LightGBM
cd LightGBM
mkdir build ; cd build
# if you have installed the NVIDIA OpenGL, please using following instead
sudo cmake -DUSE_GPU=1 -DOpenCL_LIBRARY=/usr/local/cuda-8.0/lib64/libOpenCL.so -DOpenCL_INCLUDE_DIR=/usr/local/cuda-8.0/include/ ..
make -j$(nproc)
cd ..
```