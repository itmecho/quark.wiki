This page shows you how quark might be used with docker.

Let's say that you have a package of code with the file `config/myapp.yml` inside. You want to mount your code into the docker image when it's built and then use the container in multiple environments, for example: qa and production. When you package your code, make sure to put your placeholder strings in your config file. It might look something like this:

```yaml
myapp:
  database:
    host:     MYAPP_DB_HOST
    user:     MYAPP_DB_USER
    password: MYAPP_DB_PASSWORD
    port:     MYAPP_DB_PORT
```

This will mean that when the container is deployed using the `docker run` command, this template will be ready for quark to update. Now we need to create the docker image! This can be done using the following files:

**Dockerfile**
```dockerfile
FROM ubuntu:14.04
MAINTAINER John Doe <john@doe.com>

ADD files/quark        /usr/bin/quark
ADD files/myapp.tar.gz /opt/myapp
ADD files/run-script   /run-script

CMD [ "/run-script" ]
```

**files/run-script**
```sh
#!/bin/bash

/usr/bin/quark -p 'MYAPP_' || { exit 1; }

/opt/myapp/bin/start.sh # Or however you run your app
```

After a quick `docker build`, everything is ready! Now all you need to do is run the built image and set the required environment variables. 

## CLI Example
An example command might looks like this, using the image name myuser/myapp:

```sh
~$ sudo docker run -d \
     --name myapp \
     -p 80:80 \
     -e MYAPP_DB_HOST='/opt/myapp/config/myapp.yml:db.myapp.com' \
     -e MYAPP_DB_USER='/opt/myapp/config/myapp.yml:admin' \
     -e MYAPP_DB_PASSWORD='/opt/myapp/config/myapp.yml:letmein' \
     -e MYAPP_DB_PORT='/opt/myapp/config/myapp.yml:3306' \
     myuser/myapp
```

A quick `docker logs` of the container shows that everything was replaced and myapp started successfully!

```sh
~$ sudo docker logs myapp
+  starting quark...
+  searching for environment variables starting with 'MYAPP_'...
+  found 4 environment variables!
+  processing 4 unique keys in '/opt/myapp/config/myapp.yml'...
+  replacing 'MYAPP_DB_PORT' in '/opt/myapp/config/myapp.yml' with '3306'...
+  replacing 'MYAPP_DB_HOST' in '/opt/myapp/config/myapp.yml' with 'db.myapp.com'...
+  replacing 'MYAPP_DB_PASSWORD' in '/opt/myapp/config/myapp.yml' with 'letmein'...
+  replacing 'MYAPP_DB_USER' in '/opt/myapp/config/myapp.yml' with 'admin'...
+  successfully processed 4 environment variable in 1 files!
My App listening on port 80...
```

## Env File Example
An example command might looks like this, using the image name myuser/myapp:

```sh
~$ sudo docker run -d \
     --name myapp \
     -p 80:80 \
     --env-file /tmp/myapp.envs \
     myuser/myapp
```

**/tmp/myapp.envs**
```sh
MYAPP_DB_HOST=/opt/myapp/config/myapp.yml:db.myapp.com
MYAPP_DB_USER=/opt/myapp/config/myapp.yml:admin
MYAPP_DB_PASSWORD=/opt/myapp/config/myapp.yml:letmein
MYAPP_DB_PORT=/opt/myapp/config/myapp.yml:3306
```

A quick `docker logs` of the container shows that everything was replaced and myapp started successfully!

```sh
~$ sudo docker logs myapp
+  starting quark...
+  searching for environment variables starting with 'MYAPP_'...
+  found 4 environment variables!
+  processing 4 unique keys in '/opt/myapp/config/myapp.yml'...
+  replacing 'MYAPP_DB_PORT' in '/opt/myapp/config/myapp.yml' with '3306'...
+  replacing 'MYAPP_DB_HOST' in '/opt/myapp/config/myapp.yml' with 'db.myapp.com'...
+  replacing 'MYAPP_DB_PASSWORD' in '/opt/myapp/config/myapp.yml' with 'letmein'...
+  replacing 'MYAPP_DB_USER' in '/opt/myapp/config/myapp.yml' with 'admin'...
+  successfully processed 4 environment variable in 1 files!
My App listening on port 80...
```