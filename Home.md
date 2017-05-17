# C++ 14 Basics [![Build Status](https://travis-ci.org/martibayoalemany/cpp14-basics.svg?branch=github)](https://travis-ci.org/martibayoalemany/cpp14-basics) 
A project with some C++14 code basics

The project is cmake based. 
These are some of the commands you might need to install and compile.  

### Builds the project
```
sudo apt-get install clang
sudo apt-get -f install libboost-all-dev libgtest-dev

cmake -rf . // clean
cmake --build . // build 
```

### Update cmake
```
wget https://cmake.org/files/v3.8/cmake-3.8.1.tar.gz
tar xvfz cmake-3.8.1.tar.gz
./bootstrap && make && make install
```
### Builds the project with travis (clang 3.5 and GCC 4.8.5)
```
.travis.yml
```
### Builds the project with docker (clang 3.8 and GCC 7.1.0)
```
docker build docker
```

