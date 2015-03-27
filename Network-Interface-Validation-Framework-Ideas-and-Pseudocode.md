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

###Process Implementation Ideas


* Parse (juju run "ip a" --all) to get interface -> ip mappings for each service node.

* Check that charms specifying network configs are on nodes that can communicate on the networks specified by the charm.
  * Extract list of charms which specify network configs and the specified network addresses.
  * Verify existence of service-node interfaces on specified networks for each service-node that houses a charm that specifies network configs - using ping check.
    -- This should run from something that can talk on all the nets. 
* Add charms with verified service-node network interfaces to validated list.



######Is this sounding legitimate to anyone, or a possibly a little much/maybe wrong direction? (feedback)