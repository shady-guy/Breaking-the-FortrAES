# Breaking the FortrAES

AES-128 encryption engine in Verilog, plus a simulated side-channel attack that recovers its secret key.

## About

AES is mathematically unbreakable, but real hardware leaks information through its power use and timing. This project shows that in practice:

1. **Design** an iterative AES-128 core (one round per clock cycle) in Verilog and verify it against NIST test vectors.
2. **Instrument** it with digital "leakage" proxies: a cycle counter for timing and a Hamming-distance counter that stands in for power.
3. **Collect** traces: the FPGA streams plaintext, ciphertext, cycle count and per-round leakage to a PC over UART.
4. **Attack** it: a vectorized Python pipeline runs Correlation Power Analysis (CPA) on the traces to recover the 128-bit key.

The end result is a self-contained teaching and research platform showing that functionally correct RTL can still be broken without countermeasures.

Target FPGA: Xilinx 7-series (Artix-7).

## Repo structure

```
.
├── rtl/                 # synthesizable Verilog
│   ├── aes_sbox.v
│   ├── aes_sub_bytes.v
│   ├── aes_shift_rows.v
│   ├── aes_mix_columns.v
│   ├── aes_key_expand.v
│   ├── aes_round.v
│   └── aes_core.v
├── tb/                  # self-checking testbenches (tb_<module>.v)
├── vectors/             # .hex test vectors used by the testbenches
├── scripts/
│   ├── aes_ref.py       # Python reference model of AES-128
│   └── gen_vectors.py   # generates vectors/*.hex
└── README.md
```

## Setup

**Requirements**

- [Icarus Verilog](https://steveicarus.github.io/iverilog/) (or Vivado xsim) for simulation
- Python 3.8+ with `numpy` and `pycryptodome`
- Vivado, for synthesis and FPGA deployment

**Install**

```bash
git clone <repo-url>
cd <repo-name>
pip install numpy pycryptodome
```

## Running the simulations

Run all commands from the repo root so the testbenches can find `vectors/`.

```bash
# generate test vectors
python scripts/gen_vectors.py

# run a single module testbench
iverilog -g2001 -o sim rtl/aes_sbox.v tb/tb_aes_sbox.v
vvp sim

# run the full AES core testbench
iverilog -g2001 -o sim rtl/*.v tb/tb_aes_core.v
vvp sim
```

Each testbench ends with `PASS` or `FAIL (n errors)`.

## References

- FIPS-197: Advanced Encryption Standard
- NIST SP 800-38A: block cipher modes (ECB test vectors)
- [SCA on AES-128 designed on FPGA (IEEE)](https://ieeexplore.ieee.org/document/11291187)
- [Reference AES in Verilog](https://github.com/michaelehab/AES-Verilog)
- [CPA paper (ACNS 2017)](https://orbilu.uni.lu/bitstream/10993/31797/1/ACNS2017.pdf)
- [cryptolu/aes-cpa](https://github.com/cryptolu/aes-cpa)
