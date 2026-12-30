---
walkthrough: sample-weights
---
# Supply Run

Three outposts are waiting for power cells. Your rover has a list of distances, one for each leg of the trip. Visit the outposts in order and report how many centimetres the rover travelled in total.

## One list, three distances

A Python list keeps several values in order. Square brackets surround the list and commas separate its values. Here is a practice route.

```python
route = [10, 20, 15]

for distance in route:
    print(distance)
```

With `range(3)`, the loop variable takes the values 0, 1 and 2. With `for distance in route`, it takes the actual distances. This example prints 10, then 20, then 15 on separate lines. Each pass through the loop is called an **iteration**.

## How a running total works

Imagine the rover collects three rock samples. Each time it picks one up, the load gets heavier. How can the program remember the weight already on board?

```python
weights = [2, 5, 3]
total = 0

for weight in weights:
    total += weight

print(total)
```

The variable `total` is an **accumulator**. It starts at zero before the loop. Each time through the loop, `total += weight` means `total = total + weight`. Python adds the new weight to the previous total and stores the result.

The first sample brings the load to 2 kg. The second brings it to 7 kg and the third to 10 kg. The final `print(total)` lines up with `for`, so it runs only once, after all three samples are on board.

## Your task

Return to the starter in the editor. The lab supplies the distances in centimetres through `ROUTE_CM`. They can change between runs. Keep `route = ROUTE_CM` and the line that prints the number of waypoints. The practice numbers above are only examples.

Replace `pass` under the TODO inside `try`. Keep the setup and the `finally` block, which stops the rover.

1. Start a running total at zero.
2. For each distance in the route, drive that leg using `robot.move_forward_distance(distance)` and add its length to your total.
3. After **every** leg, including the last, call `robot.turn_right()` and then `time.sleep(1)` to wait one second.
4. After the loop, still inside `try`, print the total once as a single number without units.

## Check your program

Choose **Check in simulator** to run on the virtual course or **Verify on robot** to use the physical lab. Passing either check completes this activity. Both supply the route automatically. Use the same code in both.

Watch the rover for three deliveries and three turns. In Output, look for the waypoints message followed by one distance total. If you see a separate total for each leg, check the indentation of your final print.
