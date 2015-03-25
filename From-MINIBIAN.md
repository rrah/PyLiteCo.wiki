    apt-get install -y raspi-config nano sudo htop screen curl 
    adduser avstaff  
    usermod -a -G sudo avstaff  
    usermod -a -G dialout avstaff  
    sed "s/PermitRootLogin yes/PermitRootLogin no/" -i.bak /etc/ssh/sshd_config  
    sudo service ssh restart
    crontab -l | { cat; echo "*/5 * * * * /usr/local/lib/PyLiteCo/xymonhost.sh"; } | crontab -