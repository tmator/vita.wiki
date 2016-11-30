## Customise splash screen

install fbi

    apt-get install fbi

create init script /etc/init.d/fbi-splash.sh

    #! /bin/sh
    ### BEGIN INIT INFO
    # Provides:          asplashscreen
    # Required-Start:
    # Required-Stop:
    # Should-Start:
    # Default-Start:     S
    # Default-Stop:
    # Short-Description: Show custom splashscreen
    # Description:       Show custom splashscreen
    ### END INIT INFO
    
    
    do_start () {
    
        /usr/bin/fbi -T 1 -noverbose -a /var/vita/logo.png
        exit 0
    }
    
    case "$1" in
      start|"")
        do_start
        ;;
      restart|reload|force-reload)
        echo "Error: argument '$1' not supported" >&2
        exit 3
        ;;
      stop)
        # No-op
        ;;
      status)
        exit 0
        ;;
      *)
        echo "Usage: asplashscreen [start|stop]" >&2
        exit 3
        ;;
    esac
    
    :

activate script at startup

     insserv /etc/init.d/fbi-splash.sh

dont forget to copy the png file here : /var/vita/logo.png

edit /boot/cmdline.txt and add

     quiet fastboot logo.nologo vt.global_cursor_default=0

edit /etc/rc.local and add clear before exit



// je ne sais pas si c'est utile, ne pas le mettre et tester : echo 0 > /sys/class/graphics/fbcon/cursor_blink //