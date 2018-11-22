# Meeting Time and Location

10 am to 11:30 am PDT (GMT - 8), Barefoot Networks, 4750 Patrick Henry Dr, Santa Clara, CA 95054

# Attendees

Barefoot Networks: Jeongkeun Lee, Mickey Spiegel, Roberto Mari  
Cisco Systems: Ramesh Sivakolundu, Mario Baldi, Andy Fingerhut  
Ixia: Chris Sommers  
Surfnet: Ronald Vanderpol  
Università della Svizzera italiana: Robert Soule  
VMware: Mukesh Hira  

# [In-network consensus for Non-volatile Memory](https://github.com/p4lang/p4-applications/blob/master/meeting_slides/2018_11_15_ABD_Consensus.pdf)
Robert Soule gave an excellent presentation on his team's work on an in-network implementation of ABD consensus protocol, adapted for use with Storage Class Memory. Robert's slide deck for this presentation is available [here](https://github.com/p4lang/p4-applications/blob/master/meeting_slides/2018_11_15_ABD_Consensus.pdf)

# [Egress Buffer Occupancy](https://github.com/p4lang/p4-applications/pull/55)
In the context of this pull-request, the working group also looked at the requirement of reporting queue and buffer thresholds. It was decided to use a single instruction bit for reporting both egress buffer occupancy and egress buffer threshold. Similarly, the meaning of egress queue occupancy instruction bit would be expanded to collect both queue occupancy and queue threshold. Each switch would communicate out-of-band with the monitoring engine to define the exact semantics of information reported, the telemetry YANG model would address this. Ramesh will modify the specification and YANG model accordingly.

# [Sink Indication Field](https://github.com/p4lang/p4-applications/pull/57)
It was decided that this would be incorporated as a domain-specific extension. Hence, the edits for this use-case would be combined with the edits for domain specific extensions and version 2 of the INT specifications will incorporate these edits.

# [INT using IPv6 Extension Header](https://github.com/p4lang/p4-applications/pull/56)
Support for INT using IPv6 Extension Header is also deferred to version 2 of the INT specifications, pending resolution of open questions such as - can an INT source device that is not the IPv6 source insert hop-by-hop IPv6 extension header, or would it need to encapsulate the packet in another IPv6 header to satisfy the IPv6 requirement that only the traffic source can insert such an extension header.

  
# Next Steps  
Next meeting would be held in two weeks on Thursday, November 29, 2018 at the same time 10 to 11:30 am Pacific Time