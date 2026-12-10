# How to order

## PCBWay

There are two ways to place an order with PCBWay:

- Method 1: Using the KiCad plugin: Export the manufacturing files directly from KiCad. This method allows you to make changes to the board before exporting.
- Method 2: Using the release files: Upload the pre-exported manufacturing files from the project's release page.

### Method 1

1. Open the [`esp32-abb-welcome.kicad_pro`](../design/esp32-abb-welcome.kicad_pro) file using [KiCad](https://www.kicad.org/)
2. Select the `Plugin and Content Manager`
3. Find and install the [`PCBWay-Plug-in-for-Kicad`](https://github.com/pcbway/PCBWay-Plug-in-for-Kicad)
4. Export using the PCB Editor (`Tools > External Plugins > PCBWay Plug-in for Kicad`)
5. The plugin will export the manufacturing files and should automatically open the PCBWay website and upload them
6. On the PCBWay website select your desired `Quantity`, `Solder mask`, `Silkscreen` and `Surface finish`
7. Under `Remove product No.` select `Specify a location`
8. Enable and expand the `Assembly Service` section
9. Select the desired assembly quantity
10. Under `Detailed information of assembly` add the text `Mount J2 with the cable entry facing inwards (towards the board center)`
11. Click `Calculate` to calculate the order cost
12. Click `Save to Cart` to add the order to your cart

### Method 2

1. Open [PCBWay Quick Order](https://www.pcbway.com/QuickOrderOnline.aspx)
2. Click the `+ Add Gerber File` button and upload the `pcbway,zip` file from the projects release page
3. Select your desired `Quantity`, `Solder mask`, `Silkscreen` and `Surface finish`
4. Under `Remove product No.` select `Specify a location`
5. Enable and expand the `Assembly Service` section
6. Select the desired assembly quantity
7. Under `Detailed information of assembly` add the text `Mount J2 with the cable entry facing inwards (towards the board center)`
8. Click `Calculate` to calculate the order cost
9. Click `Save to Cart` to add the order to your cart
