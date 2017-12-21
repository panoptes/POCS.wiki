There are some tasks that a running unit needs to run at regular intervals. These are usually run via what is called a cronjob that is tracked by the `crontab`. Cronjobs can be confusing at first but luckily the [crontab.gurue](https://crontab.guru/) can help you out.

The following are the scripts that you should put into our crontab.  

Edit the crontab by typing `crontab -e` in a terminal and entering the following lines:

> :warning: Note: The default editor for crontab is `vim`, which can be highly confusing. If you don't know how to use `vim` ask a friend for help here.

```
*/5 *   * * * python $POCS/scripts/plot_weather.py >> $PANDIR/logs/plot_weather.log 2>&1
*   12  * * 0 python $POCS/pocs/utils/data.py 2>&1
```

The first line will plot the weather information every 5 minutes.  The second line will download the coordinate database every Sunday (`0`) at noon (`12`).