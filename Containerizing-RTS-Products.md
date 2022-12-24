# Containerizing Our Stuff
[Docker](https://docker.com) is the thing that all the cool kids are using these days.  It is, frankly, pretty cool, but can be daunting to work with when you're getting started.  (Trust us on this - we overthought things significantly when we started playing with Docker images and containers and such.  But, it turns out, it can be pretty straightforward.)

Here's the down-low ...  A Docker *image* is a thing, and a Docker *container* is another thing.  They are not the same thing.  An *image* is just a file holding a whole lot of other files (we could have said "*containing a whole lot of files*", but then we'd be back to "*... so a Docker image and a Docker container are the same thing - no?*).  A *container* is an instance of an *image*.

## Basic Definitions
**Image**:
An *image* (as we said) is a file that holds a whole bunch of stuff.  That *stuff* is simply things like executable binaries and files used for configuration of those executables.  Furthermore, an image also holds some other goodies that Docker uses to *run* the image - goodies like directives to Docker for networking, memory, CPU, and so on.  But we can ignore that for now (and the rest of this conversation frankly).

**Container**:
A *container* is an image which has been given to Docker for execution.  Basically, Docker takes the image you give it, creates a private directory structure on the machine where Docker is running (the *host*), extracts the contents of the image, and fires up the program it has been told to run.  When you shut down that container its gone forever, meaning that when you do the same thing again, you're going to launch a brand new copy of the *image* as a new *container*.

**Not a VM**:
Something else that should be cleared up is that a Docker container is **NOT** a VM (virtual machine); and the executables inside the container do not run in their own virtualized operating system.  Rather, those executables are running on the *host machine's* operating system but *sandboxed* away from everything else running on that machine.  Basically, software inside a running container thinks thinks its the only software running and the entire environment (memory, storage, CPU, network, and so on) belongs to it.  Basically, that software has been lied to - and is quite happy with it.  *Ignorance is bliss - no?*

## Creating A Simple Image
Alright, it should be clear that the first thing we want to do is create an image.  Once we have that, we'll run it as a container.

By example we're going to run a Rallypoint in a container.  (We chose the RP for the example because its our smallest and - generally - simplest piece of software).

But before we do that, let's quickly review what an RP needs to run and how it runs.

First off, the RP (like most of our software) is largely a self-contained executable that has no external binary dependencies like 3rd-party libraries and so on.  In fact, the only runtime dependency the RP has is the C/C++ runtime library already present on the host machine (primarily because the operating system itself uses that same runtime).

Next, the RP requires a configuration file (`rallypointd_conf.json`) and its certificate store (`rallypointd.certstore`).  If we're connecting the RP to other peer RPs in a mesh we'd have another file like `peers.json`.

Finally, these files - the RP executable and the aforementioned configuration files - need to be placed on the machine where they'll be running.  (Well, duh!  But its an important point to make.)

Now, normally, you'd simply install the RP using a pre-built installation package you got from us.  On Red Hat distros you'd be installing using `yum`, on Debian distros you'd be using `apt`, and on Windows you'd use the RP installer executable.  (We're only going to cover Linux in this document though.)

All the installer really does is copy the files into the right locations, and sets up the RP to run as a *daemon*.  These locations are:

- `/usr/sbin` for the `rallypointd` executable
- `/etc/rallypointd` for `rallypointd_conf.json` and `rallypointd.certstore`

>We'll ignore the daemon stuff as that's not needed for this Docker business.  In fact, on Linux Docker kinda acts like `systemd` would to run the RP as a daemon.

Our Docker image is going to do pretty much the same thing but with a couple of twists.

### Dockerfile
When we tell Docker to build our image we're going to point it to a file name `Dockerfile` which contains instructions for creating the image.  Here's what it looks like for a Dockerized RP to be run on Ubuntu.

```docker
FROM ubuntu:latest

COPY rallypointd /usr/sbin/
COPY rallypointd_conf.json /etc/rallypointd/
COPY rallypointd.certstore /etc/rallypointd/

COPY machine-id /etc/

EXPOSE 7443

CMD ["/usr/sbin/rallypointd"]
```

Pretty straightforward.  Let's go through it...

- The `FROM` line tells Docker what *base image* to use.  As we're building for Ubuntu, we're saying `ubuntu:latest`.  If we're building for Alpine Linux we'd say something like `alpine:latest`.  (Remember, a Docker image is not a virtual machine - i.e. it does not have an operating system.  Rather, it is *targeted* for an operating system.  Hence, we need a `FROM` to essentially tell Docker what platform to build the image for.)

- Then, `COPY rallypointd /usr/sbin/` tells Docker to copy the executable binary named `rallypointd` in the current working directory to `/usr/sbin/` inside the image.
 
- The next two `COPY` lines put `rallypointd_conf.json` and `rallypointd.certstore` into `/etc/rallypointd` inside the image.

- The `COPY machine-id /etc/` tells Docker to copy the local file named `machine-etc` into the `/etc` directory inside the image.  This is important because our code needs a unique machine identifier on which to base it's licensing.  In Linux-world, that unique identifier is based on the contents of the `/etc/machine-id` file.

- Next, `EXPOSE 7443` tells Docker that the RP will be using TCP port `7443` inside the running instance of the image - the *container* - and we're going to want it exposed to the outside world.  As you probably know, this is the port that the RP listens on by default for incoming connections.

- Finally, `CMD ["/usr/sbin/rallypointd"]` tells Docker the command to execute once the image has been loaded into/as a container is ready to run.  In this case we're telling it that the command is `/usr/sbin/rallypointd`.

### Building The Image
Now that we have our `Dockerfile` we need to tell Docker to build it with a resulting image name of `rts-rallypointd`.  Also, pretty simple. 

In the directory where `Dockerfile` is located, we're going to need the files it's referencing:

- `machine-id`
- `rallypointd`
- `rallypointd.certstore`
- `rallypointd_conf.json`

A directory listing something like this:

```shell
$ ls -lsa
total 4196
   4 drwxrwxr-x 2 builder builder    4096 Dec 23 18:42 .
   4 drwxrwxr-x 8 builder builder    4096 Dec 23 17:07 ..
   4 -rw-rw-r-- 1 builder builder     465 Dec 23 18:46 Dockerfile
   4 -rw-rw-r-- 1 builder builder      37 Dec 23 18:49 machine-id
4168 -rwxrwxr-x 1 builder builder 4267744 Dec 23 18:49 rallypointd
   4 -rw-r--r-- 1 builder builder    3314 Dec 23 18:42 rallypointd.certstore
   4 -rw-r--r-- 1 builder builder    2353 Dec 23 18:48 rallypointd_conf.json
```

To build it, we'll issue the following:
```shell
$ sudo docker build -t rts-rallypointd .
```

If all goes well, our output will look as follows:
```shell
Sending build context to Docker daemon   4.28MB
Step 1/7 : FROM ubuntu:latest
latest: Pulling from library/ubuntu
6e3729cf69e0: Pull complete 
Digest: sha256:27cb6e6ccef575a4698b66f5de06c7ecd61589132d5a91d098f7f3f9285415a9
Status: Downloaded newer image for ubuntu:latest
 ---> 6b7dfa7e8fdb
Step 2/7 : COPY rallypointd /usr/sbin/
 ---> f9837f3560d2
Step 3/7 : COPY rallypointd_conf.json /etc/rallypointd/
 ---> e6a861178466
Step 4/7 : COPY rallypointd.certstore /etc/rallypointd/
 ---> d0ee811e51a5
Step 5/7 : COPY machine-id /etc/
 ---> dbbfac566004
Step 6/7 : EXPOSE 7443
 ---> Running in 085ef742ac57
Removing intermediate container 085ef742ac57
 ---> ec2c324fadab
Step 7/7 : CMD ["/usr/sbin/rallypointd"]
 ---> Running in c2dad994b12d
Removing intermediate container c2dad994b12d
 ---> e7d30ad24a96
Successfully built e7d30ad24a96
Successfully tagged rts-rallypointd:latest
```

## Running The Image
Yay!  We have an image, now to run it.

If we do this we'll get a Rallypoint running in front of our very eyes:
```shell
$ sudo docker run rts-rallypointd

---------------------------------------------------------------------------------
Rallypoint version 1.233.9073 [RELEASE] for linux_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 11 2022 @ 18:00:01
---------------------------------------------------------------------------------
2022-12-24 03:08:06.044 [1/0x7fbed8216740-            main] I/main: loading configuration from '/etc/rallypointd/rallypointd_conf.json'
2022-12-24 03:08:06.044 [1/0x7fbed8216740-            main] W/main: configuration did not specify an id - generated '3242f9092660.{f1023cca-3cd6-54e3-482c-87c33fa5ac50}'
2022-12-24 03:08:06.044 [1/0x7fbed8216740-            main] I/CertStore: Loading '/etc/rallypointd/rallypointd.certstore'
.
.
.
.
.
```

Yeah, that's not really what we want.  We want this thing to run unseen in the background.  We might say we want it to run as a `daemon` (you know, like it would if we'd installed it as previously described.)  We certainly don't want all that output scrolling by in our terminal window.  Also, we want it to keep running when we close the terminal down.

So, we tell docker to *daemonize* it with the `-d` command-line parameter:

```shell
$ sudo docker run -d rts-rallypointd

9973a63375b88322766f245844074010592d5f4d0a6dfc5c04dc01b0d9b1a34b
```

Now we have a *container* named `9973a63375b88322766f245844074010592d5f4d0a6dfc5c04dc01b0d9b1a34b` which is an instance of the `rts-rallypointd` *image* we made.  It's running away in the background all happy in it's own little world.

>By the way, the `-d` doesn't stand for `daemonize`, it stands for `detach`.  But `daemonize` sounds cooler.  It just means to run the thing in the background.

We can stop it from running by issuing:
```shell
$ sudo docker container stop 9973a63375b88322766f245844074010592d5f4d0a6dfc5c04dc01b0d9b1a34b
```

Phew!  That container ID is naaaaasty!  What a pain to try to type all that stuff in - right!  There's an easier way - using the container's *name*.

To make your life just that teensy bit easier, Docker will automagically generate a name for your container.  You can see this name just listing running container(s) as follows:

```shell
$ sudo docker ps

9973a63375b8   rts-rallypointd   "/usr/sbin/rallypoin…"   6 minutes ago   Up 6 minutes   7443/tcp   compassionate_mcnulty
```

See how that gigantic container ID has been truncated in the display?  Also, see the name `compassionate_mcnulty` at the end of the line?  That's the automagic name given to the container.  If you stop the container and rerun the image as a new container, Docker will make a new name for you (they're kinda cute at times).

With this info in hand, you can stop the container with:
```shell
$ sudo docker stop compassionate_mcnulty
```

That's a little easier we think.

### But Does It Actually Work?
Well ..... no!  At least not in the sense that Engage applications will be able to actually connect to the RP.  

While we've fired up an image with our RP, and the RP is running in the container, and the RP is listening ***inside the container*** on TCP port `7443`, we won't see anything related to port `7443` ***outside*** the container!  Basically, the RP is firewalled away inside the container and nothing can get to it.  (Those Engage clients are going to feel very lonely.)

We can verify this as follows - assuming our container is running:
```shell
$ netstat -an | grep 7443
```

Nada!  That's because we need to tell Docker that the `EXPOSE`'d port we mentioned in `Dockerfile` needs to be mapped ***outside*** the container.

So, let's first stop our container:
```shell
$ sudo docker stop compassionate_mcnulty
```

Then, start a new container but add a port mapping for 7443:
```shell
$ sudo docker run -d -p 7443:7443 rts-rallypointd
```

And see if `7443` shows up:
```shell
$ netstat -an | grep 7443
tcp        0      0 0.0.0.0:7443            0.0.0.0:*               LISTEN     
tcp6       0      0 :::7443                 :::*                    LISTEN     
```

It does!  That `-p 7443:7443` portion of the command line tells Docker "*map the external (host machine) port `7443` to the container port `7443`*".  Finally the Engage clients or other RP peers can connect to our guy!

If we wanted our RP to be accessed from the outside world on port `31442`, our instruction would be `-p 31442:7443`.  That's a superb feature given that you can run multiple containers (instances of the same image).  So, in the case of the RP, you can run multiple containers, all using `7443` on the inside but accessed by unique port numbers on the outside.  For example, let's run 4 Rallypoints on the same machine - all accessed on different ports - maybe to serve 4 different organizations or business units that don't want to use the same RP instance but want to use the same physical machine:

```shell
$ sudo docker run -d -p 23000:7443 rts-rallypointd
$ sudo docker run -d -p 23001:7443 rts-rallypointd
$ sudo docker run -d -p 23002:7443 rts-rallypointd
$ sudo docker run -d -p 23003:7443 rts-rallypointd
```

We have 4 containers running:

```shell
$ sudo docker ps
CONTAINER ID   IMAGE             COMMAND                  CREATED          STATUS          PORTS                                         NAMES
f04eaf4a597b   rts-rallypointd   "/usr/sbin/rallypoin…"   11 seconds ago   Up 10 seconds   0.0.0.0:23003->7443/tcp, :::23003->7443/tcp   condescending_kirch
1dc65d2eea03   rts-rallypointd   "/usr/sbin/rallypoin…"   12 seconds ago   Up 11 seconds   0.0.0.0:23002->7443/tcp, :::23002->7443/tcp   youthful_wiles
214930f594b4   rts-rallypointd   "/usr/sbin/rallypoin…"   12 seconds ago   Up 11 seconds   0.0.0.0:23001->7443/tcp, :::23001->7443/tcp   silly_wilbur
c0d0859d4b60   rts-rallypointd   "/usr/sbin/rallypoin…"   13 seconds ago   Up 12 seconds   0.0.0.0:23000->7443/tcp, :::23000->7443/tcp   elastic_snyder
```

If we look for port `7443`, we won't see any because our containers were told to map `23000` - `23003` as their outside ports:

```shell
$ netstat -an | grep 7443
```

But if we change that `grep` business to look for ports starting with `2300`:

```shell
$ netstat -an | grep 2300

tcp        0      0 0.0.0.0:23000           0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:23001           0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:23002           0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:23003           0.0.0.0:*               LISTEN     
tcp6       0      0 :::23000                :::*                    LISTEN     
tcp6       0      0 :::23001                :::*                    LISTEN     
tcp6       0      0 :::23002                :::*                    LISTEN     
tcp6       0      0 :::23003                :::*                    LISTEN
```

How cool is that!?  We have 4 isolated Rallypoints on the same machine serving on 4 separate TCP ports.

## Getting The Image
Awesome!  We have an image.  But where the hell is it???  It certainly isn't in the directory we're in?  That's because Docker maintains an internal database of images on the local machine.  Our image is stored there.  If we want to get it into a file so we can share it with others, drop it on to other machines, and so on; we're going to have to *save* it.  [Well, it's obviously already saved.  We want to *save it to a file*.]

This is done with Docker's `save` command.  But this one is a little weird because it defaults to outputting the binary of the image to the terminal.  However - at least on Ubuntu - it refuses to do that.  Instead, you're instructed to give it a file name to use as output.  But that doesn't work either.  Oy vey.

The way to get it to work is to *redirect* the output to a file.  Let's say we want a file named `rts-rallypointd-ubuntu-x64.img`.  Our instruction is:

```shell
$ sudo docker save rts-rallypointd:latest > rts-rallypointd-ubuntu-x64.img
```

This will give us a file of around ... 84MB!!  (That's simply crazy big for us minimalists here at RTS.)  So, let's run it through `gzip` to compress it as follows:

```shell
$ sudo docker save rts-rallypointd:latestt | gzip > rts-rallypointd-ubuntu-x64.img.tar.gz
```

The resulting file will be substantially smaller - coming in at around 31MB.

Here's what that directory listing looks like:

```shell
$ ls -lsa
total 117720
    4 drwxrwxr-x 2 builder builder     4096 Dec 23 20:10 .
    4 drwxrwxr-x 8 builder builder     4096 Dec 23 17:07 ..
    4 -rw-rw-r-- 1 builder builder      465 Dec 23 18:46 Dockerfile
    4 -rw-rw-r-- 1 builder builder       37 Dec 23 18:49 machine-id
 4168 -rwxrwxr-x 1 builder builder  4267744 Dec 23 18:49 rallypointd
    4 -rw-r--r-- 1 builder builder     3314 Dec 23 18:42 rallypointd.certstore
    4 -rw-r--r-- 1 builder builder     2353 Dec 23 18:48 rallypointd_conf.json
82644 -rw-rw-r-- 1 builder builder 84626432 Dec 23 20:09 rts-rallypointd-ubuntu-x64.img
30880 -rw-rw-r-- 1 builder builder 31620785 Dec 23 20:10 rts-rallypointd-ubuntu-x64.img.tar.gz
```

>31MB might be a whole lot better than 84MB but it still gives us the willies.  Check out the size of the biggest thing we're embedding in the image - `rallypointd`.  That thing is only a little over 4MB.  And, by the way, when distributed as an RPM or DEB installation package, it comes in at a whopping 1.7MB!  But ... whatever ... Docker is cool so we'll live with this blatant, horrifying, gluttony.

# TODO
Hey!  this is a work in progress.  Here's what's coming in the next exciting installments.

- Send output to host's journalctl
- Open a shell inside the container
- Move configuration to Docker volume
- Mesh between containers
- Bundle multiple RTS processes inside the same container