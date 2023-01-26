# What for?
The goal of this documentation is to describe the various functions of the Moodle activity organizer in detail.

# Status quo and Roadmap

The **current version** of the organizer is **4.1.1**, which has been adapted to the Moodle Version 4 standards.

The next version of the organizer for Moodle Version 3.11 (**Organizer 3.11.5**) will be released by end of february 2023 and will include the possibility to **book more than one slot** per participant in an organizer instance.

A **completely new developed version** of the organizer is in construction and presumably will be released in summer or autumn 2023. It won't be compatible with the current versions of the organizer.

# Documentations in detail

## Multiple bookings per participant (v3.11.5)

In the organizer settings you will find two new input fields:
* Minimum of slots (a participant has to book)
* Maximum of slots (a participant is able to book)

_Notice: The default values (1 and 1 respective) make this organizer instance work like the organizer used to do before the introduction of the multiple bookings feature in version 3.11.5._

## Adding slots (v3.11.5 and v4.1.1)

New: If you choose the day and time of the "from-date" the program sets the date and time of the "to-date" always so, that one slot is created. You can enlarge this period than manually as you wish.

## Registration view (v3.11.5)

Above the list of participants and their bookings you see following information:
* How many participants there are in this instance
* What is the minimum amount of slots to be booked by a participant
* What is the maximum amount of slots a participant is allowed to book
* How many participants have reached the minumum, how many participants have reached the maximum of bookings

If you press the button for the sending of the reminder emails now, an email will be sent to every participant, who has not reached the minimum of booked slots.
In the list you find an entry of every booking. If a participant has no bookings yet the list show only one row for this participant (without booking data).
The new column "Sum of bookings" shows the amount of bookings a participant has reached with a "#" before. I.e: "#3" ... this means, this participant has 3 bookings. _Notice: If you insert "#3" in the search field you can filter all participants who have 3 bookings._

## Waiting queues (v3.11.5)

Now as participant you can make as many waitinglist entries as you like. If a place gets free, your waiting list entry will promoted to a booking and the program checks, if you have slots to book left. If not, all your waiting list entries will be dismissed.

## Slot overview options (v3.11.5)

They are divided in two groups now:
1. The first group ("Show more") places its overview options above the search/filter input field. These options **extend** the selection of rows displayed in the slot list.
2. The second group ("Search / Filter") places these slots overview options right of the search input field, which **narrow down** the selection of displayed rows in the slot list (= filter the list).
