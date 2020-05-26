# network
Get Rx/Tx usage.\
Get devices informations such as:
- MAC address
- Speed
- Controller\
and more !

# apcups
Monitor connected APC UPS. Collected data:
- Inline voltage
- Load
- Timeleft

# smart
Monitor S.M.A.R.T of HDD and SSD.\
- Terabytes Written (TBW)
- Temp
- Health
- Poweron Hours

# system
This module monitor basic system statistics including:
- CPU core usage and temperature
- System temperature (depending of your hardware, you may have less or more sensors)
- Memory usage
- Filesystem usage

# unbound
Gather statistics on single or multiple unbound DNS server.\
This module don't need to be installed on unbound server. It use the control port.

# raw_logs
It use inotifywatch to notify any changes on a file. Logs are sent to elasticsearch.

# certificates_expiration
Check for certificates expiration date.