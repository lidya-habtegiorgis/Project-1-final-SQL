# Project-1-final-SQL

Capstone Project — DVD Rental Database

Section 1: DDL and DML (Scenario-Based) Scenario 1: A new customer walks into the store to rent a movie. You need to capture all the necessary information.
1. Write the DDL to create a new temporary table called new_customer with appropriate fields (first_name, last_name, email, address_id, active, etc.).
2. Insert a record for the new customer into the new_customer table.
3. Insert the customer into the main customer table based on the record in new_customer. Simulate a new rental: Insert a new record into the rental table for this customer, including rental date, inventory_id (assume it's available), and staff_id.

Insert a corresponding payment record into the payment table for this rental, recording the amount and payment date.
Scenario 2: A new film is released and needs to be added to the system.

Create a temporary table new_film with fields such as title, description, release_year, language_id, rental_duration, rental_rate, length, replacement_cost, and rating. Insert a record for the new film into new_film table. Insert the new film into the main film table using the data from new_film. Add inventory: Insert 3 available copies of this new film into the inventory table.
