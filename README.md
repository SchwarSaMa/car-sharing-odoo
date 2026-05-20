# Car Sharing Reservation Management

A specialized Odoo module designed to manage internal corporate car-sharing.

## 1. Description

This project implements a reservation system within Odoo. It extends the standard fleet management capabilities by adding a custom reservation layer. The core logic ensures that vehicles are never double-booked and that seat capacities are strictly respected, including the driver.

**Key Technical Features:**

* **Collision Detection:** Advanced domain filtering prevents overlapping time slots for the same vehicle.
* **Capacity Logic:** Real-time computation of available seats based on many-to-many passenger relationships.
* **Data Integrity:** Multi-layer Python constraints (`@api.constrains`) to prevent past-dated bookings or illogical time ranges.

## 2. Installation

To set up this module in your Odoo environment, follow these steps:

## Prerequisites
 
- **Odoo Version:** 19.0
- **Docker Desktop:** ≥ 4.67.0
- **Core Odoo Dependencies:**
  - `fleet`: Extends `fleet.vehicle` to manage car-specific data and seat synchronization.
  - `base`: Integrates with standard user management (`res.users`) for driver and passenger roles.
---
 
## Setup & Installation
 
### 1. Clone the Repository
 
Navigate to your local directory and clone the repository:
 
```bash
git clone https://github.com/SchwarSaMa/car_sharing_odoo.git
cd car_sharing_odoo
```
 
### 2. Start the Environment

Since the configuration file contains local database passwords, it is excluded from Git. Before running the containers, create your local config file by copying the template:

*   **Linux/macOS/Windows (PowerShell):**
    ```bash
    cp odoo.conf.example odoo.conf
    ```
 
Run the following command to build and start the Odoo and PostgreSQL containers in the background:
 
```bash
docker compose up --build -d
```
 
---
 
### Important: Database Creation
 
When accessing Odoo for the first time in your browser (`http://localhost:8069`):
 
1. Fill in the master password and database details.
2. **Crucial:** Ensure you check the **"Include demo data"** box. This automatically populates the Fleet app with sample vehicles and bookings for testing.
---
 
## 3. Module Activation
 
1. Log in to your new Odoo instance as **Administrator**.
2. Activate **Developer Mode** *(Settings → Activate the developer mode)*.
3. Navigate to the **Apps** dashboard and click **"Update Apps List"** in the top menu.
4. Search for `"Car Sharing Reservation"` and click **Activate**.

## 4. Usage

Once installed, navigate to the **Car Sharing** menu. There you'll see the following reservation overview:
![Reservation Overview](./static/usage/reservation_overview.png)

* **Create a Reservation:** Select a vehicle, driver, and desired timeframe.
![Reservation View](./static/usage/reservation_view.png)
* **Validation:** If you select a timeframe that overlaps with an existing booking for the same car, the system will trigger a `ValidationError`.
* **Passenger Management:** Add passengers via the `Passenger` field. The system will automatically update the `Available Seats` field.
* **Safety Checks:** The system will block any attempt to save a reservation where the driver is also listed as a passenger or if the total headcount exceeds the vehicle's capacity.

## 5. Future Roadmap (Contributing)

While this is a portfolio project, the following features could be implemented:

* **Car Availability:** Dynamic filtering of available vehicles based on selected dates.
* **Access Rights:** Restrictions to prevent passengers from modifying other participants.
* **Trip Change Requests:** Voting system for passengers to propose and approve new departure times.
* **Driver Replacement:** License verification to identify eligible backup drivers for emergencies.
* **Calendar Integration:** Automatic synchronization of trips with passenger calendars.
* **Smart Notifications:** Automated email reminders and scheduled trip updates.

## 6. License

This project is licensed under the **LGPL-2.1 licence** - see the `LICENSE` file for details.