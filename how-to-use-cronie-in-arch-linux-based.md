1. first u must install cronie package using below command:
    sudo pacman -S cronie --needed
2. enable and start cronie service:
   sudo systemctl enable croine
   sudo systemctl start croine
3. to check that croine start successfuly:
    sudo systemctl status croine
         in result of above command u can see if there is an error
         and can see what job executed until now by cronie(cron daemon in arch)
4. to add new cron job:
   crontab -e
5. and to check if executed successfuly:
    sudo systemctl status croine

=================================================
sample script that send-notify on linux using bash script:
<script src="https://gist.github.com/aliakbarRashidi/0fc9081f4bff15c1671d37ca10c0ec2a.js"></script>

sample crontab -e content:
`*/1 * * * * echo 'This is a test title' >  crontest.txt
*/1 * * * * sudo -u aliakbar DISPLAY=:0 DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus notify-send 'Hello world!' 'This is an example notification.'
*/1 * * * * /home/aliakbar/auto_send_notify.sh # JOB_ID_2
`