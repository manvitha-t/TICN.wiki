# This is a wiki for assignment in CS738
## Weekly Progress
## Week 1 (March 9-15, 2020)
* Docker installation and Setup.
* Learnt working with docker, generated graphs of TCP Newreno both in linux and ns-3.
* Read about TCP Scalable.
## Week 2 (May 13-19, 2020)
* Setting up github repository and added necessary files to reproduce the work done so far.
* Cloned ns-3-dev repository from [here](https://gitlab.com/apoorvabhargava/ns-3-dev.git).
* Generated graphs of TCP Scalable in linux and ns-3.
![graph before making any changes in code](https://github.com/manvitha-t/TICN/blob/master/CwndA_old.png)
* Debugging is easier with logs.For information on how to log and debug refer [ns-3 logging manual](https://www.nsnam.org/docs/manual/html/logging.html),we used the following log.
`log:NS_LOG="TcpScalable:TcpLinuxPrrRecovery=level_info:TcpSocketBase:TcpCongestionOps=level_info"`
this should be placed infront of ./waf command.
## Week 3 (May 20-26, 2020)
* Examined `tcp-scalable.cc` for slow start class,found it in `tcp-congestion-ops.cc`. Also searched for the class which made calls to congestion avoidance, ssthresh in `tcp-scalable.cc` and slow start in `tcp-congestion-ops.cc` and found out that the calls are from `tcp-scoket-base.cc`.
> * Changed AI factor from 50 to 100 in `tcp-scalable.cc`.
* In order to remove the timeout in ns-3 plot, increased Ack-timer to check whether graphs are overlapping or not, ACK-timer is present in NewAck function of `tcp-socket-base.cc`. Made the following change  
`m_rto = Max (m_rtt->GetEstimate () + Max (m_clockGranularity, m_rtt->GetVariation () * 4), m_minRto);`
to
`m_rto = Max (m_rtt->GetEstimate () + Max (m_clockGranularity, m_rtt->GetVariation () * 4), m_minRto)*100;`
and got the following graph.
![when we increased ack-timer](https://github.com/manvitha-t/TICN/blob/master/increase%20timoout.png)
* The graph seems to be deviated from linux plot, hence dropped the change.
> * In `tcp-socket-base.cc` in ProcessAck function we changed the line `if(m_isFirstPartialAck)` to `if(m_isFirstPartialAck&&m_tcb->m_congState==TcpSocketState::CA_LOSS)`This resulted in a graph as shown below.


![](https://github.com/manvitha-t/TICN/blob/master/CwndA_updated.png)
* On analyzing the logs it is found that sometimes 24 packets are sent in recovery non-stop. To restrict this behaviour, added condition in DoRecovery function of `tcp-linux-prr-recovery.cc` 
`if(sendCount>1024) sendCount=1024`
the resultant graph is as follows.
![](https://github.com/manvitha-t/TICN/blob/master/sendcount.jpg)
* We came to conclusion that lot of time is being spent in recovery phase after we commented the updation of cwnd in `tcp-linux-prr-recovery.cc`. The line commented is `tcb->m_cWnd = tcb->m_bytesInFlight + sendCount;`
 and observed in the graph that, by the time we get out of recovery cwnd is decresed to 4 MSS.

## Week 4 (May 27-June 2, 2020)
* In order to reduce this time we updated the code in prr-recovery to send packets only upto the highest sequence number i.e, send lost packets and stop so that ACK packets can reach fast (as per log info).There is no change in the graph, hence dropped the change.
* Checked dupAck function in `tcp-linux-prr-recovery.cc` to know that there are two conditions to enter recovery phase in dupAck function of `tcp-socket-base.cc`. Therefore commented else-if part( `else if (m_txBuffer->IsLost (m_highRxAckMark+tcb->segmentsize)`, and resultant graph seems to be overlapped to greater extent, but later understanding its importance dropped the change.
> * In the resulted plot comparing linux and ns-3 plot there seems to be lot of time being spent in recovery by ns-3. On checking the log function it became obvious that on entering recovery phase we are not exiting till we get last sent packet. On receing the ACK of the retransmitted packet we get out of recovery, hence made this code change in EnterRecovery function of `tcp-socket-base.cc`.
>`m_recover = m_tcb->m_highTxMark;` to `m_recover =m_txBuffer->HeadSequence ();`
* We dropped the change which is made in week 3, 6th point as it doesnt effect anything in the resultant graph.
> * On observing the graph, cwnd increase in linux is gradual whereas in ns-3 it is a direct jump after recovery, hence commented the following lines in the exit recovery function in `tcp-linux-prr-recovery.cc`.
` tcb->m_cWnd = tcb->m_ssThresh.Get ();
  tcb->m_cWndInfl = tcb->m_cWnd;`
The resulting graph is as follows. 

![](https://github.com/manvitha-t/TICN/blob/master/cwnd4-1.jpg)
*  We thought sack is not implemeted properly,so checked if sack is working properly and hence made the change `m_sackEnabled=False` in dupAck function in `tcp-linux-prr-recovery.cc` and the resultant graph was worse therefore removed the change.

## Week 5 (June 3-10, 2020)
> * On observing the log it is found that the algorithm is entering into recovery phase for already retransmitted packets ,hence added two lines in begining of dupAck function in `tcp-socket-base.cc`:
`SequenceNumber32 m_recover1;`
`m_txBuffer->NextSeg (&m_recover1, false);`
* On observing the log it is found that the algorithm is entering into recovery phase for already retransmitted packets, hence made the changes in dupAck
` if((m_dupAckCount == m_retxThresh) && (m_highRxAckMark >= m_recover)&&m_recover1<m_tcb->m_highTxMark)`
`else if (m_txBuffer->IsLost (m_highRxAckMark)&&m_recover1<m_tcb->m_highTxMark)`
In second else if condition of dupAck we removed tcb->segmentsize() because that is not necessary, the graph is as follows.
![](https://github.com/manvitha-t/TICN/blob/master/CwndA5-1.png)
* Still we need to work on overlapping congestion avoidance phase of the plot. 
> * Observed the log and found that at a time 100 segments are being acknowledged,but we enter congestion avoidance phase for every acknowledgement, hence put the condition `segmentsAcked=1` in  CongestionAvoidance function of `tcp-scalable.cc`, this is done because we are not using delayed ack and get ack for every packet, but if we are using delayed ack we need to change the value,this value can also be properly updated in `tcp-socket-base.cc`.


![](https://github.com/manvitha-t/TICN/blob/master/CwndA5-2.png)
> * In the resultant graph again linux curve is little bit higher than ns-3, ns-3 is purely dealing with bytes not segments so it will increase more because of 0.875 factor , hence made the change in ssthresh of `tcp-scalable.cc` `uint32_t ssThresh = static_cast<uint32_t> (std::max (2.0, segCwnd *b+1));`


> * In ssThresh function of `tcp-scalable.cc`, changed `segCwnd=bytesInFlight/segmentSize` to `segCwnd = getCwndInSegments()` since it is an inbuilt funciton we need not use bytesInFlight/segmentSize.
* The obtained final grpaph is as follows
![final graph 30](https://github.com/manvitha-t/TICN/blob/master/final%20for%2030.png)
![final graph 50](https://github.com/manvitha-t/TICN/blob/master/final_50.png)




