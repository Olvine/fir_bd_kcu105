# Architecture: FIR Filter Block Design on the KCU105

## Block design `fir_bd`

```
SYSCLK_125 -> Clocking Wizard -> Processor System Reset
JTAG to AXI Master -> SmartConnect -> fir_axis (AXI4-Lite registers)
axis_source -> fir_axis -> axis_sink
VIO:        amplitude select -> axis_source ; last sample, sample count <- axis_sink
System ILA: interface-level capture of the AXI4-Stream links
```

## Register map (`fir_axis`, AXI4-Lite through the JTAG to AXI Master)

| Offset | Name | Description |
|---|---|---|
| 0x00 | CTRL | bit 0 enable (disabled after configuration) |
| 0x04 | STATUS | bit 0 output saturated |
| 0x08 | ID | `0x46495208` ("FIR", 8 taps) |
| 0x10-0x2C | COEF0-COEF7 | signed 16-bit coefficients, default `0x1000` (1/8) |

Example from the Hardware Manager Tcl console:

```tcl
create_hw_axi_txn -force wr [get_hw_axis hw_axi_1] -address 00000000 -data 00000001 -type write
run_hw_axi [get_hw_axi_txns wr]
```
