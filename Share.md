Use the share function to send an addresses and media to your Tesla vehicle.

# Getting Your Vehicle's ID

To share with a vehicle, you will need its ID. The vehicle's ID can be found by going to your vehicle's device page [![Open your Home Assistant instance and show your devices.](https://my.home-assistant.io/badges/devices.svg)](https://my.home-assistant.io/redirect/devices/), then clicking the vehicle's "Online" sensor and expanding the Attributes section. It's the `ID` attribute (not to be confused with `Vehicle ID`).

<img width="433" alt="picture of vehicle's online sensor's attributes showing the vehicle id" src="https://user-images.githubusercontent.com/97096/228144047-c4e85e7c-e2c7-412e-a2cf-ee72e84f1ea7.png">

Once you have your vehicle ID, you're ready to share.

# Example Address Service Call

The easiest way to test the share function is to go to Developer Tools > Services [![Open your Home Assistant instance and show your service developer tools.](https://my.home-assistant.io/badges/developer_services.svg)](https://my.home-assistant.io/redirect/developer_services/), clicking "Go to YAML mode" and pasting in the following YAML, replacing `vehicle_id` with your ID and `android.intent.extra.TEXT` with any address you like.

```yaml
service: tesla_custom.api
data:
  command: SHARE
  parameters:
    path_vars:
      vehicle_id: 1234567890 # see the "Getting your Vehicle ID" section 
    type: "share_ext_content_raw"
    locale: "en-us"
    value:
      android.intent.extra.TEXT: "CA-2, Tujunga, CA 91042" # Address goes here
    timestamp_ms: >-
          {{ as_timestamp(now()) | int }}
```

The incorrect ID will result in the error `Failed to call service tesla_custom.api. Unknown error`.

