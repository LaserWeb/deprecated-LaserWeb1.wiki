If you want to use a laser diode with Laserweb bellow you will find some settings and recommendations.

### JTech Photonics Laser Driver

Their current driver has a control signal maximum frequency of 5KHz. If you are using Smoothieware to control the driver then a change in the config is needed to have the complete power range of the laser.

Go to Smoothieware’s config and look for the last line in the laser block

```

# Laser module configuration
laser_module_enable                            true            # Whether to activate the laser module at all. All configuration is
                                                               # ignored if false.
laser_module_pin                                2.5            # this pin will be PWMed to control the laser. Only P2.0 - P2.5, P1.18, P1.20, P1.21, P1.23, P1.24, P1.26, P3.25, P3.26
                                                               # can be used since laser requires hardware PWM
laser_module_maximum_power                      1.0            # this is the maximum duty cycle that will be applied to the laser
laser_module_minimum_power                      0.0            # This is a value just below the minimum duty cycle that keeps the laser
                                                               # active without actually burning.
laser_module_default_power                      0.8            # This is the default laser power that will be used for cuts if a power has not been specified.  The value is a scale between
                                                               # the maximum and minimum power levels specified above
laser_module_pwm_period                         20             # this sets the pwm frequency as the period in microseconds

```

By default its setup to 20 microseconds so that would mean 50KHz and we need 5KHz. So change that value to 200.

Bellow you’ll find some tests done with the calibration widget in Laserweb
 
![calibration smoothie](https://cloud.githubusercontent.com/assets/16444438/12815832/e61e3fe8-cb16-11e5-8ef6-2c57f1f76259.jpg)

If you have a different requirement the following [tool](https://www.unitjuggler.com/convert-frequency-from-kHz-to-%C2%B5s(p).html?val=5) will help you make the convertion 