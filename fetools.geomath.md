- fetools.geomath.**ddtodms**(*decLat, decLon*)
    - Converts a pair of points in decimal degrees to VRC's `Hddd.mm.ss.sss` format.
      ```python
      ddtodms(45.5, -122.23452) -> ("N045.30.00.000", "W122.14.04.272")
      ```

- fetools.geomath.**dmstodd**(*lat, lon*)
    - Converts a pair of points in `Hddd.mm.ss.sss` to decimal degrees.
      ```python
      dmstodd("N045.30.00.000", "W122.14.04.272") -> (45.5, -122.23452)
      ```