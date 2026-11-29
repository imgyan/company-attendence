Welcome to your
workplace portal.
Manage attendance, working hours, leave requests and employee expenses from one place.




## Attendance location labels and event details

The Admin attendance report displays **Office**, **Remote**, **Location captured**, or **Location unavailable** instead of raw IP/device strings. Click either location chip to view the corresponding event's device, OS, browser, IP (admin audit detail), GPS coordinates, accuracy, and Google Maps link when coordinates were captured. Check-in and check-out capture independently. GPS is optional: if permission is declined or unavailable, attendance still proceeds and the report displays Location unavailable.

To enable Office/Remote classification, set the Vercel environment variables:

- `ATTENDANCE_OFFICE_LATITUDE` — office latitude
- `ATTENDANCE_OFFICE_LONGITUDE` — office longitude
- `ATTENDANCE_OFFICE_RADIUS_METERS` — optional geofence radius in meters (defaults to 150)

If office coordinates are not configured, captured GPS points are labeled **Location captured** rather than incorrectly classified. Deploy over HTTPS for browser GPS permissions.
