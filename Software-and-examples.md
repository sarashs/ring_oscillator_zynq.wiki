#Software overview
You should follow the pynq documentation on how to set up your PYNQ and interact with overlays to make sense of the following. You will also need the .hwh and .bit files (provided for our particular design.)

We interact with our PL through our `class TestChip(Overlay):` class which makes the user's life easier. We have functions to read the ROs:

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
**Example:** Read the frequency of ROs 0, 3, and 5.
```python
print(ol.read_RO([0, 3, 5]))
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