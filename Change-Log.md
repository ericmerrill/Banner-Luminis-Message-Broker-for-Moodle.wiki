View [Github Commits](https://github.com/merrill-oakland/Banner-Luminis-Message-Broker-for-Moodle/commits/Release) to see more detailed information.

### Release 3.3.1
* Improve handling of start and end times for crosslisted courses. Thanks to Charles Fulton.

### Release 3.1.0/3.3.0
* Add support for course end dates, and a tool to backfill course end dates for a term. (*3.3.0 only*)
* Fix error on enrollment methods page due to missing can_hide_show_instance().
* Change instance_deleteable() to can_delete_instance().
* Fix error in ignore domain case setting. Thanks to Charles Fulton.

### Release 3.0.1
* Fix typo in setting up course default settings. Thanks to Michael Spall.

### Release 3.0.0
* Change default for "Use Moodle default course settings" to true.
* Improve handling of Moodle default course settings.
* Fix bug with missing/deleted categories.
* Use the Moodle delete_user library function.
* Only show enabled auth plugins on the settings page.
* Add option to record SCT ID to the database. For upcoming grade exchange work.
* Fix a bug that was causing unneeded database updates.
* Add defaults for settings missing them (Thanks to Charles Fulton).
* Moodle minimum version move to 2.6.0.

### Release 2.9.0
* Added option to filter live connections by hostnames and IP addresses.
* Added options to whitelist or blacklist courses and enrollments by term.
* Separated person city and address into separate settings.
* Added live import URL to the Live Import settings area.
* Number of strings updated, some settings renamed.
* Bug Fixes:
    * Fixed bug that would cause user addresses to be overwritten.
    * Fixed fatal DB error when phone, address, or city options are enabled in some cases.
    * Fixed false username collisions when username capitalization does not match.
    * Improved failure HTTP codes for live connections

### Release 2.7.1
* Get the term code from the XLS code if possible.
* Prevent course names longer than 255 characters.
* Moving minimum Moodle version to 2.4.

### Release 2.7.0
* Fix LMB down notification emails.

### Release 2.6.2
* Fix problem where users were not dropped from crosslists during an extract processing.
* Improve performance in extract drops by using a recordset.
* Define xmlcache variable.

### Release 2.6.1
* Replace all instances of mark_context_dirty.
* Replace access to modinfo with course_modinfo for Moodle 2.6 and above.

### Release 2.6.0
* Converting all get_context_instance() to context_xxx::instance().

### Release 2.5.3
* Fix problem where categories were always created hidden with some settings. CONTRIB-4728.

### Release 2.5.2
* Fixing problem where clean install couldn't be done in Moodle version before 2.5 - Thanks to MDL-37726.
* Actually make the list of terms to sort by id number - was supposed to happen in 2.5.1.

### Release 2.5.1
* Option to obey enrolment restriction dates.
* Addition of 3 extra roletypes (03, 04, 05).
* Fixing error when logging path location is blank.
* Sort the menu of term in Reprocess Enrolments and Prune Tables.
* LMB endpoint security must now be explicitly disabled. 
    *  For backwards compatibility, if LMB is enabled and no username or password is set, security is set as disabled during the upgrade.
* Catch exception thrown when course shortname or idnumbers collide. (CONTRIB-4559)
* Less strict status checking when making crosslists. Prevents partial completion.
* Records are no longer saved in enrol_lmb_raw_xml when storexml is set to never. (https://github.com/merrill-oakland/Banner-Luminis-Message-Broker-for-Moodle/issues/3)
* secure/xmlservice.php (which you probably shouldn't be using...) applies the same security as liveimport.php

### Release 2.5.0
* Fixing lmbcheck variable name (Good catch from Chris Folin CONTRIB-4263)
* Remove depreciated use of make_categories_list (CONTRIB-4299)
* Set default language when creating new users (Thanks to Charles Fulton - CONTRIB-4054)
* Fixed undefined variable error. (CONTRIB-3940)
* Moved minimum Moodle version to 2.2.0.

### Release 2.1.9
* Fix for logging to a file. (Thanks to Charles Fulton - CONTRIB-3941)
* Improve drop for crosslisted courses when crosslist is removed. Rerun XLS Drop Tool.
* Fixed DB error in some crosslist cases.


### Release 2.1.8
* Fix enrol_lmb_plugin->get_config to meet E_STRICT requirements.
* Fixed flaw in logic for dropping users from crosslists (and when crosslists are removed) (CONTRIB-3913).
* Added tool to cleanup the incorrectly dropped crosslists.
* Grades are only recovered if the user is not already installed. Significantly improves bulk import times.
* Added custom field mapping. Map XML data to a user custom field. (CONTRIB-3618 - Thanks to Charles Fulton!)
* Fixes to group enrolments if courses are deleted and recreated.


### Release 2.1.7
* Significant performance increase when processing on large site. Added indexes to common columns.
* Add option force password, or set it only on user creation.
* Fix to cron file processing (CONTRIB-3702)
* Possible problem with crosslist groupings. (CONTRIB-3698)
* Problem during call process_enrolment_log in enrol_lmb_force_course_to_db. (CONTRIB-3699)
* Removed calls to print_header (depreciated). (CONTRIB-3701)
* Fix various missing variable errors. (CONTRIB-3700)


### Release 2.1.6
* Option to restore old user grades during re-enrollements.
* Fixed problem where settings may be lost during upgrade from Moodle 1.9.x and below to Moodle 2.x (CONTRIB-3626).


### Release 2.1.5
* Fixed problem where users may be dropped from cross lists when dropped from one member course (CONTRIB-1728).
* Option to set domain comparison to case-insensitive.
* Added option to ignore capitalization for email domains. (Thanks to Charles Fulton)
* Option to disable enrolments instead of deleting them.
* Tools moved into the settings block hierarchy (Site Administration>Plugins>Enrolments>Banner/Luminis Message Broker>Tools).


### Release 2.1.1
* Changed code to match moodle style guidelines.
* Changed storage of raw XML to serialize format instead of print_r
* Fixed possible fetal error with add and drop. Fixed bug that cause skipping of cross lists.
* Fixed error with handeling of course section count calculation.
* Adds lmb instance to courses found without it.
* Added code to process folder on cron.
* Add option to disable % logging for batch operations.
* Logging made more efficient.
* Added tools to process folders and files from the command line. See enrol/lmb/cli.


### Release 2.1.0
IMPORTANT!:
* Renamed tables to match Moodle conventions, adding enrol_ to the front of table names:
    * lmb_courses    => enrol_lmb_courses
    * lmb_people     => enrol_lmb_people
    * lmb_enrolments => enrol_lmb_enrolments
    * lmb_raw_xml    => enrol_lmb_raw_xml
    * lmb_crosslist  => enrol_lmb_crosslists   (NOTE: added 's' to the end also)
    * lmb_terms      => enrol_lmb_terms
    * lmb_categories => enrol_lmb_categories

If you use any additional scripts that access these tables, they will need to be updated. You can find them
by using the regular expression: `(?<!enrol_)\b(?:OLDNAME)` and then replace with the new name for that table.

* Removed unused functions - check code compatibility:

    * enrol_lmb->lmb_assign_role
    * enrol_lmb->lmb_unassign_role
    * enrol_lmb->process_enrolment
    * enrol_lmb->lmb_assign_role (use lmb_assign_role_log)
    * enrol_lmb->lmb_unassign_role (use lmb_unassign_role_log)
    * enrol_lmb_assign_role_log
    * enrol_lmb_unassign_role
    * enrol_lmb_unassign_role_log
    * enrol_lmb_get_course_contextid
    * enrol_lmb_reset_all_term_enrolments renamed to enrol_lmb_retry_term_enrolments

* Fixed Version display and link to tools on LMB settings page.
* Fixed error in drop percent calculation for bulk processing.
* Fix get string errors in tools.
* Fix errors in tools breadcrumbs.
* Fix set_url() error on tool pages.
* Fixed context errors on tool pages.
* Enrollment processing during course update does not show creation/update error.
* Set some missing defaults in upgrade.php.
* Fixes to some settings using the incorrect enrol/lmb plugin name. Settings migrated to enrol_lmb.
* Fixed Buisness hours minute fields not working correctly.
* Fixed defaults in various setting items.
* Defaults now shown for ims role mapping.
* Sets new users default country to whatever the sitewide config is.
* Completed prune raw xml in "Prune LMB Tables" tool.
* Decresed insert count on enrolment update.
* Added optional_param to importnow.php to skip filetime check (add ?force=1 to url).
* Added options to skip parsing of different types (person, course, crosslist, enrolments)



### Release 2.0.5
* Added option to compute number of sections based on course duration.
* Removed make enrollable option - not supported in Moodle 2.
* Use Moodle's internal course creation tool, enrollment methods added based on default settings.
* Now uses new Moodle 2 meta course system and should work properly.
* Fixed problem with auth names throwing errors and not loading and setting pages.


### Release 2.0.1
* Changes of sourcedidsource and dept columns in lmb_categories to char(128) and char(255) respectively.
* Fixes problem could cause failure when included in a new Moodle install.
* Added nickname processing


### Release 2.0.0
* Minor fix to email domain limitation


### Release 2.0.0b1
* Minor fix to xmlservice file


### Release 2.0.0a5
* Fixes to errors when use has no password
* Fixes to errors when use has no email
* Fixes to enrol/unenroll errors
* Tools fixes
* Fix error when no department found
* Fixed error when no username
* Help strings added to config page


### Release 2.0.0a3
* No email address now caught
* term sourcedid converted to 128 varchar


### Since 0.8.0
* Now displays the module version number on the config page.
* LMB import security can now be applied in the module, instead of needing to modify server settings.
* New option for setting a course as enrollable or not.
* LMB Check grace period is now a text field to allow an arbitrary number of minutes.
* All lang and help files moved into the module directory.
* Added [TERMNAME] option to course title options, which uses the full name of the term.
* Tracking categories in a table now. Because of this, a categories can be renamed once they are created.