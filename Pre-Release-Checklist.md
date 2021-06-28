Things to test before publishing a new release. Those are mainly things that are hard/impossible to catch via automated testing because they actually need the real hardware to run on.

* [ ] Flash Bluejay
* [ ] Change settings - write, read, disconnect, read again
* [ ] Flash different version of Bluejay, make sure settings are migrated
* [ ] Change melody to a long melody, disconnect
* [ ] Make sure reading instantly fails properly while melody is playing
* [ ] Make sure reading settings works after melody finishes playing
* [ ] Flash BlHeli_S
* [ ] Make sure no settings where migrated from Bluejay
* [ ] Disable common settings
* [ ] Change common settings
* [ ] Enable common settings and make sure common settings are shown out of sync
* [ ] Flash mistagged BlHeli_S firmware and make sure that it is recognized as such
* [ ] Check that battery voltage is shown
* [ ] Spin up all motors
* [ ] Spin up a single motor
* [ ] Check that sliders are working