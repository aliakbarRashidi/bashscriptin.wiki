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
[sample script.sh](https://gist.github.com/aliakbarRashidi/0fc9081f4bff15c1671d37ca10c0ec2a)

sample crontab -e content:
[sample cron file.txt](https://gist.github.com/aliakbarRashidi/43867cde670eb474a545f4a4a1d4ab10#file-cron-job-example-txt)