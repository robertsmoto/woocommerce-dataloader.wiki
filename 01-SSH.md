The dataloader relies heavily on ssh to communicate between servers, and an .ssh config file is necessary to make things work. Here is an example of an .ssh config file.
# SSH config

```
Host 213.181.000.000
    Port 2022
    IdentityFile /home/user/.ssh/id_rsa_client

Host 139.59.000.000
    Port 22
    IdentityFile /home/userr/.ssh/id_rsa_wdp

```