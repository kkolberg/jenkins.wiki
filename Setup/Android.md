## Install Android

1. Run the below in terminal:

    ```sh
    sudo yum install -y java-1.8.0-openjdk-devel
    wget https://dl.google.com/android/repository/tools_r25.2.3-linux.zip
    unzip tools_r25.2.3-linux.zip
    rm tools_r25.2.3-linux.zip
    sudo mkdir /opt/android
    sudo mv tools /opt/android/
    sudo touch /etc/profile.d/android_env.sh
    sudo vi /etc/profile.d/android_env.sh
    ```

    Add the following and save:

    ```sh
    export ANDROID_HOME="/opt/android"
    export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools/bin
    ```

2. Run the following in terminal:

    ```sh
    source /etc/profile.d/android_env.sh
    sudo $ANDROID_HOME/tools/bin/sdkmanager "platforms;android-25"
    sudo $ANDROID_HOME/tools/bin/sdkmanager --update
    ```