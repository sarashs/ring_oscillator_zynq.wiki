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

There are some python scripts that help with the developmening of experiments etc. They are located in **python_scripts/* folder. In particular there is a script and a few examples for RO constraints (such that the inverters are placed in the same column or ring oscillators are places on the same slices.)






Then I ran the following code snippet which turns the heaters on from the 2000th step to the 7000th step:

```python
sensor_4 = []
for i in range(10000):
    if i > 2000 and i < 7000:
        ol.AXI4_heater_0.write(0x00,0x000003FF)
    sensor_4.append(ol.Frequency_counter_AX_0.read(0x0C))
    sleep(0.1)
```