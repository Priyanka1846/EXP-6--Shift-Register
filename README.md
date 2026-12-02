# EXP-6--Shift-Register
# Design and Verification of a 4-bit Serial-In Parallel-Out (SIPO) Shift Register
## Aim

To design and verify a 4-bit Serial-In Parallel-Out (SIPO) Shift Register using Verilog HDL, and to observe its behaviour using a testbench and VCD waveform.

## Theory / Synopsis

A shift register is a group of flip-flops connected in cascade, sharing a common clock, in which data is shifted from one flip-flop to the next on every active clock edge. In a Serial-In Parallel-Out (SIPO) shift register, one bit of data (sin) is fed in serially at every clock edge, and after several clock pulses the accumulated bits are available simultaneously at the parallel output Q[3:0].

Each clock pulse shifts the existing contents one position (here, left) and inserts the new serial input bit into the vacated (LSB) position. The bit that was in the most significant position is shifted out and discarded (or may be taken as the serial output, sout). An active-high asynchronous reset clears the register to all zeros.

## Functional Description
On every rising edge of clk:

if (rst) Q <= 4'b0000;

else Q <= {Q[2:0], sin};   // shift left, sin enters at LSB

Serial output: sout = Q[3]   (the bit about to be shifted out)

## Design / RTL Program
module shift_reg (
    input  wire       clk,   // clock
    input  wire       rst,   // asynchronous active-high reset
    input  wire       sin,   // serial input
    output wire       sout,  // serial output (MSB, about to shift out)
    output reg  [3:0] Q      // parallel output
);
    always @(posedge clk or posedge rst) begin
        if (rst)
            Q <= 4'b0000;
        else
            Q <= {Q[2:0], sin};   // shift left, sin enters at LSB
    end
     assign sout = Q[3];
endmodule
Testbench Program
module tb6;
    reg  clk, rst, sin;
    wire sout;
    wire [3:0] Q;
 
    // Instantiate the shift register
    shift_reg uut (
        .clk(clk),
        .rst(rst),
        .sin(sin),
        .sout(sout),
        .Q(Q)
    );
 
    // ---- Clock generation: 10 time-unit period ----
