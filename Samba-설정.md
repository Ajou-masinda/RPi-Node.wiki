    sudo vi /etc/samba/smb.conf

맨밑에 다음 코드 추가

    [pi]
       comment = Pi samba
       path = /home/pi
       writeable = yes
       browseable = yes
       valid users = pi

Password 설정

    sudo smbpasswd -a pi