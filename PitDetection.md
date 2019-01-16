Ben's algorithm for pit detection:

```
# pre state
points = {ID : PointObject for IDs in all points } (const)
pits = []
waterways = []
neighbors = { ID:[list_of_neighbors] for IDs in all points }  (const)
visited = sorted_list( [outletID, ] + neighbors[outletID] )  # sorted by outlet ID
elev = sorted_list(ID for ID in IDs)  # sorted by elevation!  highest first

... algorithm ...

# post state
...

# post-conditions
...


... algorithm 2 ... what to do with pits? ...


# post state

# post conditions


```
