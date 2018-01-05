# Meeting Time and Location

10 am to 11:30 am, Dell-EMC, 5450 Great America Parkway, Santa Clara, CA 95054
 
# Attendees 
 
* In-person: 
 
Barefoot Networks: Jeongkeun Lee, Mickey Spiegel    
VMware: Mukesh Hira    
Dell: Raja Jayakumar, Senthil Ganesan  
Cisco Systems: Rajesh Sharma 
Netronome: Bapi Vinnakota  
Alibaba: Jianwen Pi  
Postech: Jonghwan Hyun 

* Remote attendees:

   
Cisco Systems: Mario Baldi  
Mellanox: Alan Lo  
Xilinx: Gordon Brebner, Robert Halstead  
Netsia: Serkant  

# Slides

Slide deck from the meeting can be found [here](https://github.com/p4lang/p4-applications/blob/master/meeting_slides/2018_01_04.pdf)

# Discussion

Mickey Spiegel presented the telemetry report format draft specification. There was discussion on the following aspects

### Inclusion of Switch ID in top-level fixed header

The current specification has a sub-system hw_id field in the top-level report header, but switch ID is embedded in the drop header or switch local report header. It may be better to move the switch ID to the top-level fixed header.

### Unified Report Header

The report format specification currently defines three different fixed reports - a drop report, a switch local report and an inline packet report with INT metadata inside the packet. A next-protocol field is used to identify the stack of information in the report. Instead, there could be one report format with a bit mask identifying the information in the report, or a TLV format for the stack of information being reported.

### Coalescing reports

The current telemetry report specification reports state for a single packet in each report. Coalescing reports for multiple packets together in a report packet would help reduce the amount of report traffic to collectors. 

# Next Steps

*  
*  
* 
