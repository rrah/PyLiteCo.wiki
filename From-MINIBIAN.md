    apt-get install -y raspi-config nano sudo htop screen curl 
    adduser avstaff  
    usermod -a -G sudo avstaff  
    usermod -a -G dialout avstaff  
    sed "s/PermitRootLogin yes/PermitRootLogin no/" -i.bak /etc/ssh/sshd_config  
    sudo service ssh restart  

add to root crontab  

    */5 * * * * NEWHOSTNAME="$(wget http://yorkie/echolight.php?key=hostname -q -O -)"; sed "s/CLIENTHOSTNAME=.*/CLIENTHOSTNAME=\"$NEWHOSTNAME\"/" -i.bak /etc/default/hobbit-client