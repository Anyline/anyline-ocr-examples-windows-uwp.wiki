To make it easier for developers to implement the Anyline SDK, the SDK introduces components that we call Plugins. You can use these Plugins to implement your scanning use-case into your application.

The following section describes how the plugin architecture in Anyline UWP works and how to integrate it, based on a simple example.

> Specific implementations can be found in the next section and in the [demo page](https://documentation.anyline.com/toc/demos/index.html). For more information check the [Windows API reference](https://documentation.anyline.com/api/windows/index.html).


Basic Example with the Plugin API
---------------------------------

The following example is split into three small parts: 

* a json configurations
* a XAML page integration
* a c# code-behind integration

First, let's look at the following json configuration for example:

```json
{
  "camera":{
    "captureResolution":"720"
  },
  "flash":{
    "mode":"manual",
    "alignment":"bottom_right"
  },
  "viewPlugin":{
    "plugin":{
      "id":"USNR_ID",
      "ocrPlugin":{
        "ocrConfig":{
          
        }
      },
      "delayStartScanTime":1000
    },
    "cutoutConfig":{
      "style":"rect",
      "width":720,
      "alignment":"top_half",
      "maxWidthPercent":"80%",
      "ratioFromSize":{
        "width":720,
        "height":144
      },
      "strokeWidth":2,
      "strokeColor":"FFFFFF",
      "cornerRadius":4,
      "outerColor":"000000",
      "outerAlpha":0.5,
      "feedbackStrokeColor":"0099FF",
      "offset":{
        "x":0,
        "y":-15
      }
    },
    "scanFeedback":{
      "style":"CONTOUR_RECT",
      "strokeColor":"0099FF",
      "fillColor":"220099FF",
      "beepOnResult":true,
      "vibrateOnResult":true,
      "blinkAnimationOnResult":true
    },
    "cancelOnResult":true
  }
}
```

.. code-block:: json
    :caption: ``Json configuration for scanning serial numbers``

	

A basic integration in your XAML page could look like this:

.. code-block:: xml
    :caption: ``XAML Integration``
	
	<Page
		x:Class="MyUWPApp.ScanPage"
		xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
		xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
		xmlns:local="using:MyUWPApp"
		xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
		xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
		mc:Ignorable="d"
		xmlns:anyline="using:Anyline.SDK.Views">

		<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
			<anyline:ScanView x:Name="AnylineScanView" />
		</Grid>
	</Page>
	
This is a blank page that includes the ``ScanView`` in a ``Grid``.
The basic integration example of the code-behind is covered in the following snippet:
	
.. code-block:: c#
    :caption: ``Initializing Anyline``
	
	public sealed partial class ScanPage : Page, IScanResultListener<OcrScanResult>
    {
		protected override void OnNavigatedTo(NavigationEventArgs args)
		{
			base.OnNavigatedTo(args);

			// depending on the config, it creates a ScanViewPlugin of a certain type
			// this config for example creates an OcrScanViewPlugin
			AnylineScanView.Init("Assets/mro_config_usnr.json", LICENSE_KEY);
			
			// because we implement the IScanResultListener<OcrScanResult> in the page, we can use "this"
			(scanViewPlugin as OcrScanViewPlugin)?.AddScanResultListener(this);	
		}
		
		// this is the implementation of the IScanResultListener<OcrScanResult> and will be called once a result is found
		public void OnResult(OcrScanResult result)
		{
			Debug.WriteLine($"(APP) Scan result: {result.Result}");
		}
	}

'AnylineScanView' is the ``Anyline.SDK.Views.ScanView`` integrated in the XAML page 'ScanPage'. The page implements the IScanResultListener for the type of result that matches the scanPlugin and scanViewPlugin in order to receive scan results.

ScanView / ScanViewPlugin / ScanPlugin 
--------------------------------------

* ScanPlugin
	- Handles image processing & scanning itself
* ScanViewPlugin
	- manages a ScanPlugin
	- sends data from the camera to the ScanPlugin
	- receives data from the ScanPlugin and connects processing feedback to the UI
* ScanView
	- single point of integration in the app
	- parses json config for initialization and creates the ScanViewPlugin(s)
	- holds the view components (camera, flash)

One ``ScanViewPlugin`` holds one ``ScanPlugin`` that does the actual scanning procedure. For example, a ``MeterScanViewPlugin`` holds a ``MeterScanPlugin``. 

The ScanViewPlugin is the component that connects the scanning component (ScanPlugin) with the visual component (ScanView). The common base for all ScanViewPlugins is ``Anyline.SDK.ViewPlugins.AbstractBaseScanViewPlugin``. The common base for all ScanPlugins is ``AbstractScanPlugin``.

Every type of ``ScanPlugin`` calls back to a ``IScanResultListener`` of a matching ``ScanResult`` type. For example, a ``MeterScanPlugin`` delivers a ``MeterScanResult`` as the result of a scan, therefore the listener must be of type ``IScanResultListener<MeterScanResult>``.

Configurations
--------------

Certain types of configurations are used to customize Anyline for visual and scanning behaviour. There's an ``AnylineBaseConfig`` that holds configurations for the camera and the flash button, there's a ``ScanViewPluginConfig`` that holds informtation to configure the cutout, the visual feedback, animations and other parameters, and for certain types of ScanPlugins there are specific configurations (``AnylineOcrConfig`` for the customizable OCR plugin for example).

The easiest way to deal with all of the different kinds of configs is simply to use a json configuration. This will create all configurations accordingly and you don't have to deal with any of the created objects.

Please have a look at the :ref:`view configuration page <anyline_view_configuration>` for a detailed description about the view parameters and at the :ref:`demo page <anyline_demos>` for example configurations.


.. _windows_plugin_specifics:

Plugin Specifics
----------------


.. toctree::
	:hidden:

	anyline_ocr
	meter
	id
	barcode
	license_plate