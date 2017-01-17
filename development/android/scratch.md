# Scratch

## Notification Snippet
~~~java
public void notifyMe(View view) {
    final NotificationManager mNotificationManager =
            (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
    // Sets an ID for the notification, so it can be updated
    final int notifyID = 1 + i;

    final android.support.v4.app.NotificationCompat.Builder builder = new NotificationCompat.Builder(this)
            .setSmallIcon(R.drawable.mynotify)
            .setColor(0xff0000 + i * 0x2ff)
            .setContentTitle("My notification #" + (i++).toString())
            .setVisibility(NotificationCompat.VISIBILITY_PUBLIC)
            .setStyle(new NotificationCompat.MediaStyle())
            .setContentText("Hello World!");
    Intent resultIntent = new Intent(this, SettingsActivity.class);
    TaskStackBuilder stackBuilder = TaskStackBuilder.create(this);
    stackBuilder.addParentStack(SettingsActivity.class);
    stackBuilder.addNextIntent(resultIntent);
    PendingIntent resultPendingIntent =
            stackBuilder.getPendingIntent(
                    notifyID,
                    PendingIntent.FLAG_UPDATE_CURRENT
            );
    builder.setContentIntent(resultPendingIntent);
    NotificationCompat.InboxStyle inboxStyle =
            new NotificationCompat.InboxStyle();
    inboxStyle.setBigContentTitle("Event tracker details:");
    inboxStyle.addLine(i.toString() + "> hi ");
    inboxStyle.addLine(i.toString() + "> how are you? ");
    builder.setStyle(inboxStyle);
    mNotificationManager.notify(notifyID, builder.build());

    new Thread(
            new Runnable() {
                @Override
                public void run() {
                    int incr;
                    // Do the "lengthy" operation 20 times
                    for (incr = 0; incr <= 100; incr += 5) {
                        // Sets the progress indicator to a max value, the
                        // current completion percentage, and "determinate"
                        // state
                        builder.setProgress(100, incr, false);
                        // Displays the progress bar for the first time.
                        mNotificationManager.notify(notifyID, builder.build());
                        // Sleeps the thread, simulating an operation
                        // that takes time
                        try {
                            // Sleep for 5 seconds
                            Thread.sleep(5 * 300 * notifyID);
                        } catch (InterruptedException e) {
                            Log.d("ME", "sleep failure");
                        }
                    }
                    // When the loop is finished, updates the notification
                    builder.setContentText("Download complete")
                            // Removes the progress bar
                            .setProgress(0, 0, false);
                    mNotificationManager.notify(notifyID, builder.build());
                }
            }
// Starts the thread by calling the run() method in its Runnable
    ).start();
}
~~~
