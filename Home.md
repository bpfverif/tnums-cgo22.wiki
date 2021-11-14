Welcome to the cgo22-artifact wiki!

How to setup DOCKER (for future use)
05/08/21

How to setup, run and save docker (should be useful down the line):

1) Make a dockerfile and build it (have a working example in SAS21 submission):
$docker build -t <name_of_image> .        (-t flag is to name image)

2) check properties of images
$docker images (will show all current images available)
$docker ps -a (will show all IDs of containers) 
$docker run <image_name>

3) either install packages directly on image using apt-get or have them on dockerfile and build, same goes for pulling files from git (can be done in docker assuming it isn't private rep)

4) exit image after changing it 
$exit
5) save image by commiting changes
$docker ps -a 
$docker commit <insert_updated_image_CONTAINER_ID> <insert_image_name>

6) save image and zip it
$docker save .... (look it up)

7) load image from zipped file
$docker load ...

Some useful websites:
https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes - remove images/containers commands

https://www.youtube.com/watch?v=iqqDU2crIEQ&t=1002s -> how to get started working with Docker (17:30 to see how to setup a docker repository)