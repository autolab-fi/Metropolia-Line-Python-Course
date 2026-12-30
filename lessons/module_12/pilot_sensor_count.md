---
walkthrough: cable-scanner
---
# Find the Buried Cable

Before the crew drills, scan the ground for a dark strip marking a buried power cable. Keep the rover still. How many sensors are over the strip?

## One scan, eight readings

Instead of reading just channel 3, `sensor.analog_read_all()` saves all eight values in the list `readings` (channels 0–7). Darker ground gives higher values. Sensitivity tunes the sensor. The **threshold** is the number your program compares each reading against.

## Make a decision

A comparison gives `True` or `False`. Use `>` for above, `<` for below and `==` for equal. Both `>=` and `<=` include equality.

```python
for temperature in [18, 30, 35]:
    if temperature > 30:
        print("HOT")
    else:
        print("NORMAL")
```

The loop checks one value at a time. Exactly one branch runs each time. At 30 the result is `NORMAL`. Indent both branches inside the loop and each action inside its branch.

## Your task

Keep the starter and its `Scan` line. The `*` prints all eight readings separately. Write your code below the TODO.

1. Start a counter at zero **before** the loop.
2. Loop over `readings` in order. If a value is strictly above `threshold` (800), print `LINE` and add **one** to the counter with `+= 1`. Otherwise print `FLOOR`. Exactly 800 is floor.
3. **After** the loop, print the count once as a number. Count every matching channel, even neighbours.

Try the simulator or the lab robot. Use the actual scan each time. Even zero or eight matches are possible.
