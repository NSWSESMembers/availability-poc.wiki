# Availability App Data Model

## Data Model (11/12/2017)

![](https://www.smcculloch.com/images/share/app-data-model-11-12-12.png)

## Entity Explanation

At a high level the data entities are:

**Organisation**: The organisation responsible for the event response (e.g. {State} Emergency Service).

**User**: The user with a login/password, a person participating in events and submitting their availability.

**Capability**: The capability of a particular user (e.g. Flood Rescue 1).

**Group**: A way to organise users together (for purposes of responding to events).

**Schedule**: A pattern of availability applied to a group.

**TimeSegment**: The forecast availability for a particular user (either available, unavailable or tentative)

**Tag**: A label for categorising Organisation, User, Group.

**Event**: The event that needs actioning by a group (e.g. tree down at X location).

**EventResponse**: The details about a user responding to an event.

**Device**: The details about a user's device.

## External Sources of Data

The availability application is designed to be either standalone (complete data model above) or integrated into an organisation's emergency response system. 

In an integrated system, any combination of data for **Users** (including Capability), **Events**, **Groups** & **Schedules**.

## Outstanding Data Questions

### Users vs People

In the current data model, all users must have a login/password but in reality some people responding may not be users of the app (they will respond in other ways, e.g. phone, SMS, etc). 

In the SES system, it separates Users to People (1 to 1) relationship for this reason. Should this app adopt the same approach and we import "people" from operational systems. 

### Units vs Groups

According to this data model, groups are a single list. For operational systems, they define a hierarchy of units (e.g. HQ -> {City} HQ -> Crew 1, Crew 2, Crew 3). Is the data model correct to handle this?

### Group -> Schedule

The current data model has schedules associated with groups. 

In the [requirements](https://github.com/NSWSESMembers/availability-poc/wiki/Release-1.0-Requirements), it states the following:

_[1.2] Availability can be recorded as a day of the week or specific times of the day (e.g. 5p-10p)._

_[1.29] Recurring availability can be repeated and applied to all futures dates (e.g. Mon-Thurs 5-10p)._

It doesn't state that these availability patterns are defined at a group (I had assumed at a user) - is this the correct behaviour?

### Override Time Schedule

The requirements state that the time schedule can be overwritten at any time:

_[1.30] At any time, a pattern of availability may be overridden for a single day without breaking the ongoing pattern._

How does this happen in the existing model?

### Availability Notes

_[1.47] Users may optionally record notes against any availability._

There doesn't appear to be a location for storing notes on availability.




