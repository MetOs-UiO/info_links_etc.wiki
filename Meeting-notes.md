# Notes go here:

## 20.01.2026

## 27.01.2026

[Sigma2 documentation for Nird and HPCs](https://documentation.sigma2.no/)
[python packages on sigma2 machines](https://documentation.sigma2.no/software/userinstallsw/python.html)
[GEOFAG IT-resources](https://www.mn.uio.no/geo/english/services/it/help/servers/)

Geofag HPCs configs in `~/.ssh/config` if you usually connect from non-local network:
```
Host <machine name>
   User <your username>
   HostName <machine name>.uio.no
   ProxyJump <your username>@login.uio.no
   ControlMaster auto
   ControlPath ~/.ssh/%r@%h:%p
   ControlPersist 10m
```
If you need GUI programs on HPCs add this to your `~/.ssh/config`:
```
ForwardX11        yes
ForwardX11Trusted yes
```

