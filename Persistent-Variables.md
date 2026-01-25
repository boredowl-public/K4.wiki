# Persistence

In many systems it is desirable to maintain the value of variables (used for settings and preference) between power cycles and restarts of the embedded device. On a desktop system this is done by saving values in the filesystem. In embedded systems this is most often done by saving in flash or EEPROM devices. Many K4 systems have such storage and support primitive words for reading and writing bytes to the devices.

The persistence words normalize the interface to flash or EEPROM spaces. The specific system words are not used, and no knowledge of the devices is needed. These words provide simple functionality to mark a variable as persisted then the system ensures the values are saved and restored.

## Marking a persisted variable

## Saving and restoring
