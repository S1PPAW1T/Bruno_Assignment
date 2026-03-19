# 🍜 API Testing Lab: Auntie Som’s Noodle Stall
Objective: To identify and document logic flaws in the backend API developed by "Nephew Lek" before the production launch.

# 🕵️ Bug Discoveries (Logic Flaws)

1. **Incorrect Total Price Calculation (The "Hidden Discount" Bug)**
- **Summary**: The API calculates a totalPrice that is consistently 5 THB lower than the actual cost (Price × Quantity).
- **Root Cause**: The code hardcodes a subtraction: total_price = (item["price"] * quantity) - 5. This causes Auntie Som to lose 5 THB on every single order.
- **How my test detects it**: * In Bruno Assertions, I check res.body.totalPrice against the expected mathematical value (e.g., if Price is 50 and Quantity is 1, the test expects 50).
- **The test FAILS because the API returns 95.**

2. **Lack of Inventory Validation (The "Infinite Menu" Bug)**
- **Summary**: The system allows customers to order more items than are currently in stock, leading to negative inventory.
- **Root Cause**: The code only checks if the stock is already 0 or less (if item["stock"] <= 0). It does not check if the quantity requested is greater than the available item["stock"].
- **How my test detects it**: * I send a POST request with a quantity of 99 (knowing the menu only has 1 or 2 items in stock).
- **The test expects a 400 Bad Request or an error message.**
- **The test FAILS because the API returns 200 OK and processes the impossible order.**
