# Revature_week5day1_codesmell

Smell Hunt: RentalApp.java

Class reviewed: RentalApp, about 190 lines. It's an extended version of my original rental app, with a menu loop, search, remove, and summary features added.

Prompt used: "List the top 5 code smells in this class, ranked by impact. Do not rewrite yet."

AI's ranked list

One class does everything (input, logic, printing, and shared static state)
Duplicated code (the empty-list check and the find-then-"not found" logic)
Magic numbers (vehicle types 1 and 2, menu cases, and minimum values)
double used for money
Repeated calculateRent() calls in a loop

Top smell 1: One class does everything

Evidence: main handles the menu, addVehicle mixes prompts, validation, object creation, and printing, and sc and vehicles are static fields shared by every method.
Do I agree? Partly. It's true that input, logic, and output are tangled together, and I couldn't reuse the rent calculations without the Scanner. But for a roughly 190-line console app, splitting into several classes would add more structure than the program needs.
What I'd change: Keep the single file for now, but move the vehicle list and its operations (add, find, remove, total) into a separate VehicleManager class if the app grows.

Top smell 2: Duplicated code

Evidence: The check if (vehicles.isEmpty()) with the "No vehicles have been added yet" message appears in viewAll, searchVehicle, showHighestRent, and removeVehicle. searchVehicle and removeVehicle also repeat the find-and-report-not-found pattern.
Do I agree? Yes. It's the same logic copied four times, so a wording change has to be made in four places, and one missed copy would make the messages inconsistent.
What I'd change: Add a helper like hasVehicles() that prints the message and returns false, and call it at the top of each method.

Conclusion: The AI's ranking is reasonable. I'd move duplicated code to number one, since it's the cheapest to fix and the most clearly a problem, and treat the single-class issue as lower priority at this size.
