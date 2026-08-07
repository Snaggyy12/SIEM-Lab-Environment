# SIEM Lab Environment

This repo documents my hands-on Wazuh SIEM lab.

## Recent progress — Wazuh install on the Ubuntu Manager VM

What I did
- Set up the Ubuntu VM with a graphical UI.
- Downloaded and ran the Wazuh installer on the manager VM.
- Watched the installer output shown in the screenshot (installer running on the Wazuh-Manager user session).

About the screenshot
- The installer checks OS compatibility and printed a warning that the current system may not exactly match Wazuh's recommended distributions — this is informational; the installer can still proceed but you should watch for errors.
- The installer then installed dependencies, added the Wazuh repository, and generated configuration files.
- Multiple TLS certificates were created (root, admin, indexer, filebeat, dashboard), and the installer created `wazuh-install-files.tar` which bundles keys, certs, and passwords.
- Finally, the installer started the Wazuh indexer installation.

Quick next checks
- Verify the install archive exists and inspect it:
  - `ls -lh wazuh-install-files.tar`
  - `tar -tvf wazuh-install-files.tar`
- Check service status:
  - `sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard filebeat`
- Follow logs for errors:
  - `sudo journalctl -u wazuh-indexer -f`
  - `sudo journalctl -u wazuh-dashboard -f`
  - `sudo tail -n 200 /var/ossec/logs/ossec.log`
- Access the dashboard at `https://<Wazuh-Server-IP>` (self-signed cert expected).

Security note
- `wazuh-install-files.tar` contains sensitive certificates and passwords. Move it to a root-only folder and restrict permissions if you keep it:
  - `sudo mkdir -p /root/wazuh-keys && sudo tar -xvf wazuh-install-files.tar -C /root/wazuh-keys && sudo chmod -R 700 /root/wazuh-keys`

That's the short summary of what happened during the install and what to check next.
