### fetools.pause()
"Press any key to continue" functionality.

### fetools.**cls**()
Clears the terminal/command prompt.

### fetools.**rgb_to_int**(*r, g, b*)
Converts an RGB color to VRC's 24-bit format. Returns an int.
```python
rgb_to_int(12, 34, 56) -> 3678732
```

### fetools.**int_to_rgb**(*num*)
Converts a 24-bit color to RGB. Returns a tuple in the format of `(r, g, b)`.
```python
int_to_rgb(3678732) -> (12, 34, 56)
```