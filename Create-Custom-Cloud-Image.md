# Bhuvan

Creating a custom image using `virt-customized`:  
Install libguestfs-tools to use virt-customized:  
```
sudo apt update
sudo apt-get -y install libguestfs-tools
export LIBGUESTFS_BACKEND=direct
```

Download base cloud image (Ubuntu 16.04 Xenial or any other as required):  
```
wget http://cloud-images.ubuntu.com/xenial/current/xenial-server-cloudimg-amd64-disk1.img
```

Install packages in cloud image:  
`virt-customize -a [DOWNLOADED_FILE_NAME] --install [LIST_OF_PACKAGES]`

```
virt-customize -a xenial-server-cloudimg-amd64-disk1.img --install apache2,git,python-dev
```

Upload files in cloud image:  
`virt-customize -a [DOWNLOADED_FILE_NAME] --upload [LOCAL_FILE_PATH]:[IMAGE_FILE_PATH]`
```
virt-customize -a xenial-server-cloudimg-amd64-disk1.img --upload pyscript.py:/home/ubuntu/pyscript.py
```


