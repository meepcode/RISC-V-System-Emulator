# RISC-V System Emulator

This is a RISC-V CPU emulator written in Rust, a project that I am doing to learn about system design. The long-term plan for this emulator is that this would be the back-end daemon (like QEMU), and the front-end would connect to this daemon.

The long term goal for this project is that I am able to build an OS and programming language(s) on top so I can learn these designs. I chose RISC-V because it both is a RISC architecture so that I don't have to implement as complex an architecture as ARM or x86_64, but at the same time, there is a mature tooling ecosystem around it to test and compile code for it. As much as I would like to write an OS in my own programming language, it would be too difficult to write all the tooling for that.