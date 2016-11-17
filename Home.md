# Stereohack

## Notes on Windows deployment
Esther, Brad: please add notes on your experiences

### Docker install
1. Download and install [Docker Toobox](https://www.docker.com/products/docker-toolbox)
2. Double-click docker to start
3. Run ubuntu: `docker run -i -t ubuntu`
4. [Install wget](http://stackoverflow.com/questions/28885137/how-to-run-wget-inside-ubuntu-docker-image): `apt-get update; apt-get install wget`
5. Create directory for ASP binaries: `mkdir ~/asp; cd ~/asp`
6. Download latest ASP: `wget http://byss.ndc.nasa.gov/stereopipeline/binaries/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2`
7. Extract: `tar -xvjf StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2`
8. Add ASP bin to your path: `export PATH="~/asp/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux/bin:$PATH"`
9. Test to make sure you can run: `stereo --version`

Should probably create a little bash script with these steps and execute with docker run command

## First time user notes
Zach - fill this in

Links to get sample DG data

Stereo command to run on a small subset as a test

Make sure full command for sample data is available here