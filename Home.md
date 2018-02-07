Running it on a server:

Using [this guide from Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04):
```bash
sudo npm install -g pm2
pm2 start jingo -- -c [CONFIG_FILE_FILEPATH]
pm2 startup systemd  # Then paste the output of this command like it tells you to
pm2 save
```