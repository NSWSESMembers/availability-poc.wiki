


***

## Phase 1 Requirements

### Availability 

**[1.39]** For every unit a person is associated with availability can be recorded for the following types:

- **[1.3]** Immediate Response (15mins)
- **[1.4]** Non-Response (tree job 1-2 hours)
- **[1.5]** OOAA Deployments

**[1.2]** Availability can be recorded as a day of the week or specific times of the day (e.g. 5p-10p). _

**[1.37]** For usability, the default time increments for availability can be configured (e.g. 15min, 30min, 1hr, 3hr, 6hr, 12hr, 24hr). The default is 1hr (assumed).

**[1.38]** If availability is not recorded, a person is considered available.

**[1.29]** Recurring availability can be repeated and applied to all futures dates (e.g. Mon-Thurs 5-10p). 

**[1.30]** At any time, a pattern of availability may be overridden for a single day without breaking the ongoing pattern. 

**[1.7]** Availability (future) can be edited at any time.

**[1.47]** Users may optionally record notes against any availability.

**[1.54]** A user may mark themselves as unavailable until a specified date (maximum 1 year).





### Job Response

### Usability

_[1.50]_ On time sensitive screens (availability, job details), data should be real time (refreshed automatically when changes are made)

## Phase 2 Requirements

### Usability 

_[1.73]_ If a mobile device has no connectivity allow the user to update the app offline (and changes load automatically once connectivity is restored)










-----

# Requirements

## Availability

### Availability Entry 

1. Availability is measured in time increments that are either:

* Day(s) of the week
* Specific times (e.g. 5p-10p) within those days (or the default of all day)

2. Availability patterns can be repeated and applied to future availability

3. Availability can be specified per:

* Job Type (Immediate response, non response, OOAA deployments)
* Unit (for dual-unit members)

4. User is available by default if no changes have been made to their availability/non-availability.

5. User can mark themselves unavailable (for a maximum duration of 1 year)

6. User can override a single day (available or unavailable?) within a pattern without breaking the ongoing pattern

7. User can record additional comments against their availability (assume for each job type/unit?)

### Availability Views

1. Ability to search for a specific date or date range to view availability

### Availability Settings

1. Allowing users to specify whether or not they receive requests regardless of their current availability status

2. Allowing users to set their time preferences for when indicating times available/not available. i.e. 15 min blocks, 30 min blocks, Hourly blocks etc

## Person Detail

1. Display each member’s immunisation status on the Member Availability App (high level indication only)

2. The solution shall display rolled up capabilities by their corresponding codes. E.g. RCR = Road Crash Rescue, GLR = General Land Rescue (Full set of codes and corresponding capabilities to be determined)

3. Integration with the currency source of truth solution

## Deployment 

1. Allowing authorised users to send notifications to members about to be deployed including all deployment information: i.e. deployment dates (start, finish, and travel dates), times, location (where they’re being deployed to – region and unit if applicable), role, accommodation details etc

## Authentication

1. User shall sign into an oAuth compliant authentication service

## Group Management

1. Ability to create groups within a unit eg Wollongong unit has multiple groups managed by team leaders. Would need to be able to filter screens, reports and messaging by these groups.

## Team Formation

1. Allowing users (available and unavailable) to respond to jobs regarding their attendance with a 'yes' or 'no'.

2. Notifying the requesting user when a member has responded 'yes' 'or 'no' to a job.

3. Allowing authorised users to view a list of users who have responded 'yes' and 'no' to a job.

4. Allowing authorised users to see updates to the list of users responding yes to a job in real time.

5. Allowing users who have responded yes to a job, to see other users who have also responded yes to that job.

6. Allowing all unit users, to see updates to the list of users responding yes to a job, in real time

7. Allowing authorised users to send further notifications to users, or groups of users, of their choosing who have responded 'yes' to a job

8. Allowing authorised users to create teams from those users who have responded yes to a job. (beacon and availability solution integration point).

9. Allowing authorised users to notify users who responded yes to a job, that they are not required. (Message detail yet to be determined).

10. When a user responds yes to a job, the solution shall calculate an eta to unit and eta to job location based on their actual location.

11. Allowing users to change the eta for when they will arrive at the job when the meeting point is different to the unit address, or they are not at their home address.

12. Allowing users to change their initial yes/no response.

13. Allowing users to enable/disable geo location tracking in their settings. When enabled this will then show their location and ETA in relation to a job once they have responded yes to a job until they are either stooddown from a team or the team is stooddown or the job is complete.

14. Mobile device users should receive notifications regardless of whether or not the user is logged into the app

15. Allowing users to select whether they will meet at the unit headquarters or at the job location

## Usability Requirements  





