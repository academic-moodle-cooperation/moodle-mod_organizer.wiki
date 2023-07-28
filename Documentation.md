# News flash (28.07.2023) !!!
**A new organizer version 4.2 for Moodle 4.2 INCLUDING the multi-booking feature has been published yesterday: https://moodle.org/plugins/mod_organizer.**
**It is tested and runs also with Moodle version 3.11, but you have to manipulate the "requires"-parameter in version.php to get it upgraded.**

# What for?
The goal of this documentation is  to describe current changes and new functions of the Moodle activity Organizer in detail.

# Status quo and Roadmap

The **current version** of the organizer is **4.1.1**, which has been adapted to the Moodle Version 4 standards.

The next version of the organizer for Moodle Version 3.11 (**Organizer 3.11.5**) will be released by end of february 2023 and will include the possibility to **book more than one slot** per participant in an organizer instance.

A **completely new developed version** of the organizer is in construction and presumably will be released in summer or autumn 2023. It won't be compatible with the current versions of the organizer.

# Organizer version 3.11.5/6/7 (including multiple bookings)

Documentation of the changes that come along with organizer version 3.11.5. 

## Multiple bookings per participant

Now it is possible for participants and groups to book more than one slot per organizer instance.

### Instance setting

In the organizer settings you will find two new input fields:
* Minimum of slots (a participant has to book)
* Maximum of slots (a participant is able to book)

![Two new settings fields](http://www.tom4you.com/images/organizer_settings_minmax2.png)

_Notice: The default values (1 and 1 respective) make this organizer instance work like the organizer used to do before the introduction of the multiple bookings feature in version 3.11.5._

These settings can only be changed if no bookings exist. **==> Update for Version 3.11.7: Now you can change these values anytime you like.**

### Student view

Participant's now see a graphic in the "My slots" section which shows their multiple booking status. How many of the required bookings has been made? Has the maximum of allowed bookings been reached?

![Student view with multiple bookings status](http://www.tom4you.com/images/organizer_studentview2.png)

#### Re-Registrations

Re-Registrations are still possible. The last booking made is replaced by the new one.

### Registration view

Above the list of participants and their bookings you find following information:
* How many participants are there in this instance
* What is the minimum amount of slots to be booked by a participant
* What is the maximum amount of slots a participant is allowed to book
* How many participants have reached the minumum, how many participants have reached the maximum of bookings

![Summary registration status of this instance](http://www.tom4you.com/images/organizer_registrationview_summarynew.jpg)

If you press the button for sending the reminder emails now, an email will be sent to every participant who has not reached the minimum of booked slots yet.

In the list you find an entry of every booking now. If a participant has no slots booked yet the list show only one row for this participant (without booking data). So you are still able to find and grade a single user or to send him/her a reminder email or to assign him/her a slot.

The new column "Total of bookings" shows the amount of bookings a participant has done preceded by a "#". For example: "#3" means, this participant has 3 slots booked in this organizer instance. _Notice: If you insert "#3" in the search field you can filter all participants who have booked 3 slots._

![Column Total Bookings in registration view](http://www.tom4you.com/images/organizer_totalbookings2.jpg)

### Grading

If you activate grading for an organizer instance you have to choose the way moodle sums up all the grades of a single user. Under "Grade" - "Aggregation method" in the organizer settings you can choose between "Mean of grades" (= default), "Natural" (simple addition of user's grades), "Highest Grade" or "Lowest Grade".

### Waiting lists

Now as participant you can book as many waiting lists as you like. If a place in of these slots is released, your waiting list entry will be promoted to a booking and the program checks, if you have reached the maximum amount of bookings a participant is entitled to have. If so, all your waiting list entries will be dismissed.

## Slot overview options

![Slot overview functions](http://www.tom4you.com/images/slotoverviewoptionsnew.jpg)

### 1. Display of slot usage statistics 

* Amount of outstanding bookings so that every participant reaches the minimum amount of bookings.
* Amount of places over all slots that are not booked yet.
* Amount of all slots with a start date in the future.

### 2. Slot overview options that enlarge the selection of slots (if they are activated)

* (Display also) Hidden slots
* Also past time slots - **Be aware: Past time slots are not shown by default!**

### 3. Slot overview filter options

* Text search field
* My slots only - A slot is only shown if the actual user is a **teacher** of it.
* Free slots only - Notice: It is not possible anymore that "Free slots only" and "Booked slots only" are both activated.
* Booked slots only

### 4. "Slots shown" and "Show all participants"

* NNew: The amount of currently displayed slots is shown.
* Show all participants - If you activate this option, all participants in all slots will be revealed. If you deactivate this option all participants in all slots will be hidden.

### New: Option to show/hide participants

As teacher you can now hide the participants in the slots overview list to get a better overview of the slots. Especially useful if you have many participants per slot.
You can show/hide the list of participants in every slot or in all slots at once (see above).

Participants are hidden:

![Show/Hide participants](http://www.tom4you.com/images/showallparticipantsoff2.jpg)

Participants are shown:

![Show/Hide participants](http://www.tom4you.com/images/showallparticipantson2.jpg)


## Adding slots

New: If you choose the day and time of the "from-date" the program sets the date and time of the "to-date" always so, that one slot is created. You can enlarge this period than manually as you wish.

## Deleting an appointment

If an appointment was assigned by a teacher it can be deleted by a teacher as well. Involved students get notified. Use action link "Delete appointment" in the registration view.

![Delete appointments in registration view](http://www.tom4you.com/images/organizer_deleteappointment2.jpg)

## Old and new in-app notifications in Moodle style

Nearly any action an organizer user can take will now result in a good visible feedback notification designed with typical Moodle notification styles and placed at the common page region.

![User action's feedback in notification styles](http://www.tom4you.com/images/organizer_notifications.png)
