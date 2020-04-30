This guide runs you though a more detailed installation that includes prepping the application for production. Flask should never be run on it's default dev web server in production. For WSGI Gunicorn will be used and to proxy the connection and to provide tls/https Caddy v2. will be used.


### Create The Folder
``` mkdir /var/www ```

### Change Into Working Directory.
```cd /var/www```

### Git Clone The Repo (Developer Build)
git clone the repository: ```git clone https://github.com/kittymagician/COVID-19-Emergency-Response-Hub.git```

### Download the release and unzip (Release/Stable Build) - recommended 
For the stable release (recommended) download the current release  ```wget https://github.com/kittymagician/COVID-19-Emergency-Response-Hub/archive/v1.zip```

Unzip using the following command 
```unzip v1.zip```

### Install Dependencies on your server.
```pip3 -r requirements.txt```

### Sign Up For A Twilio Account
Visit https://www.twilio.com/try-twilio, Register an account. Top up the balance and purchase an sms compatible number. You will want to set the mobile phone's sms webhook to your server's hostname. for example domain.com/sms.

### Configure app.py with Twilio and user settings.
Edit the app.py with the Twilio API, Twilio number and your mobile number.
```
account_sid = "Twilio SID goes here" # Twilio SID
auth_token  = "Twilio Auth Token goes here" #Twilio Auth Token
responder_number = "Volenteer Phone Number goes here." # The number you want requests to forward to.
twilio_number = "Twilio Registered Number goes here." # The twilio SMS number you registered previously.
```

### Configure registration to allow the creation of your admin user.
Edit app.py and set ```USER_ENABLE_REGISTER = False``` to ```USER_ENABLE_REGISTER = True```

### Setup the database
Setup the database by running python3 createreportsdb.py.

### Run the app.py flask app.
```python3 app.py```

### Register your username.
visit serverip:5000/user/register and register your username.

### Kill Your Application.
Cntrl + C to terminate the flask application.

### Configure Registration To Allow The Creation Of Your Admin User.
**IMPORTANT!** Edit app.py from ```USER_ENABLE_REGISTER = True``` to set ```USER_ENABLE_REGISTER = False```

### Remove The Port.
In app.py **replace** ```app.run(host='0.0.0.0', port=5000, debug=False)``` **with** ```app.run(host='0.0.0.0', debug=False)```

### Install Gunicorn
```pip3 install gunicorn```

### Install Caddy
Download a binary from https://github.com/caddyserver/caddy/releases

Once downloaded untar the file and then move the Caddy binary to /usr/bin using the following command: ```sudo mv caddy /usr/bin/```

### Modify Caddyfile provided and change the parts that say "domain.com and youremail@domain.com" to your details..
```
domain.com {
    root * /var/www/COVID-19-Emergency-Response-Hub
    tls youremail@domain.com
    reverse_proxy localhost:5000
    header {
	X-Content-Type-Options nosnif
	X-Frame-Options DENY
	Referrer-Policy no-referrer-when-downgrade
   }
}
```
### Adapt Caddyfile
As Caddy now requires JSON configuration we will use the adapt command to take the Caddyfile in and process it with JSON for Caddy to read.
```caddy adapt```

### Run gunicorn
We will now kick off gunicorn. In the working directory run the following command.
```gunicorn --bind 0.0.0.0:5000 wsgi:app --daemon```

### Run caddy
Finally! we will run caddy as a transparent proxy and have tls enabled. Run this command inside the working directory.
```caddy run```

**Congratulations you have successfully configured and installed the software!**





