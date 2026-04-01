# 💇 Salon Appointment Scheduler

## 📌 Overview

This project is part of the **freeCodeCamp Relational Database Certification**. The objective was to build an interactive Bash script that functions as an appointment scheduler for a salon. The script interacts with a PostgreSQL database to manage services, customers, and appointments, handling user input and data validation dynamically.

## Database Structure

The database, named `salon`, is designed to normalize data into three main tables:

1.  **services:** Stores the list of services offered (e.g., cut, color, perm).
2.  **customers:** Stores customer information, uniquely identified by their phone number.
3.  **appointments:** Links customers to services at specific times.

## Entity Relationships

The schema follows a relational model where appointments bridge customers and services:

*   An **Appointment** belongs to one **Customer** (`appointments.customer_id` references `customers.customer_id`).
*   An **Appointment** corresponds to one **Service** (`appointments.service_id` references `services.service_id`).

## Design Decisions & Constraints

### Data Types

To ensure data integrity and efficient storage:

*   **SERIAL:** Used for primary keys (`customer_id`, `service_id`, `appointment_id`) for automatic incrementation.
*   **VARCHAR:** Used for text data. Specifically, `phone` in the customers table uses `VARCHAR` to accommodate formatting, and `time` in appointments is stored as `VARCHAR` to allow flexible input formats (e.g., "10:30", "11am").

### Keys and Constraints

*   **Primary Keys:** Unique identifiers for all tables.
*   **Foreign Keys:** `appointments` table links to both `customers` and `services` to enforce valid relationships.
*   **Unique Constraint:** The `phone` column in the `customers` table is `UNIQUE` to prevent duplicate customer records.
*   **NOT NULL:** Applied to critical columns to ensure no incomplete data is stored.

## Script Functionality

The `salon.sh` script handles the entire user flow:

1.  **Service Selection:** Displays a numbered list of services. It loops until a valid service ID is selected.
2.  **Customer Verification:** Prompts for a phone number. If the customer exists, it retrieves their name; if not, it asks for their name and saves the new customer to the database.
3.  **Booking:** Prompts for an appointment time and inserts the record into the `appointments` table.
4.  **Confirmation:** Outputs a confirmation message with the service name, time, and customer name.

## Usage Instructions

### Prerequisites

*   PostgreSQL installed.
*   Bash terminal access.

### Installation

1.  **Create the Database:**
    Connect to PostgreSQL and create the database and tables.

    ```bash
    psql --username=freecodecamp --dbname=postgres
    ```
    ```sql
    CREATE DATABASE salon;
    \c salon
    -- Run creation scripts or import dump
    ```

2.  **Run the Script:**
    Ensure the script has executable permissions.
    ```bash
    chmod +x salon.sh
    ./salon.sh
    ```

## Example Interaction

Here is an example of the script output when scheduling an appointment for a new customer:

```text
~~~~~ MY SALON ~~~~~

Welcome to My Salon, how can I help you?

1) cut
2) color
3) perm
1

What's your phone number?
555-555-5555

I don't have a record for that phone number, what's your name?
Fabio

What time would you like your cut, Fabio?
10:30

I have put you down for a cut at 10:30, Fabio.
```

## 👨‍💻 Author
**Jurgen Kings (Jorge Reyes)**  
🌐 [jurgenkings.com](https://jurgenkings.com)  
📧 jorgereyes@jurgenkings.com  

Project developed as part of the Relational Database Curriculum.