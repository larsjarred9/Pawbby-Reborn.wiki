You can easily integrate your Pawbby Reborn dashboard with Home Assistant without needing any custom plugins. By using Home Assistant's native REST integrations, you can create buttons to trigger litter box actions.

## Prerequisites
1. Open your Pawbby Dashboard and go to the **Settings** page.
2. Generate an **External API Key** and copy it.
3. Note down the IP address of the machine running your Pawbby Dashboard.

---

## 1. Store your API Key securely

It is highly recommended to store your API key and IP address in your `secrets.yaml` file to keep your configuration clean.

Open your `secrets.yaml` file in Home Assistant and add:
```yaml
pawbby_api_key: "Bearer YOUR_API_KEY_HERE"
pawbby_ip: "http://YOUR_PAWBBY_IP:3333"
```

---

## 2. Add REST Commands

We will use the `rest_command` integration to send POST requests to the Pawbby Dashboard when you click a button in Home Assistant.

Open your `configuration.yaml` file and add the following:

```yaml
rest_command:
  pawbby_clean:
    url: "!secret pawbby_ip/api/external/action"
    method: POST
    headers:
      Authorization: !secret pawbby_api_key
      Content-Type: "application/json"
    payload: '{"deviceId": "YOUR_DEVICE_ID", "action": "clean"}'

  pawbby_flatten:
    url: "!secret pawbby_ip/api/external/action"
    method: POST
    headers:
      Authorization: !secret pawbby_api_key
      Content-Type: "application/json"
    payload: '{"deviceId": "YOUR_DEVICE_ID", "action": "flatten"}'

  pawbby_empty:
    url: "!secret pawbby_ip/api/external/action"
    method: POST
    headers:
      Authorization: !secret pawbby_api_key
      Content-Type: "application/json"
    payload: '{"deviceId": "YOUR_DEVICE_ID", "action": "empty"}'
```
*(Note: Replace `YOUR_DEVICE_ID` with the actual ID of your litter box. You can find this in the Pawbby Dashboard or the API Events response.)*

After adding this, **restart Home Assistant**.

---

## 3. Create Dashboard Buttons (Lovelace)

Now that the commands are registered in Home Assistant, you can add them as buttons to your dashboard.

Go to your Home Assistant dashboard, edit it, add a new "Button" card, and use the following YAML configuration:

### Auto Clean Button
```yaml
show_name: true
show_icon: true
type: button
tap_action:
  action: call-service
  service: rest_command.pawbby_clean
name: Clean Litter Box
icon: mdi:broom
```

### Flatten Litter Button
```yaml
show_name: true
show_icon: true
type: button
tap_action:
  action: call-service
  service: rest_command.pawbby_flatten
name: Flatten Litter
icon: mdi:layers-outline
```

### Empty Bin Button
```yaml
show_name: true
show_icon: true
type: button
tap_action:
  action: call-service
  service: rest_command.pawbby_empty
name: Empty Bin
icon: mdi:delete-outline
```

## Need Help?
If you run into any issues, you can check your Home Assistant logs or refer to the API Documentation built into your Pawbby Dashboard Settings page.
