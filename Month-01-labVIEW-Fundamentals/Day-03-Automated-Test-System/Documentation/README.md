Day 03 – Automated Test System | Multi-Point Test Evaluation

1. Problem Statement

Develop a LabVIEW-based automated test system that simulates testing five test points (TP1–TP5). The system must generate measurement values, evaluate each test point against an acceptable range, identify individual test-point PASS/FAIL results, count passed and failed test points, and determine the overall Device Under Test (DUT) result.

2. Proposed Solution

A simulated automated test system was implemented in LabVIEW using array-based measurement processing.

Five random measurement values are generated and collected into a numeric array. A second For Loop processes each measurement individually. The values are evaluated against the specified range using comparison functions and Boolean logic.

Individual test-point results are generated as strings and collected into a status array. The system separately accumulates the number of passed and failed test points and evaluates the overall DUT result.

3. Front Panel Implementation

The Front Panel provides a visual summary of the test execution and its results.

Indicators implemented

- PASS COUNT – Displays the number of test points that passed.
- FAIL COUNT – Displays the number of test points that failed.
- OVERALL DUT RESULT – Displays the final DUT PASS or DUT FAIL result.
- TOTAL – Displays the total number of test points evaluated.
- TP VALUES – Displays the generated measurement values in an array.
- TP STATUS – Displays the individual status of each test point.

Front Panel Screenshot

The Front Panel displays all five measurement values, individual test-point results, pass/fail counts, total test points, and the overall DUT result.

4. Block Diagram Implementation

4.1 Test Point Value Generation

- A For Loop is configured to execute five iterations.
- Random Number generation is used to generate simulated values.
- The generated random values are scaled using a multiplication function.
- The measurements are collected into a numeric array using auto-indexing.

4.2 Measurement Array Processing

- A second For Loop processes the generated measurement array.
- Each measurement is evaluated individually during each iteration.
- The loop index is used to identify the corresponding test point.

4.3 Measurement Range Evaluation

- Comparison functions are used to check whether each measurement is within the acceptable range.
- Boolean logic combines the comparison results.
- A Case Structure selects the corresponding PASS or FAIL string.
- Individual test-point status messages are generated.

4.4 Test Point Status Array

- The individual test-point status strings are collected into an array.
- The resulting array displays the status of TP1 through TP5.

4.5 Pass and Fail Count Calculation

- Shift Registers are used to maintain counter values across For Loop iterations.
- The counters accumulate the number of passing and failing test points separately.
- The final pass and fail counts are displayed on the Front Panel.

4.6 Total Test Point Calculation

- The pass and fail counts are combined to calculate the total number of test points evaluated.
- The total is displayed on the Front Panel.

4.7 Overall DUT Result Evaluation

- The pass and fail counts are evaluated using comparison and Boolean logic.
- If all five test points pass, the overall result is DUT PASS.
- If any test point fails, the overall result is DUT FAIL.
- A Select function is used to display the final result.

5. Test Specifications

Parameter| Specification
Number of test points| 5
Measurement source| Random number simulation
Measurement scaling| Multiplication function
Acceptable measurement range| 9 to 10
Individual result| PASS / FAIL
Pass counter| Counts passed test points
Fail counter| Counts failed test points
Total| Pass Count + Fail Count
Overall DUT result| DUT PASS / DUT FAIL

6. Test Execution Flow

1. Generate five simulated test-point measurements.
2. Collect the measurements into the TP VALUES array.
3. Process the measurement array using a For Loop.
4. Compare each measurement with the acceptable limits.
5. Generate individual PASS/FAIL status strings.
6. Collect the individual statuses into the TP STATUS array.
7. Accumulate the pass count and fail count.
8. Calculate the total number of test points.
9. Evaluate the overall DUT result.
10. Display all test results on the Front Panel.

7. LabVIEW Concepts Practiced

- For Loops
- Random Number Generation
- Numeric Scaling using Multiplication
- Numeric Arrays
- Array Auto-Indexing
- Array Processing
- Loop Indexing
- Comparison Functions
- Boolean Logic
- Case Structure
- String Constants
- String Selection
- String Array Generation
- Shift Registers
- Counter Accumulation
- Conditional Result Evaluation
- PASS/FAIL Test Logic
- Overall DUT Evaluation

8. Project Screenshots

Front Panel

The Front Panel includes measurement values, individual TP statuses, pass/fail counters, total test count, and the overall DUT result.

Block Diagram

The Block Diagram demonstrates simulated measurement generation, array collection, array processing, range checking, conditional status generation, counter accumulation, and overall DUT result evaluation.

Screenshots are available in the project screenshot folder.

9. Project Outcome

This project demonstrates the implementation of a basic multi-point automated test system in LabVIEW. It extends the previous projects by introducing array-based data processing, individual test-point evaluation, result collection, counter accumulation, and overall test result determination.

The project represents a foundational simulation of an automated electronics test station and provides a base for future improvements such as hardware-based measurements, configurable limits, data logging, and test reporting.

---

LabVIEW Learning Journey – Day 03
Project: Automated Test System – Multi-Point Test Evaluation