**connectedPlaces**: list of places that can be reached from this place in a turn.

**plannedWorker**: number of workers in this place, planned by the responsible party.

**currentWorker**: read-only property. To modify this value, the currentWorker value of each apparatus in this place should be modified instead.

**maxResources**: read-only property of storage capacity of this place. It is the sum of the capacity of each apparatus in this place.

**workHoursStart**: when planned workers start working, in hours.

**workHoursEnd**: when planned workers go home, in hours.

**characters**: list of characters currently in this place.

**responsibleParty**: name of the party that is responsible for this place.