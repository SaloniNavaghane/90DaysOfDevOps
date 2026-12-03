# Day 04

**Process commands**

Process is a program currently running
1) ps : list processes on current terminal
    ps aux : list the process in system

2) top: live running process

**Service**

Background component that provide functionality to application

1) systemctl status ssh : status of service ssh

2) systemctl list-units: asking linux manager to give unit u know including status

**Log**

Records of linux 

1) journalctl -u ssh : log of ssh service

2) tail -n 50: last 50 lines of log files