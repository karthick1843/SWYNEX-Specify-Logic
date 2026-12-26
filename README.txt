# SWYNEX – Task 1: Specify Logic

## Project
Simulated digital controller using the supplied synthetic practice data.

## Logic
Y = NOT(reset) AND enable AND input_a AND input_b

## Input fields
- case_id: synthetic test identifier
- reset: active-HIGH reset input (0 or 1)
- enable: enable input (0 or 1)
- input_a, input_b: binary data inputs (0 or 1)
- expected_output: supplied expected result

## Assumptions
- reset is active HIGH and has priority over enable and data inputs.
- The combinational truth-table output is 1 only when reset=0, enable=1, input_a=1 and input_b=1.
- For a sequential implementation, assume a rising-edge synchronous clock and output update on the rising edge. The supplied CSV does not contain a clock field, so this is a documented design assumption, not a measured property.
- Inputs must be binary (0 or 1). Missing or out-of-range inputs are rejected; they are not silently converted.

## Workflow
1. Preserve the supplied practice-data.csv as the original input.
2. Apply the logic to create working-output.csv.
3. Compare observed_output with expected_output.
4. Run the three validation checks in validation-results.csv.
5. Keep original input, output, validation results and this README together.

## Validation summary
- T01 normal input: expected 1, observed 1 — PASS.
- T02 missing input_a: rejected as missing — PASS.
- T03 input_a=2: rejected as outside binary range — PASS.

## Limitations
- This is a simulated logic specification, not a physical hardware implementation.
- The practice data has no clock signal; clock behaviour is therefore an assumption.
- The three validation cases demonstrate the documented rules; they do not replace hardware timing or HDL simulation.
