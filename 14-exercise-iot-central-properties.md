1. Switch back to the **IoT Central** web portal.

1. From the sidebar menu, select **Devices**, then the **Altair on Azure Sphere** template, then your **device**.

    The device name is your Azure Sphere Device ID. You can display your Device ID by running the following command from the Windows **PowerShell command line** or Linux **Terminal**.

   ```
   azsphere device show-attached
   ```

    Note, it may take a minute for your device is displayed in the devices section.

## Customize the Altair on Azure Sphere template

1. From the sidebar menu, select **Device templates**, then the **Altair on Azure Sphere** template
1. Select **Customize** and update the **Altair on Azure Sphere** interface as follows:

    :::image type="content" source="media/iot-central-template-customise.png" alt-text="The illustration shows how to customize a device template.":::

    | Display name     | Initial value      | Min value | Max value | True name | False name |
    |----------------|---------------|----------------|---------------|----------------|---------------|
    | Desired Temperature | 20 | -20 | 80 | n/a | n/a |
    | Desired LED brightness | 2 | 0 | 15 | n/a | n/a |
    | CPU State | On | n/a | n/a | Running | Stopped |
    | Local Serial Port | Enabled | n/a | n/a | Enabled | Disabled |

1. Select the **Overview** tab to view the device telemetry.

1. Optional. You can also rename your device. Click the **Rename** button and give your device a friendly name.

    > [!NOTE]
    > Azure IoT Central does not update immediately. It may take a minute or two for the temperature, humidity, and pressure telemetry to be displayed. You can check that data is flowing into IoT Central by checking the **Raw data** tab.

:::image type="content" source="media/iot-central-display-measurements.png" alt-text="The illustration shows how to display measurements.":::

