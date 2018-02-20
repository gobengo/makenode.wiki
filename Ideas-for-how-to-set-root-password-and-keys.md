https://github.com/sudomesh/makenode/issues/19 mentions the challenge:

> Setting root password or ssh keys

What are ways that should work?

---

Principles
* Random root password
* root can't be brute forced
    * No remote login as root
* create an installer user with reasonable permissions, and make it easy to deactivate that user after installation. users should use this

At build:
* root password can be provided
* root authorized_keys can be provided
* installer user is provisioned with random/provided password and/or authorized_keys

At any point
* `pon-node-installer installer-user disable` - Hide or remove the 'installer' user
* `pon-node-installer installer-user enable` - Add or enable the 'installer' user