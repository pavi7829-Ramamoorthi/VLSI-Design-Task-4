# Task 4 – Document Timing and Results

## VLSI Design Internship

### Objective
To design and simulate a digital controller using Verilog HDL and document its timing assumptions, simulation results, and waveform verification.

### Tools Used
- EDA Playground
- Icarus Verilog
- EPWave
- Verilog HDL

### Project Files
- `design.sv` – Digital controller design.
- `testbench.sv` – Testbench for simulation and validation.
- `practice-data.csv` – Supplied practice input data.
- `data-dictionary.csv` – Input signal descriptions.
- `validation-template.csv` – Validation test cases.
- `waveform.png` – Simulation waveform evidence.
- `Task_4_Verilog_Code.pdf` – Verilog source code documentation.

### Design Logic

Boolean Expression:

`Y = (~reset) & enable & input_a & input_b`

### Simulation
The digital controller was simulated using Icarus Verilog in EDA Playground. EPWave was used to observe the input signals, expected output, actual output, and validation counters.

### Expected Results
- Total test cases: 16
- Expected PASS: 16
- Expected FAIL: 0

### Conclusion
The digital controller was implemented and simulated using Verilog HDL. The waveform and simulation results demonstrate the functional behavior of the design under the documented test conditions.
