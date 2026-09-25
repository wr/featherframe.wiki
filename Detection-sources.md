Featherframe shows the species your detector hears. Choose your detector in the Featherframe webapp under **Detection source**, then follow its steps below.

> [!NOTE]
> Featherframe only reads your detections. It never changes your detector's settings or data.

| Source | Hosted | Self-hosted |
|---|---|---|
| [BirdWeather](#birdweather) | Yes | Yes |
| [BirdNET-Pi](#birdnet-pi) | Yes | Yes |
| [BirdNET-Go](#birdnet-go) | Yes | Yes |
| [Local database](#local-database) | No | Yes |

## BirdWeather

Featherframe checks your BirdWeather station for new detections.

1. Set **Source** to **BirdWeather**.
2. Paste your station's URL or ID from [app.birdweather.com](https://app.birdweather.com).
3. Click **Test connection**, then **Save settings**.

## BirdNET-Pi

BirdNET-Pi sends each detection to Featherframe as a notification.

1. In the Featherframe webapp, set **Source** to **BirdNET-Pi**. It shows an Apprise URL and a notification body, each with a copy button.
2. In BirdNET-Pi, go to **Tools → Settings → Notifications**.
3. Paste the Apprise URL.
4. Set the notification body to the body from the Featherframe webapp, exactly as shown.
5. Save in BirdNET-Pi, then click **Save settings** in the Featherframe webapp.

The Featherframe webapp shows how many detections have arrived. Send a test notification from BirdNET-Pi to check.

**Shared secret (optional):** on your home network, set a shared secret so only your BirdNET-Pi can send detections. It's added to the end of the Apprise URL, so copy the URL again after you set it.

## BirdNET-Go

BirdNET-Go sends each detection to Featherframe through a webhook.

> [!NOTE]
> You need a BirdNET-Go release from October 2025 or later. If **Rules** asks you to update your database, update it first from BirdNET-Go's **System** page.

1. In the Featherframe webapp, set **Source** to **BirdNET-Go**, then click **Save settings**. It shows a webhook URL with a copy button.
2. In BirdNET-Go, go to **Settings → Notifications → Channels** and tick **Enable Push Notifications**.
3. Click **Add Provider** and fill it in:
   - **Service:** Webhook
   - **Webhook URL:** the URL from the Featherframe webapp
   - **HTTP Method:** POST
   - **Authentication:** None
   - **Provider Name:** Featherframe
   - **Notification Types:** Bird detections only

   Click **Save Provider**.
4. In the Featherframe webapp, click **Download rule**. In BirdNET-Go, open the **Rules** tab, click **Import**, and choose the downloaded file.

   To create the rule yourself instead, click **New Rule**:
   - **Name:** Featherframe
   - **Object Type:** Detection
   - **Event:** Detection Occurred
   - **Actions:** Push notification. Turn off **In-app notification**, or every detection also lands in BirdNET-Go's notification bell.
   - **Cooldown (seconds):** 0

   Click **Create**.

> [!IMPORTANT]
> Without this rule, BirdNET-Go sends only species it has never heard before.

To check the connection, click **Test Provider** on the **Channels** tab. Reload the Featherframe webapp: it shows **Test received**, and then how many detections have arrived.


**Shared secret (optional):** as with BirdNET-Pi, a shared secret is added to the end of the webhook URL. Copy the URL again after you set it.

## Local database

When Featherframe runs on the same device as BirdNET-Pi, it can read BirdNET-Pi's database file directly. Use this only if you can't set up [BirdNET-Pi notifications](#birdnet-pi).

1. Set **Source** to **Local database**.
2. Enter the database's location. The default is `~/BirdNET-Pi/scripts/birds.db`.
3. Click **Test connection**, then **Save settings**.

## Hide a species

Open **Blocked species** under **Detection source**, and enter one common or Latin name per line.

Set the confidence threshold in your detector, not in Featherframe.

If a source doesn't connect, see [Troubleshooting](Troubleshooting#detection-sources).
