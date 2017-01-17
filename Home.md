# Stereohack

## Notes on Windows deployment
Esther, Brad: please add notes on your experiences

### VirtualBox install

### Docker install
1. Download and install [Docker Toobox](https://www.docker.com/products/docker-toolbox)
2. Double-click docker to start
3. Run ubuntu: `docker run -i -t ubuntu`
4. [Install wget](http://stackoverflow.com/questions/28885137/how-to-run-wget-inside-ubuntu-docker-image): `apt-get update; apt-get install wget`
5. Create directory for ASP binaries: `mkdir ~/asp; cd ~/asp`
6. Download latest ASP: `wget http://byss.ndc.nasa.gov/stereopipeline/binaries/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2` (You may need to add the `--no-check-certificate` flag if you get an error downloading)
7. Extract: `tar -xvjf StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2`
8. Add ASP bin to your path: `export PATH="~/asp/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux/bin:$PATH"`
9. Test to make sure you can run: `stereo --version`

Should probably create a little bash script with these steps and execute with docker run command

### Alternative Docker install on Windows 10
1. Start Docker  
2. `docker pull continuumio/anaconda`  
3. Create a container that is has a local host directory mounted: `docker run -i -t -v c:/AZ_photos:/AZ_photos continuumio/anaconda`  
4. Install gdal:  
  conda config --add channels conda-forge  
  conda config --add channels ioos  
  conda install gdal  
5. Create directory for ASP binaries: `mkdir ~/asp; cd ~/asp`
6. Download latest ASP Linux binaries: `wget --no-check-certificate http://byss.ndc.nasa.gov/stereopipeline/binaries/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2`
7. Extract: `tar -xvjf StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2`
8. Add ASP bin to your path: `export PATH="~/asp/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux/bin:$PATH"`
9. Test to make sure you can run: `stereo --version`

### Ralph Hagerud's notes on Docker install

Installing Ames Stereo Pipeline in a virtual machine on Windows 7

1. Install Docker
2. In Docker, pull ubuntu image: `docker pull ubuntu@sha256:062bba17f92e749bd3092e7569aa06c6773ade7df603958026f5397431754c`
(this is the tag for ubuntu14.04)
3. In Docker, make container for ubuntu with Windows Geohackweek2016 directory mapped to /Geohackweek2016: `docker run -i -t -v /c/Users/rah/Documents/Geohackweek2016:/Geohackweek2016 --name ubuntu2 ubuntu`
4. This will allow us to see datafiles we use/create in Windows
5. later, to re-enter this container: `docker start -ai ubuntu2`
6. In Docker, inside the ubuntu2 (or whatever you named it): `cd /; mkdir ASP; cd ASP`
7. Download latest ASP: `wget http://byss.ndc.nasa.gov/stereopipeline/binaries/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2 --no-check-certificate`
8. Unpack: `tar -xvjf StereoPipeline-2.5.3-2016-08-23-x86_64-Linux.tar.bz2`
9. Amend your PATH: `export PATH="~/asp/StereoPipeline-2.5.3-2016-08-23-x86_64-Linux/bin:$PATH"`
10. Test to see if stereo runs: `stereo --version`
11. This generates the first of a succession of errors caused by missing support libraries (python, libsm6, libxext6, ...).  To fix these: `apt-get update; apt-get install python python-pip wget libsm6 libxext6`
12. When we exit this container all these improvements will be saved. Except for your $PATH! To save your path, write your environment file to the command line: `echo $PATH`
Copy this line (highlight and <RETURN>) to place it in the clipboard.
13. Add a PATH statement to your .bashrc file: `echo "<paste>" >> ~/.bashrc`
14. Check .bashrc: `more ~/.bashrc`
Space to move through file. Your new path statement should be at the end. 

## First time user notes (so far for Mac OS X)
A sample stereo pair photos can be downloaded from Digital Globe (download "Basic Stereo"):  
https://www.digitalglobe.com/resources/imagery-product-samples/stereo-satellite-imagery

Decompress this package, and you should see a number of files and folders. Folder with the "_PAN" suffix contains two panchromatic photos in TIFF format, along with corresponding .XML files.


To run the `stereo` command on a subset of images:  
`stereo -t dg --subpixel-mode 1 --alignment-method affineepipolar --left-image-crop-win 5000 5000 2048 2048 13DEC28032941-P1BS-053950035030_01_P001.TIF 13DEC28033039-P1BS-053950035030_01_P001.TIF 13DEC28032941-P1BS-053950035030_01_P001.XML 13DEC28033039-P1BS-053950035030_01_P001.XML test_out`


The point cloud file (with suffix "-PC") is used to create a DEM using `point2dem`:  
`point2dem --dem-hole-fill-len 150 --t_srs EPSG:32649 -o test3 test_out-PC.tif` . 
* `--dem-hole-fill-len` Maximum dimensions of a hole in the output DEM to fill in, in pixels . 
* `--t_srs` Specify the output projection (PROJ.4 string). EPSG:32649 is the code for WGS 84/UTM 49N (Guangzhuo, China) . 


A hillshade model can be created from the resulting DEM ("test3_DEM.tif") with `gdaldem`:  
`gdaldem hillshade test3-DEM.tif test3_hillshade.tif`


To orthorectify the photos using existing topography, we can download an SRTM 30m DEM of the area . 
First, install `elevation` tool:  
`pip install elevation`


Then, download a DEM in your area of interest:  
`eio clip -o Guangzhuo-30m-SRTM.tif --bounds 112.28601509 22.10162273 114.44562680 24.17846972` . 
* `-o` sets the output file name . 
* `--bounds` defines the geographic area to retrieve (xmin ymin xmax ymax)


Orthorectify the images to SRTM 30m DEM:  
`mapproject -t rpc Guangzhuo-30m-SRTM.tif 13DEC28032941-P1BS-053950035030_01_P001.TIF 13DEC28032941-P1BS-053950035030_01_P001.XML srtm_orthorect_41.tif` . 

Repeat for the second image:  
`mapproject -t rpc Guangzhuo-30m-SRTM.tif 13DEC28033039-P1BS-053950035030_01_P001.TIF 13DEC28033039-P1BS-053950035030_01_P001.XML srtm_orthorect_39.tif` . 

Now, re-run `stereo` with the orthorectified images:  
`stereo -t dgmaprpc --subpixel-mode 1 --alignment-method none srtm_orthorect_39.tif srtm_orthorect_41.tif 13DEC28033039-P1BS-053950035030_01_P001.XML 13DEC28032941-P1BS-053950035030_01_P001.XML ortho_stereo Guangzhuo-30m-SRTM.tif` . 

Convert point cloud to DEM, and define a larger pixel size for output:  
`point2dem --dem-hole-fill-len 150 --t_srs EPSG:32649 --tr 4 -o ortho_test_2 ortho_stereo-PC.tif` . 
* `--tr 4` sets the size of each pixel (4 meters) . 
