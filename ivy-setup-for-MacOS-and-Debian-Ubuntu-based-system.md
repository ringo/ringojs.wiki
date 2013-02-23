When you use a package manager such as port(MacOS) or apt-get (Debian/Ubuntu) to install ivy , it doesn't link the lib into ant lib. 

```bash
sudo port install apache-ivy
```

```bash
sudo apt-get install ivy
```

So, after you install ivy successfully, running ant update still fails. what you need to do is 

copy/create soft link of the ivy jar lib into ant lib path
or
run ant with an extra parameter -lib
```bash
ant update -lib /opt/local/share/java/ivy.jar 
```