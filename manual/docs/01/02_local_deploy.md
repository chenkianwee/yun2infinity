# Deploying Y2I to a RaspberryPi on a local network 

1. [Make sure ssh is is enabled on your RaspberryPi](https://www.raspberrypi.com/documentation/computers/remote-access.html#enable-the-ssh-server). [Then ssh into your RaspberryPi](https://www.raspberrypi.com/documentation/computers/remote-access.html#connect-to-an-ssh-server) with the following command.

    ```
    ssh <username>@<hostname>.local
    ```

2. [Download and unzip Yun2Infinity](01installation.md#download-and-unzip-yun2infinity). Once dowloaded and unzipped return to this tutorial.

3. [Build the jupyterbook](01installation.md#build-the-main-page-with-jupyter-book). Once built return to this tutorial.

4. In the yun2infinity-<x.x.x>/docker_compose folder there is a hidden file named '.env.example'. Duplicate the file and change the name to '.env'. You can see hidden file by using the following command.
    ```
    ls -la
    ```
    - copy the file with the following command
    ```
    cp .env.example .env
    ```
    - Open the file with nano. RPI os usually comes with nano installed.
    ```
    nano .env
    ```
    - if nano not installed you can install it with the following command.
    ```
    sudo snap install nano
    ```
    - In the file change the DOMAIN_NAME parameter to the hostname of the raspberry pi computer. You can get the hostname of the RPI by using the 'hostname' command.
    ```
    DOMAIN_NAME=<hostname>.local
    ```

5. Consider making changes to the username and password of the postgresql database. You can keep the default and change the parameters accordingly if required.
    ```
    DBUSER=<your username>
    DBPASSWORD=<your password>
    ```

6. [Setup Y2I](01installation.md#setup-yun2infinity).

7. You can now access Y2I by typing in the following in your browser.
    ```
    <hostname>.local
    ```