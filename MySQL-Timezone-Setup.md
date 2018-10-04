With more recent versions of `activerecord-jdbcmysql-adapter`, we have to do a bit of extra setup of MySQL timezones, otherwise you'll get an error like:

> ActiveRecord::JDBCError: The server time zone value 'PDT' is unrecognized or represents more than one time zone. You must configure either the server or JDBC driver (via the serverTimezone configuration property) to use a more specifc time zone value if you want to utilize time zone support.

Here's what you'll need to do:

1) run `mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql`. This will populate MySQL's internal list of timezones and other variables regarding how to calculate them. **BE AWARE** that you will need to re-run this command on a periodic basis, as timezone info and the info to calculate them changes apparently (not sure if thats just to take into account tiny countries changing their timezones all the time, or if its actually necessary for big stable timezones like America/Los_Angeles). Personally, I'm guessing to be safe re-run this command every time the tzdata package updates? (if you are using Linux)

2) in your my.cnf, under the `[mysqld]` group, put `default-time-zone='America/Los_Angeles'` (or whatever timezone you want). For example:

```
[mysqld]
default-time-zone='America/Los_Angeles'
```

3) Restart the MySQL server, so that it isn't using previously cached timezone data. (When re-running step 1, you'll also need to restart the MySQL server afterwards)

***


*** OPEN QUESTIONS ABOUT THE PROCESS ABOVE:
* How often do we need to re-run step 1 if we aren't dealing with unstable timezones from smaller countries that frequently change their definition? Do we need to re-run step 1 for a big, well known timezones like 'America/Los_Angeles' for example? I'm assuming that we don't need to re-run step 1 just because of things like daylight savings time taking effect do we?
**In summary: my guess is we only need to re-run step 1 when a timezone's *definition* changes, and otherwise its fine to leave as is. Is that correct?**
* Is it to re-run step 1 *on-the-fly*, while we are still using the database? We definitely need to restart MySQL *after* step 1, but should we stop Rails from accessing MySQL while we are importing the timezone data?
* The man page says we should use the `--leap` option if we need leap second data... do we? Does Rails take into account leap seconds? Would we be in trouble if one used leap seconds and the other didn't?


