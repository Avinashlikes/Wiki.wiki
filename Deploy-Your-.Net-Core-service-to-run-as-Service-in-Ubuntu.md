
> Step 1 :  Publish your dot net core service

> Step 2 :  Open file explorer in ubuntu

```sudo nautilus ```

> Step 3 : Paste that code into  ``` /opt/ServiceFolder ```

> Step 4 : Go to system folder  ```  cd /etc/systemd/system ```

> Step 5 : Edit one of the system service e.g:  ```gedit syslog.service & ```

> Step 6 : Duplicate this service by copying & pasting the same content into a new file

> Step 7 : This service file contains  mainly three section

```
  [Unit]

  [Service]

  [Install]

```
