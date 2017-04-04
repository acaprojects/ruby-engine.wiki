Tests describe the behaviour of a driver and can be used to help with development. They are also useful in describing the intended usage of a driver.

See [Extron DXP Tests](https://github.com/acaprojects/aca-device-modules/blob/master/modules/extron/switcher/dxp_spec.rb) for example usage

## Checking values

We use [rspec-expectations](https://github.com/rspec/rspec-expectations) for verifying status variables and command results returned expected values.

## Running Tests

There is a rake task where you can specify the file containing the driver spec. Drivers themselves are resolved and loaded internally, as they would be in a running system.

`rake module:test['../aca-device-modules/modules/extron/switcher/dxp_spec.rb']`
