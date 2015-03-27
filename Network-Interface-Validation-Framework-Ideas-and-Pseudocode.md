PingCheck Function Ideas

```python
def check_ip_exists_0(ip_address):
    """Check if ip exists using socket
    Caveat: This only works for ip addresses not fqdn.

    Return True if ip exists and False if not.

    Args:
        ip_address (str): ip address

    Returns:
        bool: True or False

    """
    try:
        if socket.gethostbyaddr(ip_adrress):
            return True
    except:
        return False


def check_ip_exists_1(network_address):
    """Check if ip exists using os.system.

    Return True if ip exists and False if not.

    Args:
        network_address (str): ip address or fqdn

    Returns:
        bool: True or False

    """

    response = os.system("ping -c 1 " + network_address)

    if response == 0:
      return True
    else:
      return False
```