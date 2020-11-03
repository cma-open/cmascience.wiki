This page defines and details the project software requirements

These specifications are used to select design options during the software development, and help inform its testing

For the context of this training repo, but also relevant to real world projects is the need to set early development goals that result in a working and testable software system as soon as possible in the development cycle.

Two initial requirements are listed here that are both quickly achieveable and testable

### Software purpose

Aim 1:
- A command line tool to list the current range of datasets available via hadobs (static list)

Aim 2:
- A command line tool to list the current, up to date, citation counts for each main refernce paper for the list of available datasets via hadobs

Aim 3:
- A command line tool to list the current range of datasets available via hadobs (dynamic, scrape from website)


### Software use and user inputs

- Software to be run via command line calls, via linux


### User level

- The system is designed for an novice level user of climate data
- The user will be expected to be intermediate linux user


### Non-functional requirements

- User friendly, simple, but well desgined outputs
- Rapid calculation and analysis (no human detectable delay, <= 2s)
- System resource = basic linux setup
- Network resources = requires internet access 
