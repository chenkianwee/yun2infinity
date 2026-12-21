# Installation
I am using [Docker](https://www.docker.com/) for running the database. So you will have to install Docker on your machine. Refer to the next section to install Docker. Once Docker is installed, we will use docker compose to get everything up and running. Currently, the installation has only been tested with an Ubuntu and RaspberryPi machine. In summary:
1. Install Docker
2. Install Yun2Infinity

## Docker
- Install docker based on instruction from the [Docker official site](https://docs.docker.com/engine/install/ubuntu/#installation-methods).
- If you have to uninstall docker based on instruction from [here](https://docs.docker.com/engine/install/ubuntu/#uninstall-docker-engine)

## Download and unzip Yun2Infinity 
1. Go to the terminal on your Ubuntu machine. Run this command to download the yun2infinity package with <x.x.x> being the latest release version. 
    ```
    curl -L https://github.com/chenkianwee/yun2infinity/releases/download/v<x.x.x>/yun2infinity-v<x.x.x>.zip > yun2infinity-v<x.x.x>.zip
    ```
    a. If curl is not installed on your machine. Install it with this command.
    ```
    sudo apt-get install curl
    ```
2. Unzip the file with this command.
    ```
    unzip yun2infinity-v<x.x.x>.zip -d yun2infinity-v<x.x.x>
    ```
    a. If unzip is not installed on your machine. Install it with this command.
    ```
    sudo apt-get install unzip
    ```

## Build the main page with jupyter-book 
- Make changes to the .md files accordingly and build the jupyterbook with these commands. Make sure you have Jupyter Book installed on your system. Follow instructions [here to install Jupyterbook](https://jupyterbook.org/stable/get-started/install/)
    ```
    cd yun2infinity_v<x.x.x>/jupyterbook/yun2inf_book

    jupyter book build --html
    ```

## Setup Yun2Infinity
1. Go into the yun2infinity-<x.x.x>/docker_compose folder with this command.
    ```
    cd yun2infinity-<x.x.x>/docker_compose
    ```

2. If you are using ubuntu you might have to stop apache2 from running using systemctl.
    ```
    sudo systemctl stop apache2
    ```

3. Execute this command to setup the containers.
    ```
    sudo docker compose --profile viewer_graph up -d
    ```
    
4. We will check if the database has been successfully installed. Type in this command. You should see the containers running.
    ```
    sudo docker ps
    ```

### Check if FROST-Server is successfully configured
1. Go to http://your_ip_address/frost you will be able to see this landing page. This means that your sensorthings API is setup.
    ```{figure} /_static/023setup/sensorthings_landing.png
    :width: 80%
    :name: sensorthings_landing
    The landing page of the FROST-Server (Sensorthings API).
    ```
    a. Click on the Database Status and Update. You will be prompted to key in your username and password. The default username and passwords are admin. We can change it later.

    b. Once you enter the page click on do update. Once successfully update this message will be shown.
    ```{figure} /_static/023setup/sensorthings_update.png
    :width: 80%
    :name: sensorthings_update
    Successfully updated the FROST-Server settings.
    ```
2. Congratulation you have successfully installed yun2infinity.

### Other profiles setup
- You can adjust the setup accordingly with the following command
    - for the most basic setup with only frost server running do the following command
    ```
    sudo docker compose up -d
    ```
    - for the setup with frost server + 3d viewer do the following command
    ```
    sudo docker compose --profile viewer3d up -d
    ```
    - for the setup with frost server + grafana + 3d viewer do the following command
    ```
    sudo docker compose --profile viewer3d_graph up -d
    ```

### Uninstall Yun2Infinity
- Execute this command to uninstall Y2I. Compose down according to the profile you used to setup Y2I.
    ```
    !!!This will remove the database with all its data!!!
    ```
    ```
    cd yun2infinity-<x.x.x>/docker_compose

    sudo docker compose --profile <profile_name> down 
    ```

## Optional add-ons
1. Install Timescaledb to improve database performance. Go to shellscript directory. Follow the instruction accordingly to install timescaledb into your database. The shellscript is written based on instructions from [tigerdata.com](https://www.tigerdata.com/docs/get-started/choose-your-path/install-timescaledb)
    ```
    sudo sh install_tsdb.sh
    ```

2. Increase Paging of FROST-server for Improvement of Performance. Increase the value of the maxTop parameter as desired e.g. 20 000 in the conf/context.xml file to improve the performance making request. It is already set to 10 000 in the setup_yun2inf.sh script.
    ```
    #copy the file out of the container and edit it with nano
    sudo docker cp frost:/usr/local/tomcat/webapps/FROST-Server/META-INF/context.xml .
    sudo chmod o=rw context.xml
    nano context.xml

    # after making the edit and saving it change the write permission back to its original
    sudo chmod o=rw context.xml
    sudo docker cp context.xml frost:/usr/local/tomcat/webapps/FROST-Server/META-INF/context.xml
    ```