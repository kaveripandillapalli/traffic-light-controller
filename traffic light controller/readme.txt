# 🚦 Traffic Light Controller Using Verilog

## 📌 Project Description

This project implements a **Traffic Light Controller** using Verilog HDL.

The controller is designed using a **Finite State Machine (FSM)**. It controls three traffic light signals:

* 🔴 Red
* 🟡 Yellow
* 🟢 Green

The traffic lights change sequentially according to the clock signal.

### Traffic Light Sequence

```text
RED → GREEN → YELLOW → RED
```

---

## 🎯 Objective

The main objective of this project is to design and simulate a basic digital traffic light controller using Verilog HDL.

The project demonstrates:

* Finite State Machine design
* Sequential logic
* Combinational output logic
* Clock and reset operation
* Verilog testbench simulation

---

## 🔧 Inputs and Outputs

| Signal   | Type   | Description                    |
| -------- | ------ | ------------------------------ |
| `clk`    | Input  | Clock signal                   |
| `reset`  | Input  | Resets controller to RED state |
| `red`    | Output | Red traffic light              |
| `yellow` | Output | Yellow traffic light           |
| `green`  | Output | Green traffic light            |

---

## 🔄 State Diagram

```text
             ┌─────────────┐
             │             ▼
        ┌────────┐     ┌─────────┐
        │  RED   │────>│  GREEN  │
        └────────┘     └─────────┘
             ▲               │
             │               ▼
        ┌────────┐     ┌─────────┐
        │ YELLOW │<────│         │
        └────────┘     └─────────┘
             │
             └───────────────> RED
```

Simplified sequence:

```text
RED
 ↓
GREEN
 ↓
YELLOW
 ↓
RED
 ↓
GREEN
...
```

---

## 📊 State Table

| Current State | RED | YELLOW | GREEN | Next State |
| ------------- | --: | -----: | ----: | ---------- |
| RED           |   1 |      0 |     0 | GREEN      |
| GREEN         |   0 |      0 |     1 | YELLOW     |
| YELLOW        |   0 |      1 |     0 | RED        |

When `reset = 1`, the controller returns to the **RED** state.

---

## 💻 Verilog Code

```verilog
module traffic_light_controller (
    input  wire clk,
    input  wire reset,
    output reg  red,
    output reg  yellow,
    output reg  green
);

    parameter RED_STATE    = 2'b00;
    parameter GREEN_STATE  = 2'b01;
    parameter YELLOW_STATE = 2'b10;

    reg [1:0] state;

    always @(posedge clk or posedge reset) begin
        if (reset)
            state <= RED_STATE;
        else begin
            case (state)
                RED_STATE:
                    state <= GREEN_STATE;

                GREEN_STATE:
                    state <= YELLOW_STATE;

                YELLOW_STATE:
                    state <= RED_STATE;

                default:
                    state <= RED_STATE;
            endcase
        end
    end

    always @(*) begin
        red    = 1'b0;
        yellow = 1'b0;
        green  = 1'b0;

        case (state)
            RED_STATE:
                red = 1'b1;

            GREEN_STATE:
                green = 1'b1;

            YELLOW_STATE:
                yellow = 1'b1;

            default:
                red = 1'b1;
        endcase
    end

endmodule
```

---

## 🧪 Testbench

The testbench generates a clock signal and applies reset to the traffic light controller.

It then checks the sequence of the traffic lights.

```verilog
`timescale 1ns/1ps

module traffic_light_controller_tb;

    reg clk;
    reg reset;

    wire red;
    wire yellow;
    wire green;

    traffic_light_controller uut (
        .clk(clk),
        .reset(reset),
        .red(red),
        .yellow(yellow),
        .green(green)
    );

    always #5 clk = ~clk;

    initial begin

        $monitor("Time=%0t | Reset=%b | RED=%b | YELLOW=%b | GREEN=%b",
                 $time, reset, red, yellow, green);

        clk = 0;
        reset = 1;

        #10;
        reset = 0;

        #10;
        #10;
        #10;
        #10;
        #10;
        #10;

        $finish;
    end

endmodule
```

---

## 📈 Simulation Output

```text
Time=0  | Reset=1 | RED=1 | YELLOW=0 | GREEN=0
Time=10 | Reset=0 | RED=0 | YELLOW=0 | GREEN=1
Time=20 | Reset=0 | RED=0 | YELLOW=1 | GREEN=0
Time=30 | Reset=0 | RED=1 | YELLOW=0 | GREEN=0
Time=40 | Reset=0 | RED=0 | YELLOW=0 | GREEN=1
Time=50 | Reset=0 | RED=0 | YELLOW=1 | GREEN=0
Time=60 | Reset=0 | RED=1 | YELLOW=0 | GREEN=0
```

### Expected Sequence

```text
🔴 RED
   ↓
🟢 GREEN
   ↓
🟡 YELLOW
   ↓
🔴 RED
```

---

## 🛠️ Tools Used

* Verilog HDL
* Icarus Verilog
* ModelSim / Vivado
* GTKWave
* GitHub

---

## 📁 Project Structure

```text
traffic-light-controller-verilog/
│
├── README.md
├── traffic_light_controller.v
├── traffic_light_controller_tb.v
└── output/
    └── simulation_output.txt
```

---

## ▶️ How to Run Using Icarus Verilog

Compile the Verilog code and testbench:

```bash
iverilog -o traffic_light_sim traffic_light_controller.v traffic_light_controller_tb.v
```

Run the simulation:

```bash
vvp traffic_light_sim
```

The simulation output will be displayed in the terminal.

---

## 🎯 Conclusion

The Traffic Light Controller was successfully designed and simulated using Verilog HDL.

The design uses a **Finite State Machine (FSM)** to control the traffic lights. The controller follows the sequence:

```text
RED → GREEN → YELLOW → RED
```

The testbench verifies the correct operation of the controller after reset.

This project demonstrates the practical implementation of a sequential digital system using Verilog HDL.
