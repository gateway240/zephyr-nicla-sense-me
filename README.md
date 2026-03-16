# Zephyr Nicla Sense ME Development

> NOTE: [This guide](https://opencoursehub.cs.sfu.ca/bfraser/grav-cms/cmpt433/guides/files_byai/R5Guide.pdf) is the basis for much of this code and many of these directions. Thanks Brian Fraser!

## Setting up Development environment
https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html
Setup workspace
```bash
cd <THIS_REPO_PATH>/zephyr-nicla-sense-me
python -m venv .venv
source .venv/bin/activate
pip install west
west init -l manifest
west update # Installs 1.5GB of modules.
west zephyr-export
pip install -r zephyr/scripts/requirements.txt
source zephyr/zephyr-env.sh
west sdk install -t arm-zephyr-eabi
```


## Building Code
See https://docs.zephyrproject.org/latest/boards/arduino/nicla_sense_me/doc/index.html

### Hello World
```bash
west build -b arduino_nicla_sense_me zephyr/samples/hello_world
west flash
```
> NOTE: If there is a problem, check your udev rules

Don't attempt to serial monitor and flash the board at the same time.
Run a serial host program (in a second terminal) to connect with your board:

```bash
picocom -D /dev/ttyACM0
```
> NOTE: exit picocom with Control-A followed by Control-X.


You should see the following message on the console:
```bash
*** Booting Zephyr OS build v4.3.0 ***
Hello World! arduino_nicla_sense_me/nrf52832
```


## Blinky example
```bash
west build --pristine -b arduino_nicla_sense_me zephyr/samples/drivers/led/is31fl3194
west flash
```