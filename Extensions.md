UES extensions are standard [Moodle plugin points](http://docs.moodle.org/dev/Developer_documentation?rdfrom=http%3A%2F%2Fdocs.moodle.org%2F22%2Fen%2Findex.php%3Ftitle%3DDevelopment%26redirect%3Dno#Make_a_new_plugin) like blocks, mods, etc that respond to specific UES [[events]], which in turn can modify or observe [[the enrollment process]].

## Decoupled Extensions

With extensions applied in this manner, it is possible to have zero to 100 or more extensions __working at the same time__. All of this can be done __without modifying UES core code__, very similar to the way Moodle itself can be extended.

## Existing Extensions

Extension authors can modify this page to include a link to their extension and a brief description of what it  does and how it works.

- [cps](https://github.com/lsuits/cps): CPS (Course Preferences System) allows instructors to customize creation and enrollment preferences, and adds tables storing these preferences. Follow the previous link to get a better more in-depth description and examples of use cases.

- [ues_logs](https://github.com/lsuits/ues_logs): This extension provides a read only student enrollment log (specifically adds and drops), so teachers can follow enrollment behavior in their class.

- [ues_reprocess](https://github.com/lsuits/ues_reprocess): This extension creates a _Reprocess_ link under the _Users_ node in the _Settings_ block. The extension allows instructors to reprocess the course on demand  (UES is provided time-sensitive information, therefore this is possible).