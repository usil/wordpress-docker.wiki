To update this wordpress with the official https://wordpress.org/download/releases/ follow these steps

- Run `bash upgrade.sh`
- The previous bash will print a folder. Enter to that folder and execute: `docker compose -f docker-compose-upgrade.yml  up`
- If no errors, go to http://localhost, select the language and start the [database setup](https://github.com/usil/wordpress-docker/assets/3322836/0e89c25c-a460-4410-bfa5-e45b21bf3e4e)
- Enter these values in the database wizard step
  - Database Name: wordpress
  - Username: usr_wordpress
  - Password: changeme
  - Database Host: host.docker.internal:3306
  - Table Prefix: wp_
- Run the [installation](https://github.com/usil/wordpress-docker/assets/3322836/62a45112-3526-4487-b20a-36731850a222)
- If no errors yo will see this [page](https://github.com/usil/wordpress-docker/assets/3322836/e164343e-ce77-4b2d-a446-dc133b5fda96). Enter the following data if you are contributing to this repository or whatever you want for your own usage
  - Site Title: Wordpress
  - Username: admin 
  - Password : ohUCE0BX2t5TFT9Ygw
  - Your Email: admin@mail.com
- Click on "Install wordpress".
- If no errors you should see this [page](https://github.com/usil/wordpress-docker/assets/3322836/f39c5964-c69b-4984-9b4b-e4184fb105de)
- Validate if admin credentials work entering them in http://localhost/wp-admin/

If everything is ok, the final step is to generarte a dump of the database and save it in the database folder with name: database.sq.

You could use any mysql IDE (sqlyog, heydi, workbench, dbeaver, etc) or just this command inside of the workspace

```
docker exec -it wordpress-db-tmp   mysqldump -u root -pchangeme wordpress > ./database/database.sql
sed -i '1d' database/database.sql
```

Update the line #3 of this readme with the wordpress version and requirements. You coul get the information from here https://wordpress.org/download/

Finally push this code to your fork and or perform a pull request to this repository.