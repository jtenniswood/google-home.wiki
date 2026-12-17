## Change which devices Google can use

1. Go to **Settings → Devices & services → Google Home Bridge → Configure**.
2. Select categories under **Expose these entity types**, or choose individual devices under **Always expose**. Use **Never expose** for exclusions.
3. Choose whether to send state changes to Google, then save. The bridge requests a device refresh for linked accounts.
4. To refresh immediately, open the integration's device page and press **Sync devices**. You can also run `google_home_bridge.request_sync` from **Developer tools → Actions**, or use it in an automation.

**Connection status** shows the known link state or a sync request error. **Last Google device sync** records the last time Home Assistant answered Google's device-list request. Pressing **Sync devices** starts that process. The timestamp updates when Google calls back. [How Google Request Sync works](https://developers.home.google.com/reference/home-graph/rest/v1/devices/requestSync)

## Migrate an existing YAML setup

1. Keep your existing `google_assistant:` block loaded in Home Assistant while you install Google Home Bridge.
2. In the bridge setup, select **Import the current Google Home YAML setup**. Home Assistant reads the existing project ID, key, exposure settings, and state-reporting preference. Review device categories, exceptions, and the public HTTPS address.
3. Keep the same Google Cloud-to-Cloud project. In its **Cloud fulfillment URL**, enter the bridge URL shown in the wizard. Its path ends in `/api/google_home_bridge`. Save in Google and finish the Home Assistant wizard.
4. In the Google Home app, sync your devices or relink the test integration if prompted. In Home Assistant, confirm that the bridge shows **Linked** and that its **Last Google device sync** timestamp has appeared.
5. Once you can control an exposed device through Google Home, remove the old `google_assistant:` block and restart Home Assistant.

For rollback, restore the YAML, restart Home Assistant, and change the Google fulfillment URL back to the one you previously used, normally `/api/google_assistant`.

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
