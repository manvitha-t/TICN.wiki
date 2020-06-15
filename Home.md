# This is a wiki for assignment in CS738
## Weekly Progress
## week 1 (May 6-12, 2020)
* Docker installation and Setup.
* Learnt working with docker, generated graphs of TCP Newreno both in linux and ns3.
## week 2 (May 13-19, 2020)
* Read about TCP Scalable
* setting up github repository and added necessary files to reproduce the work done so far.
## week 3 (May 20-26, 2020)
* cloned ns-3-dev repository from [here](https://gitlab.com/apoorvabhargava/ns-3-dev.git)
* For information on how to log and debug refer [ns3 logging manual](https://nsnam.org/docs/manual/html/logging.html)
* generated graphs of TCP Scalable in linux and ns3
![graph before making any changes in code](https://github.com/manvitha-t/TICN/blob/master/CwndA_old.png)
* We looked into TCP Scalable code to know that there is no slow start class. We later found it in tcp-congestion-ops.cc. We searched for the class which made calls to congestion avoidance, ssthresh in tcp-scalable.cc and slow start in tcp-congestion-ops.cc and found out that the calls are coming from tcp-scoket-base.cc.
* We analyzed logs for tcp-socket-base.cc and came to know that there is a timeout. We looked into tcp-socket-base.cc to see where ACK-timer is being set. We increased Ack-timer=Ack-timer*100 and got the following graph.
graph...
* In tcp-socket-base.cc in ProcessAck function we changed the line 
if(m_isFirstPartialAck) 
to 
if(m_isFirstPartialAck&&m_tcb->congState==TcpSocketState::CA_LOSS). 
This resulted in a graph close to the graph shown above. So we dropped the change Ack-timer=Ack-timer*100.
* On observing the previous graph cwnd is touching 0 after waiting for the ACK of the retransmitted packet. We thought this delay of the ACK packet is due to the packets being sent in prr-recovery, so we commemnted the lines in prr-recovery that update cwnd. It resulted in cwnd reaching 4MSS instead of zero.


## week 4 (May 27-June 2, 2020)
* Still it is time taking to receive the ACK of retransmitted packet. In order to reduce this time we updated the code in prr-recovery to send packets only upto the highest sequence number i.e, send lost packets and stop so that ACK packets have time to come fast. There is no change in the graph, hence dropped the change.
* Further we have checked dupAck function in prr-recovery to know that there are two conditions to enter recovery phase. Therefore commented else-if part of the code and resultant graph seems to be overlapped to greater extent.
* In the resulted plot comparing linux and ns-3 plot there seems to be lot of time being spent in recovery by ns-3. On checking the log function it became obvious that on entering recovery phase we are not exiting till we get last sent packet. On receing the ACK of the retransmitted packet we get out of recovery, hence made this code change.
m_recover....
*  Also checked if sack is working properly and hence made the change m_sackEnabled=False in dupAck function and the resultant graph was worse therefore removed the change.
*On observing the graph cwnd increase in linux is gradual whereas in ns-3 it is a direct jump after recovery, hence commented the line in the exit recovery function
cwnd=getSsThresh() 
* Also added m_recover=TxBUffer->HeadSeq() and resultant graph seems to be more overlapped.

## week 5 (June 3-10, 2020)
* On observing the log it is found that the algorithm is entering into recovery pahse for already retransmitted packets also hence made these changes:
seqnum m_recover1.... 
resultant graph...
* In the resultant grpah again linux curve is little bit higher than ns-3, hence made the change sed_b+1 in ssthresh of tcp-scalable.cc
graph 6
* Also in ssThresh function i have changed segcwnd = getCwndInSegments since it is an inbuilt funciton we need not use bytesInFlight/segmentSize.
* still we need to work on overlapping congestion avoidance phase of the plot. 
* Observed the log and found that at a time 100 segments are being acknowledged, hence put the condition segmentsAcked=1 in tcp-scalble.cc because we entered congestionavoidance phase for every acknowledgement and hence the resultant graph overlapped.





