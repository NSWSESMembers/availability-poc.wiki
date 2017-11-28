# Requirements

## Availability

1. Availability is measured in time increments that are either:

* Day(s) of the week
* Specific times (e.g. 5p-10p) within those days (or the default of all day)

2. Availability patterns can be repeated and applied to future availability

3. Availability can be specified per:

* Job Type (Immediate response, non response, OOAA deployments)
* Unit (for dual-unit members)

4. User is available by default if no changes have been made to their availability/non-availability (is this to all job types?)

5. User can mark themselves unavailable for a maximum duration of 1 year

6. User can override a single day (available or unavailable?) within a pattern without breaking the ongoing pattern

7. User can record additional comments against their availability

### Availability Settings

1. Allowing users to specify whether or not they receive requests regardless of their current availability status
2. Allowing users to set their time preferences for when indicating times available/not available. i.e. 15 min blocks, 30 min blocks, Hourly blocks etc

## Authentication

1. User shall sign into an oAuth compliant authentication service

## Group Management

1. Ability to create groups within a unit eg Wollongong unit has multiple groups managed by team leaders. Would need to be able to filter screens, reports and messaging by these groups.

## Integration



## UI Requirements

1. On time sensitive screens (availability, job details), data should be real time (refreshed automatically when changes are made)

***



13. Ability to search for a specific date or date range to view availability
14. About Us page
16. Display each member’s immunisation status on the Member Availability App. High level indication only as there are privacy restrictions stopping the display of the detail status of each member’s immunisation record.
17. If a mobile device has no connectivity allow the user to update the app offline (and changes load automatically once connectivity is restored)
18. Integration with beacon
19. Integration with SAP
20. The solution shall display rolled up capabilities by their corresponding codes. E.g. RCR = Road Crash Rescue, GLR = General Land Rescue (Full set of codes and corresponding capabilities to be determined)
21. Integration with the currency source of truth solution
22. Allowing authorised users to send notifications to members about to be deployed including all deployment information: i.e. deployment dates (start, finish, and travel dates), times, location (where they’re being deployed to – region and unit if applicable), role, accommodation details etc
23. Allowing users (available and unavailable) to respond to jobs regarding their attendance with a 'yes' or 'no'.
24. Notifying the requesting user when a member has responded 'yes' 'or 'no' to a job.
25. Allowing authorised users to view a list of users who have responded 'yes' and 'no' to a job.
26. Allowing authorised users to see updates to the list of users responding yes to a job in real time.
27. Allowing users who have responded yes to a job, to see other users who have also responded yes to that job.
28. Allowing all unit users, to see updates to the list of users responding yes to a job, in real time
29. Allowing authorised users to send further notifications to users, or groups of users, of their choosing who have responded 'yes' to a job
30. Allowing authorised users to create teams from those users who have responded yes to a job. (beacon and availability solution integration point).
31. Allowing authorised users to notify users who responded yes to a job, that they are not required. (Message detail yet to be determined).
32. When a user responds yes to a job, the solution shall calculate an eta to unit and eta to job location based on their actual location.
33. Allowing users to change the eta for when they will arrive at the job when the meeting point is different to the unit address, or they are not at their home address.
34. Allowing users to change their initial yes/no response.
35. Allowing users to enable/disable geo location tracking in their settings. When enabled this will then show their location and ETA in relation to a job once they have responded yes to a job until they are either stooddown from a team or the team is stooddown or the job is complete.
36. Mobile device users should receive notifications regardless of whether or not the user is logged into the app
37. Allowing users to select whether they will meet at the unit headquarters or at the job location