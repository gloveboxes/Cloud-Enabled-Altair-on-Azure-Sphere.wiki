In this exercise, we'll deploy two real-time applications to your Azure Sphere.

## Deploy the AltairRT disk cache server project

1. Start Visual Studio Code.
1. Click **Open folder**.
1. Open the **Cloud-Enabled-Altair-on-Azure-Sphere** folder you cloned or downloaded.
1. Open the **AltairRT_disk_cache_server** folder.
1. Click **Select Folder** or the **OK** button to open the project.

### Set Release mode

You **must** set the project to **Release** mode which tells the C compiler to optimize code generation for speed. This is required so the real-time cache server responds to cache lookup requests from the high-level application within the expected time frame.

1. Press <kbd>F1</kbd>.
1. Type **cmake: Select Variant**.
1. Select **Release**.

### Deploy the real-time cache server

1. Press <kbd>Ctrl+F5</kbd> to compile and deploy the application to the Azure Sphere.

## Deploy the AltairRT environment monitor project

1. Start Visual Studio Code.
1. Click **Open folder**.
1. Open the **Cloud-Enabled-Altair-on-Azure-Sphere** folder you cloned or downloaded.
1. Open the **AltairRT_enviromon** folder.
1. Click **Select Folder** or the **OK** button to open the project.

### Set Release mode

1. Set the project to **Release** mode.
    1. Press <kbd>F1</kbd>.
    1. Type **cmake: Select Variant**.
    1. Select **Release**.
1. Press <kbd>F1</kbd>.
1. Type **cmake: Select Variant**.
1. Select **Release**.

### Deploy the real-time cache server

1. Press <kbd>Ctrl+F5</kbd> to compile and deploy the application to the Azure Sphere.
