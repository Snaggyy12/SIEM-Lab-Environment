# SIEM Lab Environment

This repo documents my hands-on Wazuh SIEM lab.

## Recent progress — Wazuh install on the Ubuntu Manager VM

What I did
- Set up the Ubuntu VM with a graphical UI.
- Downloaded and ran the Wazuh installer on the manager VM.
- Watched the installer output shown in the screenshot (installer running in the Wazuh-Manager user session).

About the screenshot
- The installer checks OS compatibility and prints a warning that the current system may not exactly match Wazuh's recommended distributions — informational, but worth watching for errors.
- The installer installs dependencies, adds the Wazuh repository, and generates configuration files.
- Multiple TLS certificates are created (root, admin, indexer, filebeat, dashboard), and the installer bundles keys/certs/passwords into `wazuh-install-files.tar`.
- The installer then starts the Wazuh indexer installation, proceeds to install the Wazuh manager, and provides the credentials needed to log in to the Wazuh web interface and access the dashboard.
