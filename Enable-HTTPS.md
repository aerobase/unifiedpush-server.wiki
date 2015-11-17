# NGINX settings
## Enable HTTPS
_**Warning**_

The Nginx config will tell browsers and clients to only communicate with your Unifiedpush instance over a secure connection for the next 24 months. By enabling HTTPS you'll need to provide a secure connection to your instance for at least the next 24 months.
By default, unifiedpush-server does not use HTTPS. If you want to enable HTTPS for ups.example.com, add the following statement to /etc/unifiedpush/unifiedpush.rb:

    # note the 'https' below
    external_url "https://ups.example.com"

Because the hostname in our example is 'ups.example.com', unifiedpush-server will look for key and certificate files called /etc/unifiedpush/ssl/ups.example.com.key and /etc/unifiedpush/ssl/ups.example.com.crt, respectively. Create the /etc/unifiedpush/ssl directory and copy your key and certificate there.

    sudo mkdir -p /etc/unifiedpush/ssl
    sudo chmod 700 /etc/unifiedpush/ssl
    sudo cp ups.example.com.key ups.example.com.crt /etc/gitlab/ssl/

For self-signed certificate, we can create the SSL key and certificate files in one motion by typing:

    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/unifiedpush/ssl/ups.example.com.key -out /etc/unifiedpush/ssl/ups.example.com.crt

Now run `sudo unifiedpush-ctl reconfigure`. When the reconfigure finishes your Unifiedpus instance should be reachable at https://ups.example.com.