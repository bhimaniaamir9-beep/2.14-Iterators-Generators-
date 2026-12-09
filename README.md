# 2.14-Iterators-Generators-
1. Manual Iteration with iter() and next()
iter() creates an iterator object from a list, and next() pulls one item at a time until the items run out (at which point a plain next(it) raises StopIteration; passing a default value avoids that error).

Python
top_songs = [
    "Blinding Lights",
    "Kesariya",
    "Midnight City",
    "Levitating",
    "Tum Se Hi",
]

song_iterator = iter(top_songs)

print(next(song_iterator))
print(next(song_iterator))
print(next(song_iterator))
print(next(song_iterator))
print(next(song_iterator))
# Passing a fallback prevents StopIteration after the 5th song:
print(next(song_iterator, "No more songs in queue"))
2. Numbered Zomato Order Items with enumerate()
Passing start=1 to enumerate() pairs each item with a 1-based position number so you do not have to manage a manual index counter.

Python
zomato_order = ["Paneer Tikka", "Garlic Naan", "Dal Makhani", "Gulab Jamun"]

for position, item in enumerate(zomato_order, start=1):
    print(f"{position}. {item}")
3. Pairing Cricket Teams and Scores with zip()
zip() aligns elements at matching positions across two or more iterables into tuples, stopping when the shortest iterable ends.

Python
teams = ["Mumbai Indians", "Chennai Super Kings", "Royal Challengers Bengaluru", "Gujarat Titans"]
scores = ["188/6", "192/4", "175/8", "181/5"]

for team, score in zip(teams, scores):
    print(f"{team}: {score}")
4. YouTube Playlist Generator Function (playlist_generator)
Any function containing yield returns a generator object instead of running to completion at once. Each call to next() resumes right after yield until the loop finishes.

Python
def playlist_generator(video_titles):
    for title in video_titles:
        yield title


videos = [
    "Intro to NumPy Arrays",
    "Pandas DataFrames Explained",
    "Data Cleaning with Python",
]

player = playlist_generator(videos)
print(next(player))  # Intro to NumPy Arrays
print(next(player))  # Pandas DataFrames Explained
print(next(player))  # Data Cleaning with Python
5. Discount Coupon Generator (discount_coupon_generator)
Use range(10, 51, 10) to step from 10 through 50 by 10, yielding 'SAVE10', 'SAVE20', 'SAVE30', 'SAVE40', and 'SAVE50' one at a time.

Python
def discount_coupon_generator():
    for pct in range(10, 51, 10):
        yield f"SAVE{pct}"


coupons = discount_coupon_generator()
for code in coupons:
    print(code)

1. Streaming a Large Text File with a Generator Function
Opening a file with open(...) already yields one line per iteration, and wrapping that loop in a generator function lets you strip, filter, or transform lines lazily:

Python
from pathlib import Path


def stream_log_lines(filepath, keyword=None):
    """Yield cleaned lines from a large text file without loading all lines into memory."""
    path = Path(filepath)
    with path.open("r", encoding="utf-8") as f:
        for line in f:
            cleaned = line.strip()
            if not cleaned:
                continue
            if keyword is None or keyword in cleaned:
                yield cleaned


# Example usage: only one matching line is active in the loop at a time
for entry in stream_log_lines("server_events.log", keyword="ERROR"):
    print(entry)
2. Streaming a Large CSV File with csv.DictReader and a Generator Expression
csv.DictReader reads rows lazily from the underlying file iterator. Pairing it with a generator expression lets you parse and filter rows on the fly—for instance, summing high-value Flipkart orders without storing every row in a list:

Python
import csv
from pathlib import Path


def stream_high_value_orders(filepath, min_amount=1000.0):
    """Yield order amounts above min_amount from a large CSV file."""
    path = Path(filepath)
    with path.open("r", encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)
        high_amounts = (
            float(row["amount"])
            for row in reader
            if row.get("amount") and float(row["amount"]) >= min_amount
        )
        yield from high_amounts


# Compute total without ever holding all qualifying rows in a list
total_high_orders = sum(stream_high_value_orders("flipkart_orders.csv", min_amount=1000.0))
print("Total high-value orders:", total_high_orders)
3. Why This Beats Loading a Full List First
Memory ceiling: A multi-gigabyte log or CSV file can easily cause high memory pressure or crashes if you call .readlines() or [row for row in reader] up front; streaming processes chunks steadily.

Early exit: If you search for the first matching record with next(..., None) or check a condition with any(...), execution stops immediately instead of reading the rest of the file.

Single-pass rule: A generator is exhausted after one pass—if you need to reuse the results multiple times, materialize a small subset or write the filtered output to a new file during that single pass.
