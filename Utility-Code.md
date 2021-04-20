These are a few [python_scripts](https://github.com/sarashs/ring_oscillator_zynq/tree/main/python_scripts) that allow you to make your own constraints for the ROs and SHEs. The idea is to get a `numpy array` and `starting position` as input and place the RO/SHE primitive 6LUTs in accordance with the numpy array. 

Currently, the code does not take care of RO placement on specific types of slices (aka sliceL and sliceM) and only places based on the relative locations of the input numpy array. At this point the user can place the ROs and BTI sensors using these scripts and change them to sliceL/M manually until I find a way to automate that process.

Note that the bitstream and constraint files provided with this repo have takes care of the above issues already.

This page will be completed later