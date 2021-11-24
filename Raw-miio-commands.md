From time to time you might be facing the need to change a setting that isn't implemented in Valetudo (yet).
It might be a vendor-specific quirk that doesn't really fit a generic abstraction or there are other reasons.

In any case, there is a solution: Raw miio commands.
By using [python-miio](https://github.com/rytilahti/python-miio) you can easily send those.

You will need the IP of your robot, the DeviceId (did) of your robot and also the current local secret (token) in hex (32 characters).
Check the Valetudo log for those. You can use [this cyberchef recipe](https://gchq.github.io/CyberChef/#recipe=To_Hex('None',0)&input=RUROcndOTWNXb2xZZVl1Sw) to convert the 16-character local secret to its 32-character equivalent.

Executing them then looks like this:<br/>
`miiocli device --token xx --ip 192.168.xx.xx raw_command get_properties '[{"did":xxx, "siid":18,"piid":19}]'`

with `get_properties` being the command and `[{"did":xxx, "siid":18,"piid":19}]'` being its arguments. Not all commands have arguments.

## Roborock

### Indicator LED toggle
Some roborock robots allow for disabling the button LEDs after the device is fully charged. To check whether or not that is enabled, you can use the `get_led_status` command without any arguments.

To change this setting, use the `set_led_status` command with either `0` for off or `1` for on as its argument.

