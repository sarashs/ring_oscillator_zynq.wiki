#Software overview
You should follow the pynq documentation on how to set up your PYNQ and interact with overlays to make sense of the following. You will also need the .hwh and .bit files (provided for our particular design.)

We interact with our PL through our `class TestChip(Overlay):` class which makes the user's life easier. 
##Reading ROs:
We have functions to read the ROs:

```python
def read_RO(self, RO_list):
   """Reads the frequency of selected ROs
   Parameters:
   RO_list (list of int): list of ROs whose values we read

   Returns: freq_list (nparray)
   """
   len_ro = len(RO_list)
   freq_list = np.zeros((len_ro, 1))
   for i in range(len_ro):
       assert RO_list[i] <= self.num_oscillators
       freq_list[i] = self.RO.read(
                           self.RO_base_address +
                           RO_list[i] * self.counter_address_increament
                                   )/1000
   return freq_list
```
**Example:** Read and print the frequency of ROs 0, 3, and 5.
```python
print(ol.read_RO([0, 3, 5]))
```
## Reading BTI sensors:
The following reads the BTI sensor values. Note that in order to read the BTI sensor it has to be turned off first. This method takes care of that:

```python
def read_BTI(self, BTI_list):
    """Reads the frequency of selected BTI sensort
    Parameters:
    BTI_list (list of int): list of BTI sensors whose values we read

    Returns: freq_list (nparray)
    """
    len_ro = len(BTI_list)
    freq_list = np.zeros((len_ro, 1))
    for i in range(len_ro):
        assert BTI_list[i] <= self.num_BTI
        #   Putting the BTI sensors into the counting mode
        self.BTI.write(self.BTI_base_write_address, self.sensor_dict[BTI_list[i]])
        freq_list[i] = self.BTI.read(
                            self.BTI_base_read_address +
                            BTI_list[i] * self.counter_address_increament
                                    )/1000
        #   Putting the BTI sensors back into the aging mode
        self.BTI.write(self.BTI_base_write_address, 0)
    return freq_list
```
**Example:** Read the BTI sensor 25:

```python
print(ol.read_BTI([25]))
```
## XADC temperature sensor:

Temperature sensor value can be read by the following:
```python
def XADC_temp(self):
    return ((self.Temp_sensor.read(self.temp_sensor_address
                                   ) >> 4) * 503.975/4096 - 273.15)
```
## Controlling the temperature:

The following code will set the temperature to a certain value:

```python
def fix_temperature(self, desired_temperature):
    """simple control scheme to fix the temperature to a desired value

    Returns: None
    """

    if self.XADC_temp() > (desired_temperature +
                           self.temp_ctrl_sensitivity):
        self.temp_ctrl_intensity -= 1
        self.top_region_heat_on(self.temp_ctrl_intensity)
    elif self.XADC_temp() < (desired_temperature -
                             self.temp_ctrl_sensitivity):
        self.temp_ctrl_intensity += 1
        self.top_region_heat_on(self.temp_ctrl_intensity)
    if self.temp_ctrl_intensity > 64:
        self.temp_ctrl_intensity = 64
    elif self.temp_ctrl_intensity < 0:
        self.temp_ctrl_intensity = 0
```

**Example:** set the temperature at 100 then 90 and then 55

```python
temperature = []
for j in range(7000):
    temperature.append(ol.XADC_temp())
    sleep(0.1)
    if j < 250:
        ol.fix_temperature(55)
    if 500 > j > 250:
        ol.fix_temperature(90)
    if j > 500:
        ol.fix_temperature(120)
ol.top_region_heat_off()
fig, ax = plt.subplots()
ax.plot(temperature)
ax.set(xlabel='Sample Number', ylabel='Temperature (C)',
       title='Temperature control')
ax.grid()
fig.savefig("Temperature_control2.png", dpi=300)
plt.show()
```
![alt text](https://github.com/sarashs/ring_oscillator_zynq/blob/main/images/temperature_values.png?raw=true)

Note that the above are only some of the available methods. For the rest you need to consult the repo. In the above example the method `ol.top_region_heat_off()` basically turns off the heat. For the sake of safety I recommend that you turn the heat off after ever experiment.