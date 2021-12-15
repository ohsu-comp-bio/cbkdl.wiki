### Initialize docker container.
`sudo docker run -d --name systemd-ubuntu-data --privileged -v /sys/fs/cgroup:/sys/fs/cgroup:ro -v /mnt/store/files:/data -p 5111:5111 jrei/systemd-ubuntu`

(must use privileged due to systemd requirement)

### Start the exited container back up.
`` sudo docker start `docker ps -q -l` `` # docker ps -q -l simply finds last running container id

### Copy the zip file over to the container.
`docker cp GeoMxNGSPipeline_Linux_2.0.0.16.zip systemd-ubuntu-data:/var`

### In the container.
* Something like: `docker exec -it systemd-ubuntu-data bash`
* apt-get update
* apt-get install unzip
* run GeoMx installer
* installer asks for port with user prompt, might need to alter bash script
* when you first use geomxngspipeline tool, it asks you to agree to license
* IDs in AOI list need to match FASTQ names, or else converter will not recognize

### Example run command:
`sudo docker exec -d systemd-ubuntu-data /var/GeoMxNGSPipeline/geomxngspipeline --in /data/GeoMxNGS/GeoMx-NGS-Pipeline-Dataset/FASTQ --out /data/GeoMxNGS/GeoMx-NGS-Pipeline-Dataset/TEST_DCC_2 --ini /data/GeoMxNGS/GeoMx-NGS-Pipeline-Dataset/3sampleAOIs_20201119_GeoMxNGSPipelinev2.ini`
