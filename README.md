# A2E-TRI vibration sensor firmware

Firmware files and change log for the A2E-TRI vibration sensor from Lillie Systems.

- **Download:** [latest release](https://github.com/Lillie-Systems/a2e-tri-firmware/releases/latest)
- **What changed:** [CHANGELOG.md](CHANGELOG.md)

## Get notified about new firmware

**By email from GitHub** (needs a free GitHub account):

1. Sign in to GitHub and open this page.
2. Choose **Watch → Custom → Releases → Apply**.
3. In your GitHub settings, under **Notifications**, check that email is turned on.

**With an RSS reader** (no account needed):
`https://github.com/Lillie-Systems/a2e-tri-firmware/releases.atom`

**From us directly:** write to jl@lilliesystems.com and ask to be added to our firmware mailing list.

## Update a sensor

You need the sensor's password, and a PC on the same network as the sensor.

1. Read the change log for every version newer than the one you have. Look for **Action required**.
2. Download the `.sfb` file from the release.
3. Check the file (see below).
4. Open the [browser viewer](https://github.com/Lillie-Systems/browser-viewer), select the sensor and choose
   **Update Firmware…**.
5. Upload the file and follow the steps on the screen. An update takes about a minute.

Important:

- **Do not disconnect the network cable or the PoE power during the update.**
- **You cannot go back to an older version.** The sensor refuses it. If you have many sensors, update
  one first and check it.
- Sensors with V1030 or older do not restart by themselves for the update. Unplug the sensor and plug
  it in again when the viewer asks you to.
- Data streaming stops during the update.

## Check the file

Each release lists the SHA-256 checksum of its file. Compare it with your download:

- Windows (PowerShell): `Get-FileHash .\FILENAME.sfb`
- Linux: `sha256sum FILENAME.sfb`

The files are encrypted and signed. The sensor only installs files signed by Lillie Systems.

## Support

Write to jl@lilliesystems.com. Please include the firmware version and, if you can, the text in the `debug_str`
field of the sensor information.

## Terms

The firmware is for use with A2E-TRI sensors only. Copyright Lillie Systems Ltd. All rights reserved.
