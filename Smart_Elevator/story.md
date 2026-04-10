Smart Elevator System – Real Life Story & ER Design Explanation

Imagine a large corporate tower in Mumbai managed by LiftGrid Systems. The building has 30 floors and 6 elevators.

1. Building and Floors
The tower is registered in the system as a Building. Inside it, there are multiple Floors (1 to 30). Each floor belongs to this building.

2. Elevators in the Building
There are multiple elevators installed in the building. Each elevator is assigned to the building and has a unique number.

3. Elevator-Floor Relationship
Not every elevator serves all floors. For example:
- Elevator 1 serves floors 1–15
- Elevator 2 serves floors 1–30

To manage this, the system stores mappings in a separate table where each row connects an elevator with a floor. This ensures flexibility and avoids duplication.

4. Request Generation (User Action)
A person on Floor 10 presses the "Up" button.
This creates a Request:
- floor_id = 10
- direction = up
- status = pending

5. Assignment (System Decision)
The system analyzes all elevators and assigns the best one.
Suppose Elevator 2 is assigned.

An Assignment record is created:
- request_id → R1
- elevator_id → 2

6. Ride Execution
The elevator moves to Floor 10, picks up the passenger, and goes to Floor 20.

This creates a Ride record:
- start_floor = 10
- end_floor = 20
- start_time and end_time recorded

7. Elevator Status Tracking
At different times, elevators change states:
- idle (waiting)
- moving (serving a ride)
- maintenance (temporarily unavailable)

Each change is stored in elevator_status so history is preserved and can be analyzed later.

8. Maintenance Scenario
If Elevator 3 breaks down:
- A maintenance record is created
- status = open
- start_time recorded

Once fixed:
- end_time updated
- status = closed

This ensures full maintenance history is preserved.

9. System Flow Summary

User presses button
→ Request created
→ Assignment decides elevator
→ Ride executes movement
→ Status updates tracked
→ Maintenance logged separately

10. Key Learning

- Building contains Floors and Elevators
- Elevator and Floor have many-to-many relationship
- Request represents user action
- Assignment represents system decision
- Ride represents execution
- Status and Maintenance are tracked separately

This system ensures efficient elevator management, proper tracking, and scalability across multiple buildings.

