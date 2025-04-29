TEC Serial Board - Ben Grimmett (4 Mar 2020)
![image](https://github.com/user-attachments/assets/55a8e4e7-a1e3-4db0-9885-7ea31b3f6e2b)
The things you find under the bench...

r/TEC1 - TEC Serial Board - Ben Grimmett (4 Mar 2020)

Upvote
2

Downvote

2
Go to comments

Share
Share
Join the conversation
Sort by:

Best

Search Comments
Expand comment search
Comments Section
Mark_Jelic
OP
•
2y ago
(Ben Grimmett - 5 Mar 2020)

Perhaps this could make programmable logic a little less mysterious and maybe encourage discussion and integration into the TEC.

In the pic is the code to make two 8bit registers and read and write to them depending on the address.

Let me know if you'd like an assembled board. The software is all free, a programmer is under $10 from eBay.

This small CPLD can easily manage i2c or spi comms, or rs232. You could drive a serial graphics or chr lcd, temp sensors, make a sound card, configurable clock for the z80, interrupt timebase etc. The options are truly endless.

You can program these chips via a drag and drop schematic screen, linking 74 series logic with wires using your mouse.

Or you can code in vhdl or verilog for a more optimised tailored solution for your project.
Happy to make a thread with code examples to get you started.
![image](https://github.com/user-attachments/assets/932755f5-f963-4f1f-9768-1a7ffba23996)

Comment Image

Upvote
1

Downvote

Reply
reply

Share
Share

Mark_Jelic
OP
•
2y ago
Ben Grimmett (5 Mar 2020)

Edit: Due to discussions in this thread and others, the following changes have been made:

- Interrupt signal on pad "PortA"- TX/RX is now "PortB"- Status/config is now "PortC"- Config(0)=Speed (0=9600, 1=115kbps)- Config(1)=Interrupt (0=Disable, 1=enable)- Status(0)=TXBusy (0=Busy, 1=ready)- Status(1)=RXrec (0=empty, 1=new data arrived)- Cold Start default is 9600bps/Int disabled.- You can tie PortB/C to any spare IO port you choose.

It's finished!115200bps serial port for the TEC. Fits into the exp socket and requires no soldering.Enough logic spare to generate a custom clock for the z80 too, or interrupts when a byte arrives.

Edit: Changed a little bit here.- $1000 is the tx buffer - Auto send on write,- $1001 is the rx buffer - Reading Clears RX Full flag- $1002 is the status buffer, TX empty, RX full.

If I get these made up in bulk, I could squeeze 128k of banked sram on this thing too...Who's up for a micro bootstrap coding competition?!?

![image](https://github.com/user-attachments/assets/39b60341-3a70-459e-a7fc-ea15482e3a3e)