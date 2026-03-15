# Alerts

Beszel lets each user configure alerts per system from the **Alerts** dialog.

## Threshold alerts

You can configure alerts for:

- CPU usage
- Memory usage
- Disk usage
- Bandwidth
- GPU usage
- Temperature
- Load average
- Battery

## Status alerts

Beszel has two separate status alerts:

- **System Down**: triggers when a system stays offline for **1 to 60 minutes**
- **System Online**: optional recovery notification when a system comes back online

`System Online` supports a wider delay range:

- **0 to 60 minutes**
- **2 to 23 hours**
- **1 to 7 days**

When one status alert is enabled, Beszel automatically creates the missing paired alert for the same system:

- enabling **System Down** creates **System Online** at **0 minutes** if it does not already exist
- enabling **System Online** creates **System Down** at **1 minute** if it does not already exist

Existing paired alert settings are preserved.
