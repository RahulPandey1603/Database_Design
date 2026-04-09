Comic-Con Parking System – Real World Story

Imagine Comic-Con India is happening in a large convention center. Thousands of visitors arrive daily with different types of vehicles like bikes, cars, SUVs, and EVs.

1. Vehicle Entry
When a visitor arrives, their vehicle (identified by vehicle_number and vehicle_type) is recorded in the system.

2. Parking Structure
The venue has multiple zones (like Zone A, Zone B). Each zone has multiple levels (Level 1, Level 2), and each level contains many parking spots.

3. Spot Allocation
When the vehicle enters, the system assigns a parking spot based on:
- Vehicle type (bike, car, EV)
- Reservation type (VIP, staff, EV charging)

4. Parking Session
As soon as the vehicle is parked, a parking session starts. The system records:
- vehicle_id
- spot_id
- start_time

This represents that the vehicle is currently parked.

5. Spot Status
While the parking session is active (end_time is NULL), the spot is considered occupied.

6. Vehicle Exit
When the visitor leaves, the system updates:
- end_time of parking session
- status changes to completed

Now the spot becomes available again.

7. Payment
After exit, parking fees are calculated based on duration. A payment record is created:
- amount
- status (paid/pending)
- created_at timestamp

8. Reusability
- The same vehicle can come multiple times (multiple parking sessions).
- The same parking spot can be reused by different vehicles over time.

Flow Summary:
Vehicle → Parking Session → Spot → Level → Zone → Payment

This system ensures proper tracking of vehicles, efficient use of parking space, and accurate billing during large events like Comic-Con.

