**This Wiki contains a comprehensive documentation of all the features and functionalities of the "old" organizer (up to version 5.0, 2025) from the developers view, written by [Thomas Niedermaier](https://github.com/bluetom), maintainer of the old organizer for some years now.**

**If you have something to add please open an issue [here](https://github.com/academic-moodle-cooperation/moodle-mod_organizer/issues), thank you very much!**

# What for?
The goal of this documentation is  to describe the features and functionalities of the Moodle activity Organizer in detail, so that nothing gets lost when the new organizer team takes over by coding the complete new organizer from scratch, due to be published autumn 2025.

# What is it? Why using the Organizer?

The Organizer enables students to register for appointments, which can be created by teachers. There are some tools with this functionality at the Moodle plugin market, you find a comparison table of their features [here](https://academic-moodle-cooperation.org/dokumentation/bookingapps/). The main advantage of the organizer is the comfortable way of creating time slots for various timeframes and the extensive notification features around the booking process.

# The documentation of the "Old Organizer"

Notice: The numbers like #U7253 or #F6043 are AMC internals (they relate to issues of the new "Organizr") and are meaningless for the community.

[[Plugin Settings]]
Organizer settings for the whole Moodle site

[[Instance Settings]]
Add and edit an Organizer instance

[[Adding-Slots]]
Creating slots for participants to book

[[Notifications]]
What notifications are sent and what are the configuration options

[[Calendar-Events]]
Which calendar events are when written by Organizer

Student view [(#U7253)](https://redmine.academic-moodle-cooperation.org/issues/7253)
Presents a list of slots to participants which can be booked or has already been booked.

Appointment view [(#U8168)](https://redmine.academic-moodle-cooperation.org/issues/8168)
A view for trainers only, lists all the slots of an organizer instance and its bookings and includes the possibility to edit, add or delete slots one by one or in bulk.

Registration view [(#F8170)](https://redmine.academic-moodle-cooperation.org/issues/8170)
A view for trainers only which lists all the participants resp. groups who can book slots in this organizer instance.