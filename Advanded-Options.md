These options control some advanced behaviour of the sensors.\
They can be accessed on the last page of the integration options if at least one writable sensor has been selected.

Currently the only option is a checkbox regarding the handling of decimal places for writable sensors.

<img width="606" height="329" alt="advanced_options" src="https://github.com/user-attachments/assets/a2ca3a25-e419-4125-be3d-d68916fbdfba" />

### Options

#### Handle decimal places of writable sensor values even if the ETA API says otherwise

Checking this box will allow you to increase the number of decimal places of writable sensors to the maximum.

**Some background info**:\
When writing a value via the ETA API it has to be transformed into a format which the ETA understands. To do this the ETA API defines the fields `scale_factor` and `dec_places` for every sensor.
I.e. the ETA API only works with raw sensor values, and the user has to calculate the actual values by transforming the raw values via their `scale_factor` and `dec_places`.

When receiving values from the ETA API:
```
temp = raw_value / scale_factor
user_value = round(temp, dec_places)
```
And when sending values to the ETA API:
```
temp = round(user_value, dec_places)
raw_value = temp * scale_factor
```

As you can see, the `dec_places` define the number of decimal places for the sensor.

This system works without problems if the ETA API provides the correct info.\
However some endpoints only provide placeholders, or other incorrect values, especially if the endpoint corresponds to a sensor which is connected externally via the CAN network. In these cases the ETA API may say that a sensor only allows whole numbers, even if it could also handle decimal places.

Setting this checkbox will ignore the `dec_places` and use the `scale_factor` instead to determine the maximum available number of decimal places.

**Attention**: Be careful when setting this box, as it also overrides sensors which provide the correct info. The ETA API will not complain if you set a sensor to a decimal value, even if it can only handle whole values. I don't know what the ETA terminal will do in this case! It may very well stop working, so be very careful with this option.