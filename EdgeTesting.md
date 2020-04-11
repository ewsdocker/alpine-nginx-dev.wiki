### Bleeding-edge Testing  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **3.10.0** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/alpine-nginx-dev:edge**  
<ul>

**edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **3.10.0**.

    docker pull ewsdocker/alpine-nginx-dev:edge
    docker tag ewsdocker/alpine-nginx-dev:edge ewsdocker/alpine-nginx-dev:3.10.0
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/alpine-nginx-dev-3.10.0:/root \
               --name=alpine-nginx-dev-3.10.0 \
           ewsdocker/alpine-nginx-dev:3.10.0 lms-setup-alpine  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/alpine-nginx-dev:edge  

To create and run the container, the following should work from the command-line:

    ~/.local/bin/alpine-nginx-dev-3.10.0  

</ul>  


____  

[QuickStart&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/alpine-nginx-dev/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/alpine-nginx-dev/wiki/DockerTags)  
