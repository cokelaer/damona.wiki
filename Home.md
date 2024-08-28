Welcome to the damona wiki!


# Faqs about warning and error related to building containers.

If you get this warning:

    Qt: Session management error: None of the authentication protocols specified are supported

try to add in the %environment section:

    unset SESSION_MANAGER

If you get this warning:

    QStandardPaths: wrong permissions on runtime directory /run/user/1000, 0775 instead of 0700

add these 2 lines in the %post section:

    mkdir -p /run/user/1000
    chmod 0700 /run/user/1000


If you get this warning:

    Warning: Ignoring XDG_SESSION_TYPE=wayland on Gnome. Use QT_QPA_PLATFORM=wayland to run on Wayland anyway.

add in the %environment section:

    export XDG_SESSION_TYPE="xcb"

If you get an error related to libGL.so.1, try to install missing lib:

    apt -y update && apt -y upgrade && apt-get -y install ffmpeg libsm6 libxext6 
