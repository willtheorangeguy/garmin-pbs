# Usage

## Oldest first

Select a guest and check its datastore and ID. Compare Last backup, Snapshots and Last verify. Overdue uses a 36-hour default. Run Configure.cmd threshold on the gateway to change it. Storage shows free GiB per volume.

## Unexpected backup time

Set monitoring.timezone in data/watch.json to an IANA name such as America/Winnipeg. Check the vm_name and vm_id labels if a guest is hard to identify.

## Navigation

| Action | Touch | Buttons |
| --- | --- | --- |
| Scroll | Swipe vertically | UP or DOWN |
| Open | Tap a row | START |
| Return | Swipe right | BACK |
| Refresh | Tap the list footer | Hold UP and select Refresh |

Hold UP on a row and choose **Pin / unpin**. At the top level, hold UP and select **Favourites** to find pinned rows. On readings with history, choose a graph covering one hour, 24 hours or seven days.

## Guest controls

1. On the gateway run `Configure.cmd host` with a restricted PVE account, then `Configure.cmd grant` for `pbs` and the exact guest ID and name.
2. Replace the watch token with the new grant token and turn on **Enable controls**. Refresh the guest list.
3. Hold UP on the eligible row. Map the PBS datastore to its PVE storage ID during setup. Check the VMID-name match and snapshot support. Select the backup action on the guest age row. A root-only grant excludes mounted media.
4. Check the target and confirm. Hold UP and open **Task status** to check completion.

!!! warning "Unknown result"
    Check PVE task history before retrying. The gateway blocks repeated requests for an outstanding unknown operation.
