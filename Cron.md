UES enrollment tries to be as automatic as possible by running during Moodle [cron](http://docs.moodle.org/20/en/Cron). The module will generate reports, validate that its running, reprocess errors, and perform manifestation during [[the enrollment process]]. If UES is set to be automatic, it will run every day.

## Settings

- _Process by Department_: If this option is enabled, then UES will process enrollment information by department instead of section. A provider _may not_ have this method implemented. Check at the bottom of the UES settings for information about the chosen enrollment provider.
- _Daily Cron_: If this is enabled, then UES is automatic. Otherwise, UES is run manually by directing your browser to `{MOODLE_WEB_ROOT}/admin/cron.php`.
- _Currently Running_: This setting is set by UES when [[the enrollment process]] starts and unset when the process finishes. This setting exists to prevent overlapping UES processes. Should something terrible have happened during the process, an admin can manually unset this setting for the next cron run.
- _Starting Hour_: This setting will make sure that UES starts on this particular hour. Ideally, you would want this hour to be a low usage time like early in the morning or late at night.
- _Error Threshold_: Should any errors occur during previous enrollment processes, UES will try to automatically reprocess the errors with the given error state. This setting will limit the number of errors it can process automatically.
- _Email Logs_: At the end of [[the enrollment process]], UES will email the execution log to all system admins. This log is lengthy, and could potentially occur daily, so some system admins might want to opt out of getting this type of email. Regardless of this setting, an error log is sent to each admin.

## Example Settings

![Cron Settings](https://tigerbytes2.lsu.edu/users/pcali1/ues/ues_cron_settings.png)