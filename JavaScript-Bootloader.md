# JavaScript Bootloader

When the web kiosk stack boots, it writes the Ethernet MAC address to a JavaScript file, and then launches a bootloader page which runs JavaScript to determine what application, with what options, to launch. Here is the sequence of steps performed by the bootloader:

* Test whether the internet can be reached, and if not display an "unplugged cable" icon
* Check MAC id against up to four configuration repositories to get back configuration URLs
   * Configuration repository may return two URLs, including an alternate backup application source
* Check up to five validation servers to confirm that application URL is valid (safety measure against screen takeover by compromise of configuration repository)
* Pre-fetch HTML for application page to confirm application is available
  * Check backup application source if primary application source returns non-200 response
* Launch application page if valid and fetchable

