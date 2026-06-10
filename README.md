# Data Structures & Systems Design — SE Intern Assessment

---

## Problem 1: LRU Cache Implementation

### Approach & Logic

The key constraint is O(1) for both `get` and `put`. To achieve this I use two data structures together:

- A **hash map** (`dict`) maps each key directly to its node in memory, giving O(1) lookup by key.
- A **doubly linked list** maintains the usage order. The head side holds the most recently used item; the tail side holds the least recently used. Because every node holds pointers to both its neighbours, we can remove it from anywhere in the list and reinsert it at the front in O(1) — no traversal needed.

Neither structure alone is enough. A plain hash map has no concept of order. A plain linked list has O(1) insert/remove but O(n) lookup. Together they cover both needs.

I use two **sentinel (dummy) nodes** for the head and tail. This eliminates the edge-case checks you'd need when inserting into or removing from an empty list — every real node always has a valid `prev` and `next`.

```python
class Node:
    def __init__(self, key=0, value=0):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None


class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> Node

        # Sentinel nodes — never hold real data
        self.head = Node()  # most-recently-used side
        self.tail = Node()  # least-recently-used side

        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        """Detach a node from wherever it currently sits in the list."""
        prev_node = node.prev
        next_node = node.next

        prev_node.next = next_node
        next_node.prev = prev_node

    def _insert_at_front(self, node):
        """Place a node immediately after the head sentinel (= most recently used)."""
        node.next = self.head.next
        node.prev = self.head

        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1

        node = self.cache[key]

        # Accessing a key makes it the most recently used
        self._remove(node)
        self._insert_at_front(node)

        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            # Update existing key and move it to front
            node = self.cache[key]
            node.value = value

            self._remove(node)
            self._insert_at_front(node)
            return

        if len(self.cache) >= self.capacity:
            # The node just before the tail sentinel is the least recently used
            lru = self.tail.prev

            self._remove(lru)
            del self.cache[lru.key]  # remove from hash map too

        new_node = Node(key, value)
        self.cache[key] = new_node
        self._insert_at_front(new_node)
```

---

## Problem 2: Event Scheduler

### Approach & Logic

**`can_attend_all`**

Sort events by start time. Then walk through them in order: if any event starts *before* the previous one has ended, there's a conflict. Since adjacent events (end == start) are not considered overlaps, the conflict condition is strictly `curr_start < prev_end`.

**`min_rooms_required`**

Sort events by start time and use a **min-heap** that tracks the end times of currently running meetings. For each new event:

1. If the earliest-ending meeting (heap top) finishes at or before our start time, that room is free — pop it.
2. Push our end time onto the heap (either into the freed slot or as a brand-new room).

At the end, the heap size equals the number of rooms still occupied at peak load, which is the minimum required. The heap efficiently answers "is any room free right now?" in O(log n) without scanning all rooms.

```python
import heapq


def can_attend_all(events):
    if not events:
        return True

    events.sort(key=lambda x: x[0])

    for i in range(1, len(events)):
        prev_end = events[i - 1][1]
        curr_start = events[i][0]

        if curr_start < prev_end:
            return False

    return True


def min_rooms_required(events):
    if not events:
        return 0

    events.sort(key=lambda x: x[0])

    min_heap = []  # stores end times of active meetings

    for start, end in events:
        if min_heap and min_heap[0] <= start:
            heapq.heappop(min_heap)  # reuse a room that just freed up

        heapq.heappush(min_heap, end)

    return len(min_heap)
```

---

## Final Discussion & Analysis

### 1. Time & Space Complexity

#### Problem 1 — LRU Cache

| Operation | Time | Space |
|---|---|---|
| `get(key)` | O(1) | O(1) extra |
| `put(key, value)` | O(1) | O(1) extra |
| `_remove(node)` | O(1) | O(1) |
| `_insert_at_front(node)` | O(1) | O(1) |
| Overall storage | — | O(capacity) |

The hash map and linked list together hold at most `capacity` nodes, so total space is O(capacity).

#### Problem 2 — Event Scheduler

| Function | Time | Space |
|---|---|---|
| `can_attend_all(events)` | O(n log n) — dominated by sort | O(1) extra after sort (in-place) |
| `min_rooms_required(events)` | O(n log n) — sort + n heap operations each O(log n) | O(n) for the heap in the worst case |

---

### 2. Trade-offs: HashMap + Doubly Linked List for LRU Cache

A plain hash map gives O(1) lookup but has no ordering — you can't tell which key was accessed longest ago without scanning all entries.

A plain linked list preserves insertion/access order and allows O(1) node removal *if you already have a pointer to the node*, but finding a node by key takes O(n).

Combining them gives the best of both:

- The **hash map** stores `key → node pointer`, so any node can be found in O(1).
- The **doubly linked list** maintains recency order. With a direct pointer to a node, removing it and reinserting it at the front requires only a fixed number of pointer rewrites — O(1), regardless of list length.

The doubly linked (not singly linked) list is essential because removal requires updating the predecessor node's `next` pointer. With a singly linked list you'd have to walk from the head to find the predecessor, making removal O(n).

The trade-off is memory overhead: each node stores two extra pointers (`prev`, `next`) and the hash map holds a reference to every node. For a cache of size n, you pay O(n) extra memory — acceptable in practice given that caches are bounded by design.

---

### 3. Future-Proofing: Assigning Specific Room Names

Currently `min_rooms_required` tracks only end times. To assign named rooms, the heap needs to carry the room identity alongside the end time.

The idea: maintain a pool of available room names. When a room frees up, return its name to the pool. When a new event needs a room, pull a name from the pool; if the pool is empty, create a new room.

```python
import heapq

def assign_rooms(events):
    """
    Returns a list of (event, room_name) tuples.
    """
    if not events:
        return []

    # Sort events by start time, keeping original index for output
    indexed = sorted(enumerate(events), key=lambda x: x[1][0])

    # Min-heap entries: (end_time, room_name)
    active = []
    # Pool of room names that are currently free
    available_rooms = []
    next_room_id = 0
    assignments = {}  # event_index -> room_name

    for orig_idx, (start, end) in indexed:
        if active and active[0][0] <= start:
            # A room has freed up — reclaim its name
            _, freed_room = heapq.heappop(active)
            available_rooms.append(freed_room)

        if available_rooms:
            room = available_rooms.pop()
        else:
            # Allocate a new room
            room = f"Room {chr(65 + next_room_id)}"  # "Room A", "Room B", ...
            next_room_id += 1

        heapq.heappush(active, (end, room))
        assignments[orig_idx] = room

    result = [(events[i], assignments[i]) for i in range(len(events))]
    return result
```

This keeps the O(n log n) time complexity. The only additions are an O(n) space pool for available names and the assignments dictionary.

---

### 4. Concurrency: Making LRU Cache Thread-Safe

The current implementation is not thread-safe. Two threads calling `put` simultaneously could both find the cache at capacity, both decide to evict the same LRU node, and corrupt the linked list.

The straightforward fix is a **reentrant lock** (`threading.RLock`) wrapping every public method:

```python
import threading

class ThreadSafeLRUCache:
    def __init__(self, capacity: int):
        self._cache = LRUCache(capacity)  # inner cache unchanged
        self._lock = threading.RLock()

    def get(self, key: int) -> int:
        with self._lock:
            return self._cache.get(key)

    def put(self, key: int, value: int) -> None:
        with self._lock:
            return self._cache.put(key, value)
```

`RLock` (reentrant lock) rather than `Lock` is used because it allows the same thread to acquire the lock multiple times without deadlocking — useful if `get` and `put` ever call shared internal helpers in a more complex version.

**Trade-offs of this approach:**

- **Pro:** Simple, correct, zero risk of data races.
- **Con:** Coarse-grained — only one thread can read or write at any moment, even if two threads are reading different keys that would be safe to do concurrently.

For higher read concurrency, a `threading.RWLock` (reader-writer lock) would allow multiple simultaneous readers and only serialise writes. Python's standard library doesn't include one, but `rwlock` packages on PyPI provide this. The complexity cost is higher, but it's worthwhile in read-heavy caches.

For extremely high throughput, a **sharded cache** (split into N independent sub-caches, each with its own lock, keyed by `hash(key) % N`) reduces contention by roughly a factor of N.
