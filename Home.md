# Before you come to class...

1. Install a recent JVM if you don't have one.
   It's important to have at least version 7 (also known, strangely, as 1.7). If you run "java -version" at the command line and get back something like like 'java version "1.7.0_65"', you're fine.
   * Mac users: First, proceed to installing elasticsearch The Apple-provided Java 7 works well, if you have it installed. The most recent OSes don't include Java, so you're stuck downloading it from Oracle's site. Be sure to deselect the Ask.com adware they prompt you to install.
   * Linux users: openjdk is fine. It's what I use in production.

2. Install elasticsearch 1.4 or greater.
   At https://www.elastic.co/downloads/past-releases/elasticsearch-1-4-4, the download links are subtlly hidden at the top of the page; just search for "zip".

3. Make sure it runs.
   

Attendees need to install ES 1.4 or greater and have a way to send HTTP POST requests, e.g. curl.