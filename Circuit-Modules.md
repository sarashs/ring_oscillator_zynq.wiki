# Over View

The following image shows the block design of the TestChip which consists of ROs, BTI sensors, heater and XADC temperature sensor. All of these are connected to the PS through AXI-Lite peripheral interface.  

![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/block_design.JPG?raw=true)


## Ring Oscillator (RO) IP

This IP is a series of ROs connected to binary counters. An extra binary counter is also connected to the PS 100 MHz clock. The count on the RO binary counters becomes available to the AXI interface at every 10000 count of the clock count. Therefore, the `binary_count_value/1000` is the MHz value of the RO frequency. `binary_count_value` is the value read by the PS through the AXI interface.

The following shows the overall view of the RO IP.

![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/AXI_RO.JPG?raw=true)

This IP can support up to 32 ROs and for more ROs more IPs need to be instantiated.

Note that I am using LUT6 primitives with pin loc constraints (like in the following image) to force the signal path within an inverter to be exactly the same (as much as possible). 

![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/Inverters.JPG?raw=true)

Based on my experiments the above assumption is valid and the ROs are the fastest when the inverter input is connected to A6 (I5).

### Notes on instantiating ROs

Instantiating ROs will result in combinational loop errors which you can address by adding the following line to the constraint file (per loop): 
```html
set_property ALLOW_COMBINATORIAL_LOOPS true [get_nets {design_1_i/Ring_Oscillator/inst/w[0]}] 
```
where you replace w[0] with the net that is causing the error in your case. I have some python scripts that help with that in the utils section.

### Notes on frequency counter

My weird frequency counter can measure from 10 MHz all the way to >500 MHz, using ZYNQ's 100 MHz clock. The design requires that there should be at least 1 ms between each frequency measurement. This is to guarantee measurements for frequencies well bellow 100 MHz and can be decreased if need be. Checkout the [Verilog code](https://github.com/sarashs/ring_oscillator_zynq/blob/main/ip_repo/frequency_counter.v) for further details. Also the accuracy is a few Hz (I don't care to fix it because the RO frequencies varies more than that.)

#### Post synthesis simulations

Here are some post synthesis timing simulation snapshots

**10 MHz input:** 
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/10MHz.JPG?raw=true)
**100 MHz input:**
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/100MHz.JPG?raw=true)
**200 MHz input:**
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/200MHz.JPG?raw=true)
**500 MHz input:**
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/500MHz.JPG?raw=true)
**1 GHz input (failure):**
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/1GHzFailure.JPG?raw=true)

## Bias Temperature Instability sensor (BTI) IP

I also implemented BTI sensors in line with: (https://ieeexplore.ieee.org/document/6927390) with slight modifications. 
these sensors are controlled ROs that allow us to perform BTI and HCI separation experiments. Our BTI IP supports up to 31 BTI sensors (controlled-ROs) the control signal comes from the PS through the first AXI-Lite register where each bit of the register (except for the MSB) represents a BTI sensor. Turning the control bit on allows for measurements while keeping off forcer BTI stress on the RO.

The frequency counting and the rest of the IP similar to the RO IP.

## Heater IP

I employed a heater circuit in line with the basic Self Heating Element (SHE) in the following article (with slight modifications):

```java
A. Amouri, J. Hepp and M. Tahoori, "Built-In Self-Heating Thermal Testing of FPGAs," in IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, vol. 35, no. 9, pp. 1546-1556, Sept. 2016, doi: 10.1109/TCAD.2015.2512905.
```
My circuit is controlled through an AXI-Lite IP which can support upto 2400 self heating elements. I also use LUT6s with 5 feedback-inputs and one control signal as per the following image:
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/SHE.JPG?raw=true)

You can follow the pynq documentation on how to get this into your PYNQ board as an overlay. You will need the .hwh and .bit files (provided for this particular design.)

You can then instantiate the design and read the frequency output in a jupyter notebook (on Zynq PS) using the following lines:

```python:
plt.hist(data_points,70)

fig = plt.figure()
plt.plot([i/1000 for i in data_points])
plt.ylabel('MHz')
plt.xlabel('Sample Number')
```

### Python scripts

There are some python scripts that help with the developmening of experiments etc. They are located in **python_scripts/* folder. In particular there is a script and a few examples for RO constrainst (such that the inverters are placed in the same column or ring oscillators are places on the same slices.)






Then I ran the following code snippet which turns the heaters on from the 2000th step to the 7000th step:

```python
sensor_4 = []
for i in range(10000):
    if i > 2000 and i < 7000:
        ol.AXI4_heater_0.write(0x00,0x000003FF)
    sensor_4.append(ol.Frequency_counter_AX_0.read(0x0C))
    sleep(0.1)
```
