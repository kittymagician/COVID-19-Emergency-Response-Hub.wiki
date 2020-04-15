### Create The Folder
``` mkdir /var/www ```

### Change Into Working Directory.
```cd /var/www```

### Git Clone The Repo.
git clone the repository: git clone https://github.com/kittymagician/COVID-19-Emergency-Response-Hub.git

### Install Dependencies on your server.
```pip3 install flask, flask-user, flask-wtf, twilio```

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

### Kill your application.
Cntrl + C to terminate the flask application.

### Configure registration to allow the creation of your admin user.
**IMPORTANT!** Edit app.py from ```USER_ENABLE_REGISTER = True``` to set ```USER_ENABLE_REGISTER = False```

### Remove the port.
In app.py **replace** ```app.run(host='0.0.0.0', port=5000, debug=False)``` **with** ```app.run(host='0.0.0.0', debug=False)```

### create wscgi.py in the same folder as app.py.
create the file. include the following code.
```python
from app import app

if __name__ == "__main__":
        app.run()
```
### Install gunicorn
```pip3 install gunicorn```

### Install Caddy
Download a binary from https://github.com/caddyserver/caddy/releases
```sudo mv caddy /usr/bin/```

### Copy over this Caddyfile and change the parts that say "your domain and youremail" to your details..
```
yourdomain.com {
    root * /var/www/COVID-19-Emergency-Response-Hub
    tls youremail@domain.com
    reverse_proxy localhost:5000
}
```
### adapt Caddyfile
As Caddy now requires JSON configuration we will use the adapt command to take the Caddyfile in and process it with JSON for Caddy to read.
```caddy adapt```
### run gunicorn
We will now kick off gunicorn.
```gunicorn --bind 0.0.0.0:5000 wscgi:app --daemon```
### run caddy
Finally! we will run caddy as a transparent proxy and have tls enabled.
```caddy run```

**Congratulations you have successfully configured and installed the software!**





