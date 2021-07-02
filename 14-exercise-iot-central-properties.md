1. Switch back to the **IoT Central** web portal.

1. From the sidebar menu, select **Devices**, then the **Altair on Azure Sphere** template, then your **device**.

    The device name is your Azure Sphere Device ID. You can display your Device ID by running the following command from the Windows **PowerShell command line** or Linux **Terminal**.

   ```
   azsphere device show-attached
   ```

    Note, it may take a minute for your device is displayed in the devices section.

## Customize the Altair on Azure Sphere template

### Customize properties

1. From the sidebar menu, select **Device templates**, then the **Altair on Azure Sphere** template.

1. Select **Customize**, and expand the **Desired temperature** property. Update the property using the information from the table below and click **Save**.

    > [!div class="mx-imgBorder"]
    > ![The illustration shows how to customize a device template.](media/iot-central-template-customise.png)

    <!-- :::image type="content" source="media/iot-central-template-customise.png" alt-text="The illustration shows how to customize a device template."::: -->

    | Display name     | Initial value      | Min value | Max value | True name | False name |
    |----------------|---------------|----------------|---------------|----------------|---------------|
    | Desired Temperature | 20 | -20 | 80 | n/a | n/a |
    | LED brightness | 2 | 0 | 15 | n/a | n/a |
    | CPU State | On | n/a | n/a | Running | Stopped |
    | Local Serial Port | Enabled | n/a | n/a | Enabled | Disabled |

1. Repeat for the **LED brightness**, **CPU State**, and **Local Serial Port** properties, be sure to **Save** your updates.

### Add Properties view

1. Click **Views** and select **Editing device and cloud data**.

    > [!div class="mx-imgBorder"]
    > ![The illustration shows how to add a property view.](media/iot-central-view-properties-create.png)

    <!-- :::image type="content" source="media/iot-central-view-properties-create.png" alt-text="The illustration shows how to customize a device template."::: -->

1. Name the properties form **Properties**.
1. Expand **Properties**

    > [!div class="mx-imgBorder"]
    > ![The illustration shows how to expand properties.](media/iot-central-template-properties-properties.png)

    <!-- :::image type="content" source="media/iot-central-template-properties-properties.png" alt-text="The illustration shows how to customize a device template."::: -->

1. Select the following properties.
    * CPU State
    * Desired temperature
    * LED Brightness
    * Local serial output
1. Click **Add section**
1. Click **Save**

    > [!div class="mx-imgBorder"]
    > ![The illustration shows how to save a device template.](media/iot-central-template-properties.png)

    <!-- :::image type="content" source="media/iot-central-template-properties.png" alt-text="The illustration shows how to customize a device template."::: -->

### Publish template

1. Finally, click **Publish** to publish the template into the IoT Central application.

    > [!div class="mx-imgBorder"]
    > ![The illustration shows how to publish a device template.](media/iot-central-template-publish.png)

    <!-- :::image type="content" source="media/iot-central-template-publish.png" alt-text="The illustration shows how to customize a device template."::: -->

## View your Altair on Azure Sphere device

1. From the sidebar menu, select **Devices**, then the **Altair on Azure Sphere** template, and finally your device.

1. Navigate the tabs to explore the device views.

    > [!div class="mx-imgBorder"]
    > ![The illustration shows the device tabs.](media/iot-central-device-tabs.png)

    <!-- :::image type="content" source="media/iot-central-device-tabs.png" alt-text="The illustration shows how to display measurements."::: -->

1. Optional. You can also rename your device. Click the **Rename** button and give your device a friendly name.

    > [!NOTE]
    > Azure IoT Central does not update immediately. You can check that data is flowing into IoT Central by checking the **Raw data** tab.

## Create an IoT Central API Token

You need to create an IoT Central API Token for the Altair Web Terminal.

1. From the IoT Central sidebar menu, navigate to **Administration**, then **API Token**.
1. Click **Generate token**.
1. Name your token **Altair-Web-Terminal**.
1. Click **Generate**
1. **Copy** the generated token to notepad as you will need for the next step.

> [!div class="mx-imgBorder"]
> ![The illustration shows the device tabs.](media/iot-central-api-token-generate.png)

## Generate the IoT Central URL

You need the IoT Central URL for the Altair Web Terminal.

1. From your browser address bar, **copy** the base address of your IoT Central application to notepad as you will need for the next step.
1. Ensure you **remove** the trailing '**/**' from the URL.

> [!div class="mx-imgBorder"]
> ![The illustration shows the device tabs.](media/iot-central-application-url.png)
