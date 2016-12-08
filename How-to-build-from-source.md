On a 64bit Ubuntu 6.04 LTS machine:

1. sudo apt-get update
2. sudo apt-get upgrade
3. sudo apt-get install git libboost-all-dev cmake g++ libdb++-dev libssl-dev libncurses-dev libreadline-dev doxygen autoconf
4. git clone https://github.com/moonstonedac/moonstone

5. mkdir build
6. cd build
7. cmake ..
8. make