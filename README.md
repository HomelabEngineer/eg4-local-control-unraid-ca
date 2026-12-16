<p align="center"><img src="images/maskable-512.png" width="128" alt="EG4 Local Control icon"></p>

# EG4 Local Control: Unraid Community Applications templates

The Unraid **Community Applications** template for
[EG4 Local Control](https://github.com/HomelabEngineer/EG4-Local-Control). EG4 Local Control
is a self-hosted replacement for the EG4 Monitor cloud portal for EG4 FlexBOSS inverters and
the GridBOSS.

* App source and documentation: https://github.com/HomelabEngineer/EG4-Local-Control
* Container image: `ghcr.io/homelabengineer/eg4-local-control:latest`
* Support: [GitHub issues](https://github.com/HomelabEngineer/EG4-Local-Control/issues)
* Sponsor: https://github.com/sponsors/HomelabEngineer

## Install on Unraid

### From Community Applications

1. Open the **Apps** tab and search for **EG4 Local Control**.
2. Click **Install** and check the settings:
   * **Data:** where settings, users and history are kept. The default is
     `/mnt/user/appdata/eg4-local-control`.
   * **Time zone:** for example `America/New_York`.
   * **Initial admin password** (optional): creates the user `admin`, so sign-in is
     required from the first start.
3. Click **Apply**, then open the **WebUI**. Go to **Setup**, then use **Scan network** or
   **Add device** for each inverter and the GridBOSS.

### Before it's listed, or to test changes

Install the template by hand:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-EG4-Local-Control.xml \
  https://raw.githubusercontent.com/HomelabEngineer/eg4-local-control-unraid-ca/main/templates/eg4-local-control.xml
```

Then go to **Docker → Add Container** and pick **EG4-Local-Control** from the Template list.

## Template settings

| Setting | Default | Notes |
|---|---|---|
| Network | Host | The network scan sees your LAN, and the app listens on port **8080**. |
| Data (`/data`) | `/mnt/user/appdata/eg4-local-control` | Settings, users, history (SQLite). Back it up. |
| Time zone (`TZ`) | `America/New_York` | Used for schedules, charts and daily totals. |
| Initial admin password (`WEB_PASSWORD`) | empty | Optional first admin account. |
| WebUI port *(advanced)* | 8080 | Only used with Bridge networking. |
| Log level *(advanced)* | `INFO` | `DEBUG` when troubleshooting. |
| Simulator *(advanced)* | empty | `1` to try the app with simulated devices. |
| Emergency: disable sign-in *(advanced)* | empty | `1` only if you're locked out. Clear it afterwards. |

**Port 8080 already in use?** Switch **Network Type** to **Bridge** and set **WebUI port**
to a free port. In Bridge mode the container can't see your LAN's address range, so type
your subnet (for example `192.168.1.0/24`) when scanning for devices.

**Using a USB-RS485 adapter?** Edit the container, click **Add another Path, Port, Variable,
Label or Device**, choose **Device** and enter the adapter, for example `/dev/ttyUSB0`. Wi-Fi
dongle and Modbus TCP users don't need this.

**Locked out?** Open the container's console (or SSH to Unraid) and run:

```bash
docker exec -it EG4-Local-Control python -m app.auth reset-password admin
docker exec -it EG4-Local-Control python -m app.auth reset-mfa admin   # lost authenticator
```

## Repository layout

```
ca_profile.xml                    maintainer profile shown in Community Applications
templates/eg4-local-control.xml   the Docker template
images/maskable-512.png           app icon
LICENSE                           MIT, covers the templates and docs in this repository
```

The container image has its own license, in the
[app repository](https://github.com/HomelabEngineer/EG4-Local-Control).

## Maintaining

* **New app version:** add an entry at the top of `<Changes>` in the template. The
  `:latest` image tag means users get the update through Unraid's normal *Check for Updates*.
  The template only needs editing when settings, paths or descriptions change.
* **Submitting or updating the listing:** go to https://ca.unraid.net/submit, sign in with
  your Unraid forum account, add this repository's URL, and run **Validate** and **Scan**
  before submitting. Run them again after changing the XML.
* **Support thread:** once you have an Unraid forum support thread, put its URL in
  `<Support>` in the template and add `<Forum>` to `ca_profile.xml`.
