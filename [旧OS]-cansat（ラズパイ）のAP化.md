# AP化
## Access Point Setup  
* If you want to use Raspberry Pi remotely in **No Wi-fi** environment, you may want to use your Rasberry Pi as Wi-fi access point. Then go to `setup/ap` and run `setup_ap.sh`
  
  ```
  sudo bash setup_ap.sh
  ```
  
* Once you activate access point, you cannot connect your Raspberry Pi to other Wi-fi networks. So you can turn it off by running `ap_off.sh`. If you want to re-activate, then, run  `ap_on.sh`
  ```
  sudo bash ap_on.sh
  ```

* If you want to check the ip address when pi is an access point, go to `setup/ap` use comand `cat`
  ```
  cat setup_ap.sh
  ```
  or
  ```
  cat ap_on.sh
  ```
