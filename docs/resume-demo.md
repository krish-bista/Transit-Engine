# Thunder Bay Transit demo walkthrough

The TransitEngine project combines a C++ route planner, a Python API and a Kotlin Android client for Thunder Bay transit.

[Open the interactive Thunder Bay Transit app](https://tbaybushop.onrender.com/)

![Thunder Bay Transit showing the directions form and color-coded bus route markers on the map](./transit-demo-preview.webp)

The screenshot shows the **Directions** view with active bus markers. It captures a previous session.

1. In **Directions**, choose an origin and destination stop. Use **Leave Now** or set a departure time, then select **Find Best Routes**.
2. Compare the itineraries by arrival time and transfers.
3. Switch to **Live Buses** to inspect vehicle positions when the live transit feed is available.

The route planner uses the round-based RAPTOR algorithm. The Python API serves itineraries, and Redis distributes real-time updates to the application.

This preview is available while the live app is offline. The full app runs on Render's free plan and may take about a minute to wake after inactivity.

[Project source and setup](../README.md)
