# Smart Grain Portioner for Visually Impaired People

A voice-controlled dispenser that lets someone select and portion dry grains without reading a measuring cup. The prototype recognizes spoken commands on an Arduino Nano RP2040 Connect, so it can operate without an internet connection.

[Full build guide and photos on Hackster](https://www.hackster.io/holgernavarro/smart-grain-portioner-for-visually-impaired-people-cad108) · [License](LICENSE)

## From a spoken command to a serving

Say **“white rice”**. The board recognizes the command, rotates the rice compartment into position and opens the dispensing gate. The prototype delivers about one cup of white rice, reported as roughly 200 g in the build guide. That estimate is specific to the prototype and ingredient.

| Stage | Hardware | Function |
| --- | --- | --- |
| Listen | Nano RP2040 Connect with onboard PDM microphone | Captures audio for the Edge Impulse classifier. |
| Select | Mini stepper motor and DFRobot DRI0043 driver | Rotates the compartments to align the selected grain with the outlet. |
| Dispense | SG90 micro servo | Opens and closes the gate to release a portion. |

## Reproducing the prototype

**Repository status:** This repository currently contains documentation and a license. The Hackster article refers to a project ZIP, but downloading this branch will not provide the Arduino sketch or trained model.

To reproduce the original behavior, you will need both of these files from the project author:

- **Main.ino** — the firmware that maps recognized commands to motor movements and gate timing.
- **Edge Impulse Arduino library** — the exported voice classifier used by the firmware.

Once you have the files, follow the wiring and assembly diagrams in the [Hackster guide](https://www.hackster.io/holgernavarro/smart-grain-portioner-for-visually-impaired-people-cad108). Import the model ZIP into Arduino IDE, open the sketch, select **Arduino Nano RP2040 Connect** and the connected port, then upload.

## Testing and adapting the design

1. With the compartments empty, speak a supported command and verify that the intended compartment aligns with the outlet before the gate opens.
2. Load one grain and weigh several portions separately. Record the range before adjusting the mechanism for a different serving size.
3. To add a grain, train the new voice label in Edge Impulse, export the updated library and map the label to its compartment in the firmware. Test similar-sounding commands and background noise before filling the dispenser.
