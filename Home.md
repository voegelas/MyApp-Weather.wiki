# MyApp::Weather

[![Workflow Status](https://github.com/voegelas/MyApp-Weather/actions/workflows/linux.yml/badge.svg?branch=main)](https://github.com/voegelas/MyApp-Weather/actions)
[![Coverage Status](https://coveralls.io/repos/github/voegelas/MyApp-Weather/badge.svg?branch=main)](https://coveralls.io/github/voegelas/MyApp-Weather?branch=main)

MyApp::Weather is a [Mojolicious](https://mojolicious.org/) web application that gets weather forecasts from [MET Norway](https://api.met.no/) and produces web calendars in the iCalendar data format. Calendar events have got a short summary and a longer description of the
weather conditions.

    BEGIN:VEVENT
    UID:58d61e67800ce518ca9eef11d0347fa3e6ea3a68
    DTSTAMP:20211106T020745Z
    DTSTART;VALUE=DATE:20211107
    SUMMARY:🌫☀️ 6/-1°
    LOCATION:Oslo
    DESCRIPTION:00-05:   2° Fair\n05-10:   1° Fog\n10-12:   4° Partly clo
     udy\n12-18:   6° Clear sky\n18-22:   2° Clear sky\n22-24:  -1° Fair
    COMMENT:Based on data from MET Norway
    CLASS:PUBLIC
    TRANSP:TRANSPARENT
    X-SOGO-SEND-APPOINTMENT-NOTIFICATIONS:NO
    END:VEVENT