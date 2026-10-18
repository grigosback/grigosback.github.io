---
layout: single
title: "A Home Assistant wall panel with a Raspberry Pi"
permalink: /projects/home-automation/wall-panel/
toc: true
toc_sticky: true
---

<!-- TODO: add a photo of the panel on the living room wall here -->

# Why a wall panel?
For a long time, the only way to control the house was through the Home Assistant app on our phones. That works, but it's not very practical when you are sitting on the sofa and want to turn off the lights, or when a visitor wants to know if the heating is on. I wanted something fixed on the living room wall that anyone could use without unlocking a phone, opening an app and finding the right dashboard.

I had a Raspberry Pi 4 (8 GB) lying around that I had used in the past for some experiments and a speed test (or two), and a 10.1" touchscreen that connects through HDMI for the image and USB for the touch. So the plan was simple: boot the Pi, open the Home Assistant dashboard in a fullscreen browser, and hang it on the wall.

Of course, it wasn't that simple. As the name of this website says, mistakes were made, and I'll tell you about all of them, because most of them are the kind of thing that can make you lose an entire afternoon.

## A small confession about AI
In the [About]({% link about.md %}#will-i-use-ai) section I said that I wanted to keep the use of AI to the bare minimum. Well, for this project I broke my own rule: I did the whole setup together with [Claude Code](https://claude.com/claude-code), giving it SSH access to the Pi and to my Home Assistant instance, while I was the one looking at the screen and touching it. It was an interesting experiment, mostly because the AI also made mistakes (a lot of them), and debugging them together was a good reminder that you still need to understand what is going on under the hood. Everything below is what we ended up with, explained so that you can reproduce it without any AI.

# The hardware
- **Raspberry Pi 4 Model B**, 8 GB of RAM. 2 GB would be enough for a dashboard, but the camera streams in Chromium appreciate the extra memory.
- **10.1" HDMI touchscreen**, 1280x800. The panel reports itself as "MPI107" over HDMI and the touch controller shows up as a "QDtech MPI1001" USB HID device. Remember this, because I spent quite some time thinking it was a 1024x600 panel.
- A **64 GB microSD card**.
- A micro-HDMI to HDMI cable. The Pi 4 has **two** micro-HDMI ports, and which one you use matters more than you'd think.

# The software stack
I started from [this tutorial by Pi My Life Up](https://pimylifeup.com/raspberry-pi-home-assistant-kiosk/), which is a good starting point, but I changed quite a few things:

- **Raspberry Pi OS Lite (64-bit)**, the latest one based on Debian 13 "trixie". No desktop, nothing that I don't need.
- **X11 + Openbox** instead of a bare X server. Without a window manager, Chromium's fullscreen mode doesn't always behave, and some people in the tutorial comments reported login loops that were fixed by installing Openbox.
- **Chromium in kiosk mode**, started by a small script that restarts it if it ever crashes.
- A **separate user without sudo** for the graphical session. If someone manages to escape the browser using the touchscreen, they shouldn't be able to become root.
- **[WallPanel](https://github.com/j-a-n/lovelace-wallpanel)** (installed through HACS) to hide the sidebar and show a photo slideshow from my [Immich](https://immich.app/) server when nobody is using the panel.
- A small **MQTT agent** on the Pi, so that Home Assistant can turn the screen on and off, and restart or shut down the Pi.
- A **read-only root filesystem**, so that pulling the plug never corrupts the SD card.

# Step 1: Preparing the SD card (without keyboard)
I didn't want to connect a keyboard to the Pi to configure it, so everything was done before the first boot. Recent Raspberry Pi OS images use **cloud-init**, which reads its configuration from files on the boot partition. So after downloading the image and verifying its checksum, I wrote it to the card:

```bash
xzcat 2026-10-06-raspios-trixie-arm64-lite.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
```

Please, **triple-check** that `/dev/sdX` is your SD card and not one of your disks. `lsblk` is your friend here: the card is the small removable disk (`RM` = 1).

Then I mounted the `bootfs` partition and replaced the example `user-data` file with this one. It creates a user called `kiosk` that can only log in through SSH with my public key, without a password:

```yaml
#cloud-config
hostname: ha-kiosk
manage_etc_hosts: true
timezone: Europe/Amsterdam
locale: en_US.UTF-8

users:
  - name: kiosk
    gecos: HA Kiosk
    groups: [sudo, adm, video, render, input, audio, plugdev, netdev, gpio]
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    lock_passwd: true
    ssh_authorized_keys:
      - ssh-ed25519 AAAA... your-public-key

ssh_pwauth: false
disable_root: true

runcmd:
  - [systemctl, enable, --now, ssh]
```

And the `network-config` file, for the Wi-Fi:

```yaml
network:
  version: 2
  wifis:
    wlan0:
      dhcp4: true
      optional: true
      regulatory-domain: NL
      access-points:
        "MyWiFi 5 GHz":
          password: "<64 hex characters>"
        "MyWiFi 2.4 GHz":
          password: "<64 hex characters>"
  ethernets:
    eth0:
      dhcp4: true
      optional: true
```

The `password` field accepts the WPA passphrase in plain text, but I didn't like the idea of leaving my Wi-Fi password in a text file on the card, so I stored the hashed PSK instead. It's calculated from the passphrase and the SSID:

```bash
python3 -c 'import hashlib,sys; print(hashlib.pbkdf2_hmac("sha1", sys.argv[1].encode(), sys.argv[2].encode(), 4096, 32).hex())' 'my-wifi-password' 'MyWiFi 5 GHz'
```

Keep in mind that the hash is still enough to join the network, it just hides the actual password.

Finally, I added `cfg80211.ieee80211_regdom=NL` at the end of `cmdline.txt` (it's a single line, don't add a new one), so that the Wi-Fi radio knows which country it's in from the very first boot.

After 2 or 3 minutes, the Pi was on the network and I could SSH into it. So far, so good.

# Step 2: The screen that didn't want to show anything
The first problem appeared immediately: the screen was completely black. Not even the text console.

After some digging, it turned out that this panel **doesn't tell the Pi that it's connected**. HDMI has a "hotplug detect" signal that the monitor uses to say "hey, I'm here", and the Pi uses it to decide if it should enable the output. My panel either doesn't drive that line or drives it badly, so for the Pi, both HDMI ports were "disconnected":

```bash
$ cat /sys/class/drm/card1-HDMI-A-*/status
disconnected
disconnected
```

The fix was to force the output on with a kernel parameter in `cmdline.txt`, something like `video=HDMI-A-1:1280x800@60D` (the `D` at the end means "force enabled"). And here came my first big mistake: I assumed the panel was 1024x600 (because that's what most 10" panels with that touch controller are) and I also forced the wrong port. I'll come back to this later.

# Step 3: The kiosk session
With the screen showing the console, it was time to install the graphical part:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install --no-install-recommends xserver-xorg xinit openbox chromium \
    x11-xserver-utils xdotool fonts-dejavu-core fonts-noto-color-emoji
```

Then I created the unprivileged user that will run the session:

```bash
sudo useradd -m -s /bin/bash -G video,render,input,audio display
```

To make it log in automatically on the physical console, I added a systemd override for `getty@tty1` in `/etc/systemd/system/getty@tty1.service.d/autologin.conf`:

```ini
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin display --noclear %I $TERM
```

When `display` logs in on `tty1`, its `~/.bash_profile` starts X (and only there, so an SSH session doesn't try to do the same):

```bash
if [ -z "$DISPLAY" ] && [ "$(tty)" = /dev/tty1 ]; then
  exec startx -- -nocursor
fi
```

The `-nocursor` hides the mouse pointer, which is useless on a touchscreen. Then `~/.xinitrc` just contains `exec openbox-session`, and Openbox runs `~/.config/openbox/autostart`:

```bash
# The panel's EDID mode is rejected by the Pi 4 (odd horizontal timings), so use an even version of it
xrandr --newmode 1280x800_even 80.00 1280 1368 1414 1480 800 804 809 850 +hsync +vsync
xrandr --addmode HDMI-1 1280x800_even
xrandr --output HDMI-2 --off --output HDMI-1 --mode 1280x800_even --pos 0x0 --primary

# Never blank on a timer, but keep DPMS enabled so Home Assistant can turn the panel off
xset s off
xset s noblank
xset +dpms
xset dpms 0 0 0
xset r off   # no key auto-repeat (more on this later)
/usr/local/bin/kiosk-browser &
```

And finally, `/usr/local/bin/kiosk-browser`, which waits for Home Assistant to be reachable and keeps Chromium running forever:

```bash
#!/bin/bash
URL=http://homeassistant.local:8123/dashboard-home
PREFS="$HOME/.config/chromium/Default/Preferences"

while true; do
  # Wait for HA so Chromium doesn't get stuck on an error page after a power cut
  until curl -sf -o /dev/null --max-time 5 "$URL"; do sleep 5; done

  # Pretend the last run exited cleanly, so no "Restore pages?" bubble
  if [ -f "$PREFS" ]; then
    sed -i 's/"exited_cleanly":false/"exited_cleanly":true/; s/"exit_type":"[^"]*"/"exit_type":"Normal"/' "$PREFS"
  fi

  chromium \
    --kiosk "$URL" \
    --noerrdialogs \
    --disable-infobars \
    --disable-session-crashed-bubble \
    --no-first-run \
    --password-store=basic \
    --overscroll-history-navigation=0 \
    --disable-pinch \
    --disable-features=Translate \
    --check-for-update-interval=31536000

  sleep 2
done
```

A few of those flags deserve an explanation:
- `--password-store=basic` avoids a popup asking to unlock a keyring that doesn't exist.
- `--overscroll-history-navigation=0` prevents a swipe from going "back" to the previous page.
- `--disable-pinch` prevents accidental zooming with two fingers.

I also added a Chromium policy in `/etc/chromium/policies/managed/kiosk.json` to disable the password manager, the translation bar and autofill, because otherwise Chromium asks if you want to save the password right after logging in:

```json
{"PasswordManagerEnabled": false, "TranslateEnabled": false, "AutofillAddressEnabled": false, "AutofillCreditCardEnabled": false}
```

And since Raspberry Pi's Wi-Fi power saving is known to cause random disconnections, I disabled it in `/etc/NetworkManager/conf.d/wifi-powersave-off.conf`:

```ini
[connection]
wifi.powersave = 2
```

# Step 4: A dedicated Home Assistant user
I didn't want the wall panel to be logged in with my admin account, so I created a new user in Home Assistant called `kiosk`, **without admin rights** and with the "Can only log in from the local network" option enabled. If someone steals the panel (or a visitor gets curious), the worst thing they can do is turn on the lights.

To log in, I didn't have a keyboard connected, so I typed the credentials remotely with `xdotool`. The first attempt failed with the username field showing `kkkkkkkkkkkkkkkkkkk...`. The Pi was slow enough that X interpreted the simulated key presses as keys being held down, and auto-repeat kicked in. Disabling auto-repeat (`xset r off`) and typing slower (`xdotool type --delay 80`) fixed it. Be careful with this, because Home Assistant bans your IP after 5 failed login attempts by default.

Also, don't forget to tick **"Keep me logged in"**, otherwise you'll have to log in again every time Chromium restarts.

# Step 5: The wrong port and the wrong resolution
At this point the dashboard was showing, but it was small, not covering the entire screen. Since I was convinced that the panel was 1024x600, I switched the output to that resolution and... the screen went black again. And here comes a lesson that I learned the hard way: **a screenshot taken on the Pi only shows what the Pi is rendering, not what the panel is actually displaying**. For a while, every screenshot looked perfect while the panel was completely black.

What really happened was this:
1. Because I had forced **both** HDMI outputs on, X created a 1920x1080 desktop on the first port and a 1024x768 one on the second.
2. The panel was connected to the **first** port (`HDMI-1`), and it was showing the 1920x1080 picture with a 1024x768 Chromium window in the corner. That's why the dashboard looked "small".
3. Thinking that `HDMI-1` was a phantom output, I turned it off. Black screen.

Once I turned `HDMI-1` back on, the panel started sending its EDID (the information a monitor sends to describe itself), and it said very clearly: **"MPI107", 1280x800**. Not 1024x600.

But there was one more surprise. When I tried to use the exact mode from the EDID, I got this error:

```
xrandr: Configure crtc 0 failed
```

The Raspberry Pi 4's HDMI controller requires **all horizontal timings to be even numbers**, and this panel's mode has a horizontal sync width of 45 pixels. Changing the sync end from 1413 to 1414 (a sync width of 46) made the Pi happy, and the panel didn't even notice. That's the `1280x800_even` mode you saw in the `autostart` file above.

# Step 6: Why does it take 10 seconds to change a tab?
With the image finally looking great, I noticed that the touch response was terrible. Changing to a different tab of the dashboard took around 10 seconds. My first suspect was Chromium rendering everything in software, but no, it was using the GPU correctly. The real culprit was this:

```
$ top
  PID USER      %CPU  COMMAND
 1274 display  100.0  Xorg
  489 root      45.5  irq/45-vc4 hdmi hpd disconnected
  488 root      36.4  irq/44-vc4 hdmi hpd connected
```

Remember the hotplug signal that the panel didn't drive correctly? It wasn't just missing, it was **flapping around 25 times per second** between "connected" and "disconnected". Every one of those changes generated an event that made X re-probe all the displays, which kept Xorg at 100% of one CPU core, and the kernel log was being flooded with 55 messages per second about HDMI audio.

The fix was a parameter of the `vc4` graphics driver that tells it to ignore the hotplug line and consider the port always connected. I removed the old `video=` parameters and added this to `cmdline.txt` instead:

```
vc4.force_hotplug=1
```

It's a bitmask, where bit 0 is the first HDMI port. After that, the interrupts went from 25 per second to zero, Xorg disappeared from the top of the list, and the dashboard became responsive.

# Step 7: A photo screensaver with Immich
When nobody is using the panel, I wanted it to show photos instead of a static dashboard. [WallPanel](https://github.com/j-a-n/lovelace-wallpanel) does exactly that, and it supports Immich as a source. You configure it at the top of the dashboard's raw configuration, and the nice thing is that it supports **per-user profiles**, so I could enable it only for the `kiosk` user, without affecting how the dashboard looks on our phones:

```yaml
wallpanel:
  enabled: false
  profiles:
    user.kiosk:
      enabled: true
      hide_sidebar: true
      hide_toolbar: false
      idle_time: 120
      display_time: 20
      image_url: immich+http://127.0.0.1:2283/api
      immich_api_keys:
        - proxy
      immich_album_names:
        - Home Assistant
      immich_shared_albums: false
      immich_resolution: preview
      image_fit_landscape: cover
      image_fit_portrait: contain
```

You might be wondering why the Immich URL points to `127.0.0.1` and why the API key is just `proxy`. There are two reasons.

The first one is that WallPanel fetches the photos **from the browser**, and Immich doesn't send CORS headers, so Chromium blocks every request coming from a page served by a different origin (Home Assistant). WallPanel's documentation suggests putting a reverse proxy in between. So I installed nginx on the Pi, listening only on the loopback interface:

```nginx
server {
    listen 127.0.0.1:2283;

    location /api/ {
        add_header Access-Control-Allow-Origin "http://homeassistant.local:8123" always;
        add_header Access-Control-Allow-Headers "x-api-key, content-type, accept" always;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
        add_header Access-Control-Max-Age 86400 always;
        if ($request_method = OPTIONS) {
            return 204;
        }

        include /etc/nginx/immich-api-key.conf;
        proxy_hide_header Access-Control-Allow-Origin;
        proxy_pass http://<immich-ip>:2283;
    }
}
```

The second reason is that the dashboard configuration can be read by any Home Assistant user, so if I put the real API key there, everyone in the house could read it. Instead, the proxy **injects the real key** from a file that only root can read (`/etc/nginx/immich-api-key.conf`):

```nginx
proxy_set_header X-Api-Key "<the real API key>";
```

That way, the dashboard only contains a placeholder, and the proxy only accepts connections from the Pi itself. I also created the API key in Immich with read-only permissions over albums and assets.

And the last mistake of this section: the first time the screensaver started, it was completely black. Looking at nginx's access log, I saw that WallPanel was only requesting `/api/albums?isShared=true`. It turns out that the `immich_shared_albums` option is sent directly as that filter, and it's `true` by default, so it **only** looks at shared albums. My album wasn't shared, so it got an empty list. Setting `immich_shared_albums: false` fixed it.

# Step 8: Turning the screen off from Home Assistant
A screen that's always on in the living room, showing photos in the middle of the night, is not ideal. I wanted Home Assistant to turn it off at night and back on in the morning or when someone turns on the lights.

Instead of giving Home Assistant SSH access to the Pi, I wrote a small Python script that connects to my MQTT broker (the Mosquitto add-on) and uses **MQTT discovery** to create a "HA Kiosk" device in Home Assistant with:
- A **Screen** switch, which runs `xset dpms force on/off` and reports the real state by checking `xset q` every 5 seconds.
- A **Reload browser** button, which kills Chromium (the `kiosk-browser` loop starts it again).
- **Restart** and **Shut down** buttons.

The core of it is quite simple. The script publishes a discovery message for each entity, and then listens for commands:

```python
def on_message(client, userdata, msg):
    payload = msg.payload.decode().strip()
    if msg.topic == "ha-kiosk/screen/set" and payload in ("ON", "OFF"):
        x("xset", "dpms", "force", payload.lower())
    elif msg.topic == "ha-kiosk/cmd/reload_browser":
        subprocess.run(["pkill", "-u", "display", "-x", "chromium"])
    elif msg.topic == "ha-kiosk/cmd/restart":
        subprocess.run(["systemctl", "reboot"])
    elif msg.topic == "ha-kiosk/cmd/shut_down":
        subprocess.run(["systemctl", "poweroff"])
```

where `x()` runs an X command as the `display` user using `setpriv` (my first version used `runuser`, which wrote two lines to the system log every 5 seconds). The script runs as a systemd service, and it uses a dedicated Home Assistant user to log in to the broker, because the Mosquitto add-on accepts Home Assistant users as MQTT credentials.

Important detail: `xset dpms force off` only works if DPMS is **enabled**, which is why the `autostart` file has `xset +dpms` followed by `xset dpms 0 0 0` (enabled, but with all the timeouts disabled). With this panel, turning DPMS off really turns off the backlight, and touching the screen turns it back on.

Then, two automations:
- **Screen off**: when the sun is below the horizon and the living room and dining room lights have been off for 5 minutes. If someone touches the screen while the lights are still off, it turns off again after 5 minutes.
- **Screen on**: when one of those lights is turned on, and every morning at 07:00.

I first thought about using the person detection of the living room camera to know if someone was in the room, but when I checked its history, it hadn't detected anyone for more than a day, while we were definitely at home. So the lights turned out to be a more reliable indicator.

# Step 9: Making it bulletproof
Two last things:

**A fixed IP**. I added a DHCP static mapping in pfSense for the Pi's Wi-Fi MAC address, so it always gets the same IP.

**A read-only filesystem**. A Raspberry Pi that gets its power cut while writing to the SD card is a Raspberry Pi with a corrupted SD card sooner or later. Raspberry Pi OS comes with support for an overlay filesystem, which keeps all the changes in RAM and discards them on reboot:

```bash
sudo apt install overlayroot
sudo raspi-config nonint do_overlayfs 0
sudo reboot
```

This also makes the boot partition read-only. The important thing is to do this **at the very end**, after logging in to Home Assistant, because the login token is stored in Chromium's profile and it has to be saved in the "real" filesystem. From now on, if I want to change anything on the Pi, I have to disable the overlay (`sudo raspi-config nonint do_overlayfs 1`), reboot, make the changes, enable it again and reboot once more. A bit annoying, but it means I can unplug the panel whenever I want.

# Lessons learned
- **Cheap HDMI panels lie** (or say nothing at all). If the screen stays black, check `/sys/class/drm/*/status` and don't trust the "disconnected" status blindly.
- **Check which HDMI port you are using.** It sounds obvious, but it cost me a lot of time.
- **A screenshot of X is not a picture of the panel.** If someone is in front of the screen, ask them what they see.
- **The Pi 4 needs even horizontal timings**, so if `xrandr` refuses a mode, round them up.
- **If something is slow, look at `top` before blaming the browser.** A flapping hotplug signal can eat an entire CPU core.
- **Read the access logs.** The black screensaver was solved in 2 minutes by looking at which requests WallPanel was making.

Feel free to leave a comment if you have any questions, or if you are fighting with a similar panel!
