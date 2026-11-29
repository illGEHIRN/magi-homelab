# Runbooks
Step-by-step procedures to rebuild the lab.

## Shape
A useful blueprint which the runbooks follow.

1. *Purpose:* one sentence on what **it** achieves
2. *Prerequisites:* e.g. Proxmox installed, wiped disks ...
3. *Steps:* numbered, each with its commands and what you should see, do next
4. *Verification:* how to confirm it worked
5. *Rollback:* how to undo it, e.g. zpool destroy

## Notation

GUI paths are written as the clicks in the Proxmox web GUI, separated by `→`:

- *Datacenter → Storage* - the **Datacenter** level (top of the sidebar, settings for all nodes)
- *balthasar-2 → Disks → ZFS* - the **node** level (click the node name in the sidebar, settings for that one machine)
- *balthasar-2 → Shell* - a root shell on the node, same as SSH
- Commands are written as `inline code` or in code blocks and are run in that Shell
