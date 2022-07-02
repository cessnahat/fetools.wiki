- ### ddtosct2(*decLat, decLon*)
  Converts a pair of points in decimal degrees to VRC's `Hddd.mm.ss.sss` format.
  ```python
  >>> ddtosct2(45.5, -122.23452)
  ('N045.30.00.000', 'W122.14.04.272')
  ```

- ### sct2todd(*lat, lon*)
  Converts a pair of points in `Hddd.mm.ss.sss` to decimal degrees.
  ```python
  >>> sct2todd("N045.30.00.000", "W122.14.04.272")
  (45.5, -122.23452)
  ```

- ### ddtonasr(*latDD, lonDD*)
  Converts a pair of points in decimal degrees to `ddd-mm-ss.sssH`.
  ```python
  >>> ddtonasr(37.83778611, -122.434238889)
  ("37-50-16.030N", "122-26-03.260W")
  ```

- ### nasrtodd(*latText, lonText*)
  Converts a pair of points in `ddd-mm-ss.sssH` to decimal degrees.
  ```python
  >>> nasrtodd("37-50-16.030N", "122-26-03.260W")
  (37.83778611, -122.434238889)
  ```