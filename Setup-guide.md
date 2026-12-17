Follow these steps to set up **Google Home v1.0.6**. If you already use a `google_assistant:` block in Home Assistant, follow the [YAML migration steps](Manage-and-troubleshoot#migrate-an-existing-yaml-setup) to keep your existing Google project, fulfillment URL, account link, and exposure rules.

## 1. Check your Home Assistant address

1. Confirm that you're running Home Assistant **2026.12.2 or later**.
2. Identify the public HTTPS address of your Home Assistant instance, such as `https://ha.example.org`. Include the port if your address uses one. The setup form expects the base address.
3. Open that address on a phone using mobile data to confirm it reaches the Home Assistant sign-in page without a certificate warning. Google needs to reach the same address for account linking and device control. [Home Assistant remote access guide](https://www.home-assistant.io/docs/configuration/remote/)

## 2. Create a Google Home project

1. Open the developer console and choose **Create project**. Give the project a name, then copy its **Project ID** from the project page. You'll use that ID in both consoles and in Home Assistant. [Google Home Developer Console](https://console.home.google.com/)
2. Select **Add cloud-to-cloud integration** and proceed to **Setup & configuration**.
3. Give the integration a name you will recognise in the Google Home app. Choose the device types you plan to share and upload a **144 × 144 PNG** app icon. You'll return to **Account linking** and **Cloud fulfillment URL** after Home Assistant gives you the correct values. [Google's Cloud-to-Cloud setup guide](https://developers.home.google.com/cloud-to-cloud/integration/create)

## 3. Enable HomeGraph and create a service-account key

1. Open the Google Cloud Console. In the project picker, select the project ID from step 2. [Google Cloud Console](https://console.cloud.google.com/)
2. Go to **APIs & Services → Library**, search for **HomeGraph API**, and select **Enable**. Use this project for both HomeGraph and the service account. [HomeGraph API Library entry](https://console.cloud.google.com/apis/library/homegraph.googleapis.com)
3. Open **IAM & Admin → Service Accounts → Create service account**. Name it something recognisable, such as `google-home-bridge`. For the dedicated integration project, select **Service Account Token Creator** in the role step, as shown in Home Assistant's Google setup. [Home Assistant's service-account instructions](https://www.home-assistant.io/integrations/google_assistant/#google-cloud-platform-configuration)
4. Open the new service account and choose **Keys → Add key → Create new key → JSON**. Save the downloaded file somewhere private. You'll provide its contents in Home Assistant. [Google Cloud's JSON key instructions](https://docs.cloud.google.com/iam/docs/keys-create-delete)

## 4. Install and start the Home Assistant integration

1. Open the **Google Home** Marketplace listing. Connect GitHub if prompted, add the repository, then select **Install**. Use **v1.0.6** or later and follow any restart prompt. [Open Google Home in the Home Assistant Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=jtenniswood&repository=google-home&category=integration)
2. If the wizard is closed after installation, use the direct setup link. [Open Google Home setup](https://my.home-assistant.io/redirect/config_flow_start/?domain=google_home_bridge)
3. Enter the Google Cloud project ID and public HTTPS address from steps 1 and 2.
4. Choose **Paste service account JSON**, then paste the complete JSON file downloaded in step 3. Home Assistant stores the key in a private local file. If you already keep the key in `secrets.yaml`, choose **Use an existing secrets.yaml key** and enter its name. [Credential storage and rotation](Manage-and-troubleshoot#manage-your-service-account-key)

![Project, public HTTPS address, and credential source in the setup wizard](https://raw.githubusercontent.com/jtenniswood/google-home/main/docs/setup/setup-project.png)

## 5. Choose which devices Google can control

1. On **Choose what Google Home can control**, start by selecting one individual lamp or switch under **Always expose**.
2. To share a group of devices, choose entity types under **Expose these entity types**, such as lights, switches, covers, or climate devices.
3. Put exceptions under **Never expose**. An exception takes priority over a matching category or an **Always expose** choice.
4. Leave **Send state changes to Google** off for the initial test, or turn it on if you want Google to receive Home Assistant state changes proactively. Select **Submit** to get the linking details.

![Exposure screen showing four selected entity types and a workbench switch excluded from Google](https://raw.githubusercontent.com/jtenniswood/google-home/main/docs/setup/setup-exposure.png)

## 6. Enter the OAuth and fulfillment settings in Google Home

Keep the wizard's **Link your account in Google Home** page open. From your project's Cloud-to-Cloud setup page, copy the values shown in Home Assistant into Google. Replace the example values below with the ones from your wizard.

| Field in the Google Home Developer Console | Value |
| --- | --- |
| OAuth Client ID | `https://oauth-redirect.googleusercontent.com/r/YOUR_PROJECT_ID` |
| Client secret | A unique alphanumeric string entered in Google's console |
| Authorization URL | `https://ha.example.org/auth/authorize` |
| Token URL | `https://ha.example.org/auth/token` |
| Scopes | Add `email` and `name` as two entries |
| HTTP Basic authentication | Leave the checkbox off |
| Cloud fulfillment URL | `https://ha.example.org/api/google_home_bridge` |

Keep optional **App Flip** and **Local fulfillment** off for this cloud setup. Save in Google, then select **Submit** in Home Assistant so the bridge can receive Google's first device-list request. [Google Account Linking setup reference](https://www.home-assistant.io/integrations/google_assistant/#google-cloud-platform-configuration)

![Account linking screen showing the four URLs to copy, with an example project and host](https://raw.githubusercontent.com/jtenniswood/google-home/main/docs/setup/setup-google-linking.png)

## 7. Link in the Google Home app

1. Open the Google Home app using the Google account that has access to the Developer Console project.
2. Open **Devices → Add → Works with Google Home**, then find **[test]** followed by your integration name. If it doesn't appear, return to **Cloud-to-cloud → Test** in the developer console and select **Test** or **Retest**, then look again. [Google's testing instructions](https://developers.home.google.com/cloud-to-cloud/test)
3. Select the test integration and sign in using your **Home Assistant** account. Return to Google Home and assign your devices to rooms when prompted. [Home Assistant's Google Home app instructions](https://www.home-assistant.io/integrations/google_assistant/#google-cloud-platform-configuration)

## 8. Confirm it works

1. In Home Assistant, go to **Settings → Devices & services**, open the **Google Home** integration you just set up, and select its device.
2. Look for **Connection status → Linked** and a timestamp under **Last Google device sync**.
3. Try turning on the lamp or switch you shared from the Google Home app, or say “Hey Google, turn on” followed by its name.
4. After sharing or hiding more devices, press **Sync devices** on the bridge device page. The sync timestamp advances when Home Assistant answers Google's device-list request. [Manage devices and troubleshoot](Manage-and-troubleshoot)
