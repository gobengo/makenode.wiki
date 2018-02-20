https://github.com/sudomesh/makenode/issues/19 mentions the challenge:

> Setting root password or ssh keys

What are ways that should work?

---

Principles
* Random root password
* root can't be brute forced
    * No remote login as root
* users
    * admin - ideally created with maintainer's public key, has sudo
    * installer - end-users or automation scripts should login with this at the beginning, and then disable the user once they're done.
    * sudomesh-maintainer - for when sudomesh folks want to be able to ssh in and upgrade stuff. 'admin' user can still limit sudomesh-maintainers permissions

At build:
* {admin, root, installer} {authorized_keys, password} can be provided
* The pattern we encourage is to provide a keypair or one-time-password for the installer user, then ssh in to configure, then disable the installer user. Future access through admin user.

At any point
* `pon-node-installer installer-user disable` - Hide or remove the 'installer' user
* `pon-node-installer installer-user enable` - Add or enable the 'installer' user
* peoplesopen-dash UI can be used to change passwords or pubkeys