 SERVICE AND LOG 
What is nginx and how it work?
nginx is a web sever: secrectly program run on server, waiting for browser ask a web, and then reload that website
nginx is not compulsory to learn, but it was a real-world example for practicing importance skill
To manage 1 service : start,restart, stop, enable or disable; check status by sytemctl
To read log looking for the reason when incident occurs
To understand port: why 2 program could not use the same port?
To fix configuration safely: copy, fix, check by nginx -t, then apply

Step 1: Install nginx
sudo apt update  (update software list are able to install)
sudo apt install nginx -y (-y to say yes to all questions)

Step 2: Check status 
systemctl status nginx

Step 3: Examine web is running
sudo apt update
sudo apt install curl -y (curl is a browser without interface, it go knocking door and print content to your screen. You just only see HTML form)
sudo curl --version (view version)

curl http://localhost (you can see "Welcome to nginx" in html form) 
ss -tulpn | grep :80  (ss -tulpn: list port is open. grep:80 filter port 80 only)

Step 4: Stop, start,enable, disable and observation
sudo systemctl stop nginx (to inactive nginx once we check the nginx status)
curl http://localhost (you see something failed)
systemctl status nginx (status inactive = dead)
sudo systemctl start nginx (everything back to be active)
curl http://localhost ("Welcome to nginx")

Step 5: Read log
journalctl -u nginx -n 20 (20 line nearest of sevice nginx log; u = unit, n = line)
sudo tail /var/log/nginx/access.log (note: when i use this command i would cd /var/log/nginx first, and then i go sudo tail access.log) (Check some last line of log for recording in/out service)
sudotail /var/log/nginx/error.log (check some last line of log for recording error)

Test direct running on 2 terminal.
Terminal 1: 
sudo tail -f /var/log/nginx/access.log (-f continuity monitoring)
Terminal 2:
curl http://localhost (You will see new log is recording on terminal 1. press Ctrl + C to exit)

Step 6: Change website content
echo "<h1>Hello form Kali's server</h1>" \ sudo tee /var/www/html/index.html ( | sudo tee replace > file becuase > do shell implement, but shell does not have permission to write in system foldes, sudo tee has) (/var/www/html/index.html is home page that nginx is returning)
curl http://localhost 

Step 7: Intent damage a file
Copy that file as a backup:
sudo cp /etc/nginx/nginx.conf /etc/nginx/nghinx.conf.bak (nginx.conf.bak for backup file)  
sudo nano /etc/nginx/nginx.conf (add innocent line "abc xyz" below "user www-data" and save it ctr + o ->enter -> ctrl + x)

Examine:
sudo nginx -t (-t is checking configuration, it reports "unknow directive "acb")
sudo systemctl restart nginx (restart is failed)
sudo systemctl status nginx (status failed)
journalctl -xeu nginx -n 20 (read log x= read in detail, e = last line of log, u = units)

How to recover it?
sudo cp /etc/nginx/nginx.conf.bak /etc/nginx/nginx.conf
sudo nginx -t
sudo systemctl restart nginx
Purpose : familiar with copy, backup file, fix, check, and apply

Step 8: Intent damage seconds ways
sudo systemctl stop nginx
sudo python3 -m http.server 80 & (python occupies port 80, python3 -m http.server : invoke python3's built-in web server module to server a list of file or an index.html page form the directory you are currently in)
sudo systemctl start nginx
journalctl -u nginx -n 20 (report error : Address already in use)

Let find who take port 80:
sudo ss -tulpn | grep :80

let turn it off:
sudo pkill -f "http.server 80" (pkill send terminated signal to process is running; -f find full command line)
sudo systemctl start nginx
curl http://localhost

Step 9: Automate boot machine
systemctl is-enable nginx (ask for short status respons)
sudo systemctl disable nginx
systemctl is-enable nginx
sudo systemctl enable nginx


