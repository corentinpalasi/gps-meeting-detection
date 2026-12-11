# Finding covert meetings in GPS traces

Hackathon challenge, December 2026. The notebook is my own work; comments are in French.

## Problem
Ad-tech SDKs leak phone GPS positions. The challenge gave one month of these traces for a synthetic population in Paris:
**135 million rows**: 6,250 phones, one position every 2 minutes, for 30 days.
Two people (A and B) meet secretly. The meetings always happen at the same place, that place is "neutral"
(far from their usual places), and the day, time and length change every time.
**Goal: find when and where they meet.**

## Approach
1. Load the positions into a numpy array `pos[day, slot, phone, (x, y)]` (Lambert-93, metres).
2. Pick out A and B and compute their distance at every 2-minute slot of the month (`np.hypot`).
3. Flag the slots where they are close and group them by day: each group is one meeting (start, end, length).
4. Check that every meeting happens at the same spot, and convert it to GPS (pyproj, EPSG:2154 to EPSG:4326).
5. Check the place is neutral: estimate each person's home from night-time positions and measure the distance.

![Distance between A and B, day by slot: dark bands are meetings](images/meetings_heatmap.png)

## Result
- **7 meetings** found over 30 days, between 11:45 and 16:30, lasting from about 30 minutes to 2 hours.
- The daily mean positions of all 7 meetings sit within about 20 m of each other: always the same place.
- That place is 2.3 km from A's estimated home and 5.0 km from B's: a neutral spot, as expected.

## Stack
Python, numpy, pandas, matplotlib, pyproj.

## Not included
The dataset and the data loader (`load_dataset`, an OpenGL viewer and its parallel parquet reader) were provided
by the challenge organisers and are not published here. The phone numbers are masked, so the notebook is meant to be read, not re-run.

Known issue: in step 2 the two ranks are swapped (see the comment in the cell). Distances are not affected,
only the A/B labels of the later plots.
