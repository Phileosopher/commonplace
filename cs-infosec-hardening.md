
# Network and OS hardening

Making a [computer network](cs-networks.md) involves adding communication features between computers. By contrast, [network hardening](cs-infosec-cysec-network.md) involves *removing or disabling* all unnecessary features authorized users won't use.

The actual methods for hardening are often very, very common-sense:

- Turn off things you don't use, especially if they're internet-facing.
- Enable a firewall.
- Use [good passwords](cs-infosec-authentication.md).
- Keep all software [up to date](cs-software-versionctrl.md).
- Be suspicious of *everything* that's even remotely unusual.

While wired networks are safer than wireless, some natural threats exist on all networks.

- To avoid an ICMP flood, block ICMP packets in a firewall.
- To avoid DoS or DDoS, use an anti-DoS/DDoS device to filter traffic.
- To avoid a fraggle attack, disable IP broadcasting and use the firewall to block ICMP packets.

Wireless networks are particularly risky, since they're effectively a hub to all devices within physical range.

- To avoid wardriving, hide the SSID.
- To avoid WEP and WPA cracking, set up a stronger encryption protocol (at least WPA2).
- To prevent war driving, decrease the wireless access point's range and hide the SSID.
- To prevent war chalking use WPA2, enable MAC filtering and hide the SSID.
- To avoid evil twin attacks, deploy a Wireless Intrusion Prevention System (WIPS).
- To prevent a rogue access point on your network, enable switch port tracing, use monitor mode scanning, or use a rogue detector.

If the network is connected to the internet and [has a website](cs-software-webdev.md), it has other issues.

- To prevent injections, use server-side validation and sanitize *all* input data.
- To mitigate broken authentication, use multi-factor authentication and complex passwords.
- To avoid sensitive data exposure to man-in-the-middle attacks, encrypt all data in transit and disable caching.
- To avoid the risks of a misconfigured security policy, disable all unnecessary features and services and focus on hardening the OS itself.

Sadly, overflow attacks require some level of [software debugging](cs-software-redesign.md) to detect vulnerabilities in the code.

[Virtual machines](cs-distsys-vm.md) over a network (i.e., [cloud](cs-distsys-cloud.md)) present a host of other issues.

- Stay updated, since missing updates are often exploits waiting to happen.
- A compromised hypervisor can become a breached OS.
- Since VMs are so easy to spin up, there's a very real risk of "VM sprawl", where there are too many VMs with important information.
- By not monitoring VNet traffic, all sorts of issues come around.

## Specific network hardening tricks

Disable or remove Native VLAN, which carries untagged traffic that can be used in a double-tagging attack.

Stay aware of the secret codes that can reprogram your cellular service.

- To activate a diversion to voicemail, enter **21*(number), and deactivate with ##21#.
- To activate a redirect, enter *62*(number)#, and deactivate with ##62#.
- Remove all redirections with ##002#.
- Specific codes like ##197328640##, *#*#197328640#*#*, and #197328640# can activate a diagnostic mode for network testing and advanced hardware settings.
  - Record the information you find in it just in case, and make sure you also get the IMEI data from #06# or *#06# as well.

If you're particularly paranoid, make sure to change your devices' MAC address, since that MAC has the origination and likely information about the firmware on it.

## Routine tasks

As a general rule, do *not* download proprietary apps when you can use a web browser.

- Many people have become accustomed to downloading proprietary apps due to convenience, but most of the time the apps expand the attack surface and add tracking software.

## Browser actions

Web content is frequently insecure because it's often a hybrid of secure *and* insecure elements.

- This is especially egregious with web forms, which can send insecure content even when it's over HTTPS.

We can apply obfuscation in our own lives by using practices and technologies that make use of it, including:

- The secure browser Tor, which (among other anti-surveillance technologies) muddles our Internet activity with that of other Tor users, concealing our trail in that of many others.
- Some browser plugins and browsers provide data poisoning to hide your legitimate activity.

Have a burner browser to work with any suspicious situations.

- Even if you use privacy-minded things browser features (e.g. private windows, no cookies), some services will still detect other content in that browser.
- For this reason, have a "burner" browser that has absolutely nothing in it.
- Preferably, it should use a different framework (e.g., Firefox uses Gecko, Brave uses Chromium)

Always know what website you're going to before selecting it.

- Check the URL (whatever.com) instead of the label (Click To Go To This Website Now).
- You can usually right-click on desktops or long-press on mobile devices to learn information about the link before selecting it.
- This is harder than it seems if you have any [habits](habits.md) of opening emails or app links.
- Unshorten all URLs, since many of them will set ad tracking cookies.
  - Either get a browser plugin to remove tracking, or delete the back part of the URL that uses a unique identifier.
    - e.g., "website.com/blog-article/?ikhgajknic34uvhina51fdkn" means everything after the question mark is tracking data.
