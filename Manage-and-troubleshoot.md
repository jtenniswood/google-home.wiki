## Change which devices Google can use

1. Go to **Settings → Devices & services** and select **Configure** on the **Google Home** integration you installed from HACS or the Marketplace.
2. Select categories under **Expose these entity types**, or choose individual devices under **Always expose**. Use **Never expose** for exclusions.
3. Choose whether to send state changes to Google, then save. The bridge requests a device refresh for linked accounts.
4. To refresh immediately, open the integration's device page and press **Sync devices**. You can also run `google_home_bridge.request_sync` from **Developer tools → Actions**, or use it in an automation.

**Connection status** shows the known link state or a sync request error. **Last Google device sync** records the last time Home Assistant answered Google's device-list request. Pressing **Sync devices** starts that process. The timestamp updates when Google calls back. [How Google Request Sync works](https://developers.home.google.com/reference/home-graph/rest/v1/devices/requestSync)

## Migrate an existing YAML setup

These steps use **Google Home v1.0.6** to switch from Home Assistant's built-in `google_assistant:` YAML. [Google Home v1.0.6 release](https://github.com/jtenniswood/google-home/releases/tag/v1.0.6)

1. **Install or update Google Home to v1.0.6 in HACS.** Keep the `google_assistant:` block and its service account file in place. If HACS asks you to restart after installing, leave the YAML in place for that restart so the wizard can read it.
2. **Import the YAML in the setup wizard.** Choose **Import the current Google Home YAML setup** and use the same public Home Assistant HTTPS address, including its port if you use one. Review the imported project ID, device categories, individual exclusions, and state reporting setting, then finish the wizard. If you've already set up the custom integration with the same project, review its exposure rules under **Configure** and continue. [Open Google Home setup](https://my.home-assistant.io/redirect/config_flow_start/?domain=google_home_bridge)
3. **Keep your existing Google project and account link.** In the Google Home Developer Console, continue using the same Cloud-to-Cloud project and leave your OAuth settings and **Cloud fulfillment URL** as they are. The existing URL can still end in `/api/google_assistant`, for example `https://ha.example.org/api/google_assistant`. If you previously changed the URL to `/api/google_home_bridge`, you can keep that URL too. The wizard shows the latter URL for new setups. [Home Assistant's original Google setup](https://www.home-assistant.io/integrations/google_assistant/#google-cloud-platform-configuration)
4. **Remove the old YAML and restart Home Assistant.** After the wizard is complete, save a copy of the old settings and remove the `google_assistant:` block from `configuration.yaml` or the file where you defined it. Keep your service account JSON for rollback. After restarting, the integration takes over the original URL and picks up the active account link for the same project.
5. **Sync and confirm your devices.** Go to **Settings → Devices & services → Google Home** and open its device page. When **Connection status** shows **Linked**, press **Sync devices**. Wait for **Last Google device sync** to update, then try controlling one exposed device in the Google Home app.

If the status shows **Waiting for Google Home to link**, open **Works with Google Home** in the Google Home app and link the same test integration with your Home Assistant account. Then press **Sync devices** again. If you see **Sync request failed**, check the [troubleshooting table](#troubleshooting).

To roll back, disable the HACS integration, restore your YAML, and restart Home Assistant. If you had changed the fulfillment URL, set it back to your original YAML URL ending in `/api/google_assistant`.

## Manage your service account key

The downloaded JSON key gives access to the service account. Store it privately. Home Assistant's local storage and `secrets.yaml` keep credentials separate from the integration settings, so protect access to the configuration directory and its backups. [Google Cloud service-account key guidance](https://docs.cloud.google.com/iam/docs/keys-create-delete)

### Use an existing secrets.yaml key

1. Store a named mapping in the `secrets.yaml` beside your Home Assistant configuration, for example:

   ```yaml
   google_home_bridge:
     client_email: your-service-account@your-project.iam.gserviceaccount.com
     private_key: |
       -----BEGIN PRIVATE KEY-----
       ...
       -----END PRIVATE KEY-----
     secure_devices_pin: "1234" # Optional
   ```

2. Copy the actual `client_email` and PEM `private_key` from the Google service-account JSON into the mapping. You can also store the full JSON as a YAML block string.
3. In the wizard, choose **Use an existing secrets.yaml key** and enter `google_home_bridge`, or the name you used. If you update the file later, reload the integration from its menu. [Home Assistant YAML secrets reference](https://www.home-assistant.io/docs/configuration/secrets/)

### Rotate a key or update your address

1. Create a new JSON key in the same Google Cloud project. In Home Assistant, open the bridge menu and select **Reconfigure** to replace the key or change the public HTTPS address.
2. If the address changed, copy the new authorization, token, and fulfillment URLs to the Google Developer Console.
3. Test by pressing **Sync devices** and checking that Google can still control a device. After verifying the replacement key works, revoke the old key in Google Cloud. [Google Cloud key management](https://docs.cloud.google.com/iam/docs/keys-create-delete)

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **Waiting for Google Home to link** | Open **Works with Google Home** in the Google Home app and finish signing in to Home Assistant. |
| The **[test]** entry is missing | Use the Google account with access to your Developer Console project. Open the project's **Cloud-to-cloud → Test** page and select **Test** or **Retest**. |
| Google can't finish linking | Check that the Home Assistant address is reachable over HTTPS from mobile data. Recopy the OAuth client ID, authorization URL, token URL, and bridge fulfillment URL from the wizard. In a browser, a 405 from the fulfillment URL is expected because Google sends POST requests to it. |
| **Sync request failed** with HTTP 403 | In the matching Google Cloud project, check that **HomeGraph API** is enabled and that the bridge has a valid key for its service account. |
| **Sync request failed** with HTTP 404 | Check that the Google project and account link still match. Relink your test integration in Google Home, then press **Sync devices** again. |
| A device is missing from Google Home | Check that it is available in Home Assistant and that its category or **Always expose** setting includes it. Remove it from **Never expose** if needed, then sync. |

[Google Home manual setup troubleshooting](https://www.home-assistant.io/integrations/google_assistant/#troubleshooting)
