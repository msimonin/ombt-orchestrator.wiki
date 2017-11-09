# Roles

Mandatory roles to declare in the configurations `confs/x-y.conf` where `x` is the target platform, `y` the target bus.
Each role maps a component to install.

- `bus`
- `chrony`
- `chrony-server`
- `control-bus`
- `grafana`
- `ombt-client`
- `ombt-server`
- `ombt-control`
- `prometheus`
- `registry`
- `telegraf`

# Networks

- `internal_network` only use internally for the bus communication (e.g inter-qdr coordination)
- `control_network` use for everything else


