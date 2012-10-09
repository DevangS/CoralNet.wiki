## Maintenance Notice

When a developer is updating the server code, manually changing something in the database, or simply restarting the server, it's highly recommended to put a notice on the site saying that the site is under maintenance.  That way, users get the message that they should pause their work (or continue at their own risk) until the site is no longer under maintenance.

To put up the maintenance notice:

1.  Locate templates/maintenance_notice.html on the server and open it with an editor.
2.  If you're not sure what to do, read the comments in maintenance_notice.html (they are instructions).
3.  Locate the line AFTER `{% endcomment %}` which reads something like `{# {% set_maintenance_time "10:30 PM" as maintenance_time %} #}`.  Uncomment this line (remove the `{#` and `#}`) and set the time according to the above instructions.  It's recommended to set the maintenance time at least several minutes later than the current time, to give users a bit of advance warning.
4.  Save your changes.

Then, once maintenance time has begun, start your maintenance work.

Once you've finished your maintenance work, take down the maintenance notice by commenting out the `set_maintenance_time` line.