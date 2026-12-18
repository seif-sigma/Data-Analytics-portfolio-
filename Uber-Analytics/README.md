# Uber Rides Analytics

## Project Overview
This project explores a ride-booking dataset containing 150,000 records from 2025. The goal is to prepare the data for analysis and build a Power BI dashboard that explains booking performance, revenue, cancellations, vehicle usage, ratings, and location patterns.

## Dataset
The available cleaned workbook contains three sheets:
- `Sheet1`: 150,000 booking records and 19 columns.
- `Veh_IMG`: vehicle types and image references.
- `Sheet3`: supporting sheet included in the workbook.

### Main fields
Date, Time, Booking ID, Booking Status, Customer ID, Vehicle Type, Pickup Location, Drop Location, cancellation and incomplete-ride reasons, Booking Value, Ride Distance, Driver Ratings, Customer Rating, and Payment Method.

## Planned Analysis
- Total bookings and completed bookings.
- Lost bookings and booking-status breakdown.
- Revenue and ride-distance analysis.
- Booking and revenue trends by month and quarter.
- Revenue and bookings by vehicle type.
- Top pickup and drop-off locations.
- Driver and customer ratings.
- Customer and driver cancellation reasons.

## Data Preparation Notes
- The workbook currently available for this portfolio is a cleaned data output, not the original Power Query project.
- The original Power Query steps and M queries have not yet been recovered.
- Repeated Booking IDs need investigation before any duplicate rows are removed.
- Zero values in revenue, distance, and ratings appear in non-completed rides; they should be interpreted using booking status rather than removed blindly.
- The value `0` is used in reason fields to represent not applicable.

## Tools
- Microsoft Excel
- Power Query (workflow review/reconstruction in progress)
- Power BI (dashboard work planned)

## Project Status
Data review and preparation. Dashboard development and validation are still in progress.

## Important Note
This repository documents the project and its analysis plan. The original source workbook, original Power Query definitions, and Power BI `.pbix` file are not included at this stage.
