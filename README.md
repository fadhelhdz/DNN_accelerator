# Fixed-Point Systolic Array

A Verilog prototype of a 3×3 systolic array for dot-product accumulation. Nine multiply-accumulate (MAC) cells pass activations to the right and partial sums down. Each cell has a dedicated weight input, and the bottom row exposes the three accumulated outputs.

## Read the RTL

- [Array top level](DNN_accelerator.srcs/sources_1/new/systolic_array_DNN.v) wires the nine MAC cells and exposes the bottom-row outputs.
- [MAC cell](DNN_accelerator.srcs/sources_1/new/mac_unit.v) registers the activation and weight, multiplies them, then adds the incoming partial sum and registers the result.
- [Fixed-point multiplier](DNN_accelerator.srcs/sources_1/new/multiplier_16bit.v) multiplies signed 16-bit values and takes bits `[30:15]` from the 32-bit product.

The datapath uses 15 fractional bits. The product is truncated and the 16-bit accumulator wraps on overflow. Reset is synchronous and active low. The top row starts from zero, and the top-level `acc*_in` ports are currently unused.

## Run the Array Simulation

With Icarus Verilog installed, run these commands from the repository root in a shell such as Bash or Git Bash.

```bash
mkdir -p sim_out
iverilog -g2012 -s tb_systolic_array_DNN -o sim_out/array.vvp \
  DNN_accelerator.srcs/sources_1/new/*.v \
  DNN_accelerator.srcs/sim_1/new/tb_systolic_array_DNN.v
vvp sim_out/array.vvp
```

In WSL with Icarus Verilog 12.0, the [array testbench](DNN_accelerator.srcs/sim_1/new/tb_systolic_array_DNN.v) compiled and reached `$finish` at 180 ns. Icarus emitted six out-of-bounds warnings from the unselected branches of the boundary-cell connections. The testbench exercises the datapath with fixed stimulus and has no expected-output assertions.
