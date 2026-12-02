# Seven-Segment Display Driver Using Verilog HDL – FPGA Implementation

## EXP NO: 2.B – SEVEN-SEGMENT DISPLAY IMPLEMENTATION IN SPARTAN-7 FPGA

### AIM

To design and simulate a Verilog HDL seven-segment display driver that converts a 4-bit binary input into the corresponding digits 0–9.

### APPARATUS REQUIRED

- Vivado 2023.1
- Spartan-7 FPGA

---

### PROCEDURE

**1. Launch Vivado 2023.1**
- Open Vivado 2023.1 and create a new project.
- Select RTL Project and enable **Do not specify sources at this time**.

**2. Create Verilog Design File**
- Create a new Verilog design file.
- Enter the Verilog code for the Seven-Segment Display.
- The code should convert a 4-bit input into the corresponding seven-segment output.

**3. Create Constraint File**
- Create a new XDC constraint file.
- Assign the FPGA pins for input switches, output segments, and the common anode/cathode according to the Real Digital Boolean Board (XC7S50CSGA324-1) pin mapping.

**4. Synthesize the Design**
- Click on Run Synthesis to check for design correctness.
- Ensure there are no syntax or mapping errors.

**5. Implement the Design**
- After successful synthesis, click on Run Implementation.
- Verify timing and pin placement in the implementation summary.

**6. Generate Bitstream**
- Click Generate Bitstream to create the programming file.
- Wait for the process to complete.

**7. Program the FPGA**
- Connect the Boolean Board to your PC.
- Open Hardware Manager.
- Click Open Target → Auto Connect.
- Program the device with the generated bitstream.

**8. Observe the Output**
- Use the 4-bit DIP switches to provide binary inputs.
- Observe the Seven-Segment Display showing the corresponding digits 0–9.

---

## VERILOG CODE FOR SEVEN-SEGMENT DISPLAY

```verilog
`timescale 1ns / 1ps

module bcd_to_7segment (
    input  wire [3:0] bcd,
    output reg  [6:0] seg,
    output reg  [3:0] an
);

    always @(*) begin

        // Enable first seven-segment digit
        // Anodes are active-low
        an = 4'b1110;

        // 7-segment encoding
        // seg = {a,b,c,d,e,f,g}
        // Active-low: 0 = ON, 1 = OFF

        case (bcd)

            4'b0000: seg = 7'b1000000; // 0
            4'b0001: seg = 7'b1111001; // 1
            4'b0010: seg = 7'b0100100; // 2
            4'b0011: seg = 7'b0110000; // 3
            4'b0100: seg = 7'b0011001; // 4
            4'b0101: seg = 7'b0010010; // 5
            4'b0110: seg = 7'b0000010; // 6
            4'b0111: seg = 7'b1111000; // 7
            4'b1000: seg = 7'b0000000; // 8
            4'b1001: seg = 7'b0010000; // 9

            default: seg = 7'b1111111; // Blank

        endcase

    end

endmodule
```

---

## TESTBENCH FOR SEVEN-SEGMENT DISPLAY

```verilog
`timescale 1ns / 1ps

module bcd_to_7segment_tb;

    // Inputs
    reg [3:0] bcd;

    // Outputs
    wire [6:0] seg;
    wire [3:0] an;

    // Instantiate DUT
    bcd_to_7segment uut (
        .bcd(bcd),
        .seg(seg),
        .an(an)
    );

    initial begin

        // Test 0
        bcd = 4'b0000;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 1
        bcd = 4'b0001;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 2
        bcd = 4'b0010;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 3
        bcd = 4'b0011;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 4
        bcd = 4'b0100;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 5
        bcd = 4'b0101;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 6
        bcd = 4'b0110;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 7
        bcd = 4'b0111;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 8
        bcd = 4'b1000;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Test 9
        bcd = 4'b1001;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Invalid BCD: A
        bcd = 4'b1010;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        // Invalid BCD: F
        bcd = 4'b1111;
        #10;
        $display("BCD = %b | SEG = %b | AN = %b", bcd, seg, an);

        $display("Simulation completed!");

        #10;
        $finish;

    end

endmodule
```

---

## CONSTRAINT FILE FOR SEVEN-SEGMENT DISPLAY (`.xdc`)

```tcl
## DIP SWITCHES (SW0-SW3 for BCD input)

set_property -dict {PACKAGE_PIN V2 IOSTANDARD LVCMOS33} [get_ports {bcd[0]}]
set_property -dict {PACKAGE_PIN U2 IOSTANDARD LVCMOS33} [get_ports {bcd[1]}]
set_property -dict {PACKAGE_PIN U1 IOSTANDARD LVCMOS33} [get_ports {bcd[2]}]
set_property -dict {PACKAGE_PIN T2 IOSTANDARD LVCMOS33} [get_ports {bcd[3]}]


## 7-SEGMENT DISPLAY
## seg = {a,b,c,d,e,f,g}
## Active-low: 0 = ON, 1 = OFF

set_property -dict {PACKAGE_PIN D7 IOSTANDARD LVCMOS33} [get_ports {seg[0]}]
set_property -dict {PACKAGE_PIN C5 IOSTANDARD LVCMOS33} [get_ports {seg[1]}]
set_property -dict {PACKAGE_PIN A5 IOSTANDARD LVCMOS33} [get_ports {seg[2]}]
set_property -dict {PACKAGE_PIN B7 IOSTANDARD LVCMOS33} [get_ports {seg[3]}]
set_property -dict {PACKAGE_PIN A7 IOSTANDARD LVCMOS33} [get_ports {seg[4]}]
set_property -dict {PACKAGE_PIN D6 IOSTANDARD LVCMOS33} [get_ports {seg[5]}]
set_property -dict {PACKAGE_PIN B5 IOSTANDARD LVCMOS33} [get_ports {seg[6]}]


## ANODE CONTROL
## Active-low

set_property -dict {PACKAGE_PIN D5 IOSTANDARD LVCMOS33} [get_ports {an[0]}]
set_property -dict {PACKAGE_PIN C4 IOSTANDARD LVCMOS33} [get_ports {an[1]}]
set_property -dict {PACKAGE_PIN C7 IOSTANDARD LVCMOS33} [get_ports {an[2]}]
set_property -dict {PACKAGE_PIN A8 IOSTANDARD LVCMOS33} [get_ports {an[3]}]
```

---

## FPGA IMPLEMENTATION OUTPUT

<img width="1920" height="1080" alt="FPGA Implementation Output" src="https://github.com/user-attachments/assets/92c3e7da-e005-4f3d-a111-d0c7967808ba" />

![Seven-Segment Display FPGA Implementation](https://github.com/user-attachments/assets/ab6f47d0-6476-4598-903c-38449c1b40f8)

---

## CONCLUSION

In this experiment, a seven-segment display driver was successfully implemented using Verilog HDL on the Spartan-7 FPGA.

The experiment demonstrates the practical application of Verilog HDL in designing and controlling digital hardware components, highlighting its importance in developing reliable and efficient digital systems.
