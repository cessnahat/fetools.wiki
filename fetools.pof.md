- ## *class* Positions
  Object to store and manipulate POF positions. (See www.asrc.info/ASRC%20Documentation/Configuration.html)

  - ### Positions.add(*name, rname, freq, secid, artstag, callprefix, callsuffix, line1, line2, lsquawk, hsquawk*)
    Adds/stores a new position.
    - *name* : the position's name
    - *rname* : the position's name on the radio. Setting this to "-" will set it to be the same as *name*
    - *freq* : the position's radio frequency
    - *secid* : the position's sector ID
    - *artstag* : the character that will be on an aircraft's target while tracked by the position
    - *callprefix* : the callsign prefix that this position uses (e.g. BOS, PDX, NCT)
    - *callsuffix* : the callsign suffix that this position uses (e.g. GND, TWR, APP)
    - *line1* : NOT USED ANYMORE
    - *line2* : NOT USED ANYMORE
    - *lsquawk* : the lowest squawk code allocated to the position
    - *hsquawk* : the highest squawk code allocated to the position

  - ### Positions.set(*name, \*\*kwargs*)
    Updates/sets specific value(s) of a position. For example, here we change the frequency:
    ```python
    >>> pos.get("San Carlos Tower", "freq")
    '118.600'
    >>> pos.set("San Carlos Tower", freq=119.0)
    >>> pos.get("San Carlos Tower", "freq")
    '119.000'
    ```
    Valid kwargs are `name`, `rname`, `freq`, `secid`, `callprefix`, `callsuffix`, `line1`, `line2`, `lsquawk`, `hsquawk`.

  - ### Positions.rename(*old, new*)
    Renames a position.

  - ### Positions.get(*name, attrib*)
    Gets an entire position or one of its values. *attrib* is optional. When *attrib* is specified, only that value will be returned. Otherwise, a dictionary representation of the position will be returned. Valid *attrib*s are `'name'`, `'rname'`, `'freq'`, `'secid'`, `'callprefix'`, `'callsuffix'`, `'line1'`, `'line2'`, `'lsquawk'`, and `'hsquawk'`. The dictionary's keys are the same.

  - ### Positions.remove(*name*)
    Removes a position.

  - ### Positions.positions()
    Returns a list of all positions (names).

  - ### Positions.dumps(*client*)
    Returns a string representation of Positions. *client* must be either `'vrc'`, `'vstars'`, or `'veram'`.

  - ### Positions.dump(*file, client*)
    Calls `Positions.dumps(client)` and writes the output to *file*. *file* can be a file name (string) or a file-like object.

  - ### Positions._dumpxml()
    Returns the positions in the vSTARS/vERAM format as an `xml.etree.ElementTree.Element` python object.

- ### loads(*text*)
  Positions factory function. Get positions from the string *text* (must be in VRC or vSTARS/vERAM format).

- ### load(*file*)
  Positions factory function. Calls `Positions.loads` and passes in the contents of *file*. *file* can be a file name (string) or a file-like object.