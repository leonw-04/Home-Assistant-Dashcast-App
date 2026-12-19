# TECHO5 Dashcast – documentation

This app runs the official Dashcast server inside Home Assistant OS. It is intended for TECHO5 devices such as the Echo Show 8.

## 1. Create a dedicated Home Assistant user

Dashcast opens your dashboard as the Home Assistant user represented by its token.

1. Open **Settings → People → Users**.
2. Add a user named, for example, `dashcast`.
3. Leave **Administrator** turned off.
4. Sign in once as that user.
5. Open that user's profile, then **Security → Long-lived access tokens**.
6. Create a token and copy it. Home Assistant shows the token only once.

Do not use an administrator token. Dashcast is designed to show dashboards, not to provide an administrative browser session.

## 2. Configure the app

Open **Settings → Apps → TECHO5 Dashcast → Configuration**.

| Option | Value |
|---|---|
| Home Assistant URL | Usually `http://homeassistant:8123` from the app network |
| Home Assistant token | The token created for the non-administrator user |
| Dashcast key | A random secret of at least 16 characters |
| Web pages | Optional; leave empty unless you want to expose named web pages |
| Keep dashboard ready | Default `5m` |
| Number of warm dashboards | Default `4`; use the number of screens you expect to keep ready |

Generate a strong Dashcast key on a machine with OpenSSL:

```sh
openssl rand -base64 24
```

Paste the generated value into **Dashcast key**. Use the same key on every TECHO5 device connecting to this server.

The default URL `http://homeassistant:8123` uses Home Assistant's internal hostname on the Supervisor network. If Dashcast cannot reach Home Assistant with that address in your setup, use the Home Assistant VM's LAN address instead, for example `http://192.168.1.10:8123`.

Save the configuration, then start or restart the app.

## 3. Connect the Echo Show 8

The Echo Show and the Home Assistant app must be able to reach each other on your LAN.

1. Find the IP address of the Home Assistant VM.
2. Open the TECHO5 device setup page.
3. Open the **Screen** tab.
4. Under **Dashboard server**, enter the Home Assistant VM's LAN address and port, for example `192.168.1.10:9555`.
5. Enter the same Dashcast key you configured in the app.
6. Save. The setup page should report whether the connection succeeded.

The address entered on the device is the Home Assistant VM's LAN IP, not the internal hostname `homeassistant`.

## 4. Select a dashboard

In Home Assistant:

1. Open **Settings → Devices & services → Devices**.
2. Select your TECHO5 Echo Show 8 device.
3. In its **Configuration** section, set **Dashboard** to **Streamed**.
4. Choose the dashboard under **Dashboard to show**.
5. Optionally enable **Dashboard when idle** to show it instead of the clock.

On an Echo Show, swipe in from the left edge of the clock to open the dashboard.

## 5. Network and security

- Keep TCP port **9555** accessible only on your trusted home network.
- Do not create a router port-forward for TCP 9555.
- Use a dedicated, non-administrator Home Assistant account.
- Treat the Home Assistant token and Dashcast key as secrets.
- Anyone on a network that can reach the server and knows the key can view and interact with the dashboards.

The connection between the TECHO5 device and Dashcast is encrypted using the shared key.

## 6. Troubleshooting

### The app does not start

Open the app's **Log** tab. Dashcast exits if `HA_URL`, `HA_TOKEN` or `DASHCAST_KEY` is missing, or if the key is shorter than 16 characters.

### The Echo Show cannot connect

- Check that the app is running.
- Check that TCP port 9555 is enabled and reachable on the Home Assistant VM.
- Enter the Home Assistant VM's LAN IP and `:9555` on the TECHO5 setup page.
- Check that the key on the device exactly matches the app configuration.

### Dashcast cannot sign in to Home Assistant

Check `HA_URL` first. The default `http://homeassistant:8123` is the internal Supervisor-network address. If it does not resolve in your installation, use the Home Assistant VM's LAN address.

Also check that the token is complete and belongs to the dedicated user.

### Text-field keyboard does not appear

The TECHO5 device firmware must be new enough to support Dashcast keyboard forwarding. Update TECHO5 to a current release.

## Upstream project

- [TECHO5 Dashcast source and usage](https://github.com/HuskerMinion/techo5/tree/main/dashcast)
- [TECHO5 dashboard documentation](https://github.com/HuskerMinion/techo5/blob/main/docs/dashboards.md)
