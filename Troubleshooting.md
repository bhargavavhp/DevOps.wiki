Checking various logs:
 - /var/log/messages --> if kubelet is not working fine
 - if kubectl CLI is not working fine then check configs
 - journalctl -u kubelet (here -u is for giving service name)