#1) Set one secret per user. Eg: secret ‘xys’ is set up for user to show only ‘Lead’

#2) Create a “Lead” with “Next Contact By” a user and event is automatically added to their calendar

#3) Now call the URL with “xys” secret and you can import the calendar

On my local system I used the below URL. You can modify as per the test instance.

http://test.erpnext.version12:8027/api/method/icalfeed.icalfeed.utils.calendar.download_calendar?secret=xys

#4) After this I downloaded the calendar file and imported into my system

