The default memory options are set in `/opt/torquebox/current/jboss/bin/standalone.conf`  (line 50):
```
JAVA_OPTS="-Xms64m -Xmx512m -XX:MaxPermSize=256m -Djava.net.preferIPv4Stack=true"
```

To increase the amount of memory available, modify the `-Xmx` parameter in the config file, or export `JAVA_OPTS` in the startup script:

```description "This is an upstart job file for TorqueBox"

pre-start script
bash << "EOF"
  mkdir -p /var/log/torquebox
  chown -R torquebox /var/log/torquebox
EOF
end script

start on runlevel [2345]
stop on runlevel[!2345]

respawn

limit nofile 4096 4096

script
bash << "EOF"
  su - torquebox
  export JAVA_OPTS="-Xms64m -Xmx1024m -XX:MaxPermSize=256m -Djava.net.preferIPv4Stack=true"
  /opt/torquebox/current/jboss/bin/standalone.sh >> /var/log/torquebox/torquebox.log 2>&1
EOF
end script

```