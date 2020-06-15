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
* Debugging is easier with logs.For information on how to log and debug refer [ns-3 logging manual](https://nsnam.org/docs/manual/html/logging.html),we used this log.
`log:NS_LOG="TcpScalable:TcpLinuxPrrRecovery=level_info:TcpSocketBase:TcpCongestionOps=level_info"`
this should be placed infront of ./waf command.
## Week 3 (May 20-26, 2020)
* Examined `tcp-scalable.cc` for slow start class,found it in `tcp-congestion-ops.cc`. Also searched for the class which made calls to congestion avoidance, ssthresh in `tcp-scalable.cc` and slow start in `tcp-congestion-ops.cc` and found out that the calls are from `tcp-scoket-base.cc`.
* In order to remove the timeout in ns-3 plot, increased Ack-timer to check whether graphs are overlapping or not, ACK-timer is present in NewAck function of `tcp-socket-base.cc`. Made the following change  
`m_rto = Max (m_rtt->GetEstimate () + Max (m_clockGranularity, m_rtt->GetVariation () * 4), m_minRto);`
to
`m_rto = Max (m_rtt->GetEstimate () + Max (m_clockGranularity, m_rtt->GetVariation () * 4), m_minRto)*100;`
and got the following graph.
![when we increased ack-timer](https://github.com/manvitha-t/TICN/blob/master/increase%20timoout.png)
* The graph seems to be deviated from linux plot, hence dropped the change.
* In `tcp-socket-base.cc` in ProcessAck function we changed the line 
`if(m_isFirstPartialAck)` 
to 
`if(m_isFirstPartialAck&&m_tcb->congState==TcpSocketState::CA_LOSS)`
This resulted in a graph as shown below.
![](https://github.com/manvitha-t/TICN/blob/master/CwndA_updated.png)
* On analyzing the logs it is found that sometimes 24 packets are sent in recovery non-stop. To restrict this behaviour, added condition in DoRecovery function of `tcp-linux-prr-recovery.cc` 
`if(sendCount>1024) sendCount=1024`
the resultant graph is as follows.
![](https://github.com/manvitha-t/TICN/blob/master/figure%203.png)
* On observing the previous graph cwnd is touching 0 after waiting for the ACK of the retransmitted packet. We thought this delay of the ACK packet is due to the packets being sent in prr-recovery, so we commemnted the lines in prr-recovery that update cwnd (tcb->m_cWnd = tcb->m_bytesInFlight + sendCount;). It resulted in cwnd reaching 4MSS instead of zero by the time we exited recovery.

## Week 4 (May 27-June 2, 2020)
* In order to reduce this time we updated the code in prr-recovery to send packets only upto the highest sequence number i.e, send lost packets and stop so that ACK packets have time to come fast(as per log info). There is no change in the graph, hence dropped the change.
* Further we have checked dupAck function in prr-recovery to know that there are two conditions to enter recovery phase in dupAck function of tcp-socket-base.cc. Therefore commented else-if ( else if (m_txBuffer->IsLost (m_highRxAckMark+tcb->segmentsize),becuase we thought first condition is sufficient,part of the code and resultant graph seems to be overlapped to greater extent,but we have done this without understanding its importance so we removed the change,later we came to know it is very important condition.
* In the resulted plot comparing linux and ns-3 plot there seems to be lot of time being spent in recovery by ns-3. On checking the log function it became obvious that on entering recovery phase we are not exiting till we get last sent packet in slow start phase.but we decided , On receing the ACK of the first retransmitted packet we get out of recovery,becuase by that time all lost packets are retransmitted and their is no special need to stay in recovery hence made this code change in EnterRecovery function of tcp-socket-base.cc.
m_recover =m_txBuffer->HeadSequence ();
* graph is not as expected but it gave a very important change to us, On observing the graph cwnd increase in linux is gradual whereas in ns-3 it is a direct jump after recovery, hence commented the line in the exit recovery function in TcpLinuxPrrRecovery
cwnd=getSsThresh(),here is the graph 
![](https://github.com/manvitha-t/TICN/blob/master/after_m_recover_change.jpeg)
*  we thought sack is not implemeted properly,so checked if sack is working properly and hence made the change m_sackEnabled=False in dupAck function and the resultant graph was worse therefore removed the change.


## Week 5 (June 3-10, 2020)
* On observing the log it is found that the algorithm is entering into recovery phase for already retransmitted packets ,hence added two lines in begining of DupAck function:
SequenceNumber32 m_recover1;
m_txBuffer->NextSeg (&m_recover1, false);
m_recover1 consists of seq number of packet that need to be transmitted next,and we added condition that only when m_recover1 is less than highest seq number that is transmitted then only we enter into recivery becuase we enter into recpvery for lost packet that means seq number of that packet must be less that highest transmitted seq,hence made the changes in dupAck;
 if((m_dupAckCount == m_retxThresh) && (m_highRxAckMark >= m_recover)&&m_recover1<m_tcb->m_highTxMark)
else if (m_txBuffer->IsLost (m_highRxAckMark)&&m_recover1<m_tcb->m_highTxMark)
In second else if condition we removed tcb->segmentsize() because that is not necessary,here is the graph
![](https://github.com/manvitha-t/TICN/blob/master/after_seq_change.jpeg)

* In the resultant grpah again linux curve is little bit higher than ns-3,we saw that ns-3 is purly deeling with bytes not the segments so it will increase more because of 0.875 factor ,  hence made the change sed_b+1 in ssthresh of tcp-scalable.cc uint32_t ssThresh = static_cast<uint32_t> (std::max (2.0, segCwnd *b+1));
graph 6
* still we need to work on overlapping congestion avoidance phase of the plot. 
* Observed the log and found that at a time 100 segments are being acknowledged,but we entered congestionavoidance phase for every acknowledgement  hence put the condition segmentsAcked=1 in tcp-socket-base.cc in processAck function 
 uint32_t segsAcked  = bytesAcked / m_tcb->m_segmentSize; chnages to segsAcked=1 ,little positive change has been observed

* Also in ssThresh function i have changed segcwnd = getCwndInSegments since it is an inbuilt funciton we need not use bytesInFlight/segmentSize.graph is overlaped.


*final graph


