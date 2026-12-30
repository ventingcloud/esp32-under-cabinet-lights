# Software

The controller runs [ESPHome](https://esphome.io) and connects to Home Assistant.

## Install

Do this on the bench, with only the USB cable connected.

1. Copy `esphome/cabinet-lights.yaml` to your ESPHome folder.
2. Copy `esphome/secrets.yaml.example` there as `secrets.yaml` and fill it in.
   If you already have a `secrets.yaml`, add the four lines to it. The ESP32
   needs a 2.4 GHz network.
3. In ESPHome Device Builder, using Chrome or Edge, choose
   **Install > Plug into this computer** and pick the **CP2102** port.
4. If it can't connect, hold **BOOT**, tap **EN**, and keep holding BOOT until
   you see a writing percentage.
5. Tap **EN** once when it finishes.
6. In Home Assistant, add **Cabinet Lights** under Settings > Devices & services.
   It asks for the `cabinet_api_key` value.

Later updates can go over Wi-Fi. For a USB update, take the converter's USB-C
lead out of the ESP32 first.

On Linux, "permission denied" means your user can't open the port. For
temporary access, with your own port name:

```sh
ls -l /dev/serial/by-id/
sudo setfacl -m u:$USER:rw /dev/ttyUSB1
```

## Pins

| Pin | Use |
|---|---|
| GPIO4 (P4) | Hinge touch |
| GPIO25 (P25) | 1 kHz PWM to the MOSFET board |

## Tune the touch

`touch_threshold` is `500`, set from readings on the finished build:

| Hinge | Reading |
|---|---|
| Untouched | 621 to 634, usually about 630 |
| Touched | 205 to 296 |

The right value depends on the hinge and wire. If you change either, or build
another one, tune it with everything connected:

1. Set `setup_mode: true`, install, and open the device's logs. They show the
   touch reading four times a second.
2. Note the usual reading with nobody touching the hinge, then while touching it.
   A touch makes the number **drop**.
3. Set `touch_threshold` between the two, well clear of both.
4. Set `setup_mode: false` to stop the constant logging, and install again.

| Problem | Change |
|---|---|
| Touches are missed | Raise the threshold a little |
| Lights change by themselves | Lower it a little, and keep the hinge wire away from the light cables |

## Change the brightness steps

Edit `level_low`, `level_med` and `level_high` at the top of the file. They run
from `0.0` to `1.0`, and must stay in rising order.
