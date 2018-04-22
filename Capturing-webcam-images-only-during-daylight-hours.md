# Capturing webcam images only during daylight hours

By default, webcam images are captured 24 hours a day via a simple cron job. For my webcam, I don't have night vision enabled, so I wanted to get rid of most of the night time captures, and instead start capturing sometime before morning twilight and then stop capturing sometime after evening twilight. This will decrease the number of images for each day by removing the mostly black night time captures, and make the daily animation more interesting by removing most of the night images.

To do this, we first need to determine sunrise and sunset.  This is very simple to do by using weather.com data and parsing it out. Once we determine the sunrise and sunset, we can then set an amount of time before sunrise and after sunset to start and stop capturing images.  I have my camera cronjob set to run every 10 minutes for captures and for my location (Colorado USA), I've found 60 minutes before sunrise and 60 minutes after sunset provides 2 to 4 night captures before twilight starts/ends. You can then adjust this for what works better for your location.

## Install lynx
To be able to get the data from weather.com and parse it easily, we need to add and use lynx (a text based web browser). On Debian/Ubuntu/Raspbian type distributions do the following:

    sudo apt-get update && sudo apt-get install -y lynx

## Edit Camera Files
You should already have one of the camera scripts located in the cam directory (the standard setup is described in the [INSTALL.md](https://github.com/acuparse/acuparse/blob/master/docs/INSTALL.md) document). Edit the camera script you are using (local.sh or combined.sh, you do not need to modify the remote.sh script). 

Go down to the line: ### END USER VALUES ### and add the following lines above this:

    minsbeforesun=60
    minsaftersun=60
    # obtain a location code from: https://weather.codes/search/
    # Insert your location. For example LOXX0001 is a location code for Bratislava, Slovakia
    location="LOXX0001"

You will want to modify the values for your location.  As mentioned in the comment, you will need to determine what your location code is and enter that for location (replacing LOXX0001).

Scroll down to where you see these lines:

    TIMESTAMP=$(date +"%A, %d %B %Y %H:%M %Z")
     
    echo "Getting camera image"

Add the following lines between these two lines:

    # Obtain sunrise and sunset raw data from weather.com
    sun_times=$( lynx --dump https://weather.com/weather/today/l/$location | grep "\* Sun" | sed "s/[[:alpha:]]//g;s/*//" )
    # Extract sunrise and sunset times and convert to 24 hour format
    sunrise=$(date --date="`echo $sun_times | awk '{ print $1}'` AM" +%R)
    sunset=$(date --date="`echo $sun_times | awk '{ print $2}'` PM" +%R)
    
    # Subtract minsbeforesun to get pics before twilight (first few will be dark)
    beforesun=$(date --date="$(echo $sun_times | awk '{ print $1}') today - $minsbeforesun minutes" +%s)
    
    # Sunset is not in 24 hour form so add 720 minutes (12 hours) + minsaftersun to get pics after twilight
    minsaftersun=$((minsaftersun + 720))
    aftersun=$(date --date="$(echo $sun_times | awk '{ print $2}') today + $minsaftersun minutes" +%s)
    
    now=$(date +%s)

    if [ "$now" -lt "$beforesun" -o "$now" -gt "$aftersun" ]; then
       echo "Sun isn't up, exiting"
       exit
    fi

You can now save the file and you are done.  Now monitor your camera uploads on your Camera archive page. You should now see camera images just for the daylight hours and a few before and after from this point forward. You can adjust the minsbeforesun and minsaftersun values to adjust how many night images you want before and after for your location and how frequently your cron job is set to run.