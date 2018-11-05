### Week 1: 25th October 2018 - 5th November 2018
- Reading about [TCP Reno](https://intronetworks.cs.luc.edu/current/html/reno.html). 
- Paper reading of TCP Westwood: Bandwidth Estimation for Enhanced Transport over Wireless Links.
- Understanding how the TCP Westwood code works in linux and ns3. 

### Week 1: 27 October 2018 - 29 October 2018
- Installed ns3 and DCE.

### Week 2: 30 October 2018 - 09 November 2018
- Ran the dumbbell topology in TCP Westwood on linux and ns3 stack.
- We obtained the graph(congestion window and queue size) for both the stacks.<br>
#### Detailed work:-<br>
- We made some changes in the dumbbell topology for the TCP westwood for both linux and ns3 stack.We got the individual graph for both ns3 and linux stack.<br>
- We obtained the congestion window graph for all the five nodes of the dumbbell topology.<br>
- We also obtained the queue size graph(Number of packets in a queue at time t1,t2 seconds) for the first router where all the send requests are coming from the nodes of our topology.<br>
- Now for comparing congestion window graph for all the five sender nodes  simultaneously(for linux ans ns3) we made changes in .plotme file and merge both the graphs and displayed it using gnuplot.<br>
#### Results we got:-<br>
- The graphs we got for linux and ns3 were somewhat similar but not totally.
#### Work to be done this week:-<br>
- Currently we are understanding the tcp westwood code for both linux and ns3.<br>
- We are finding out the parameters which are affecting the congestion graphs in both ns3 and linux.<br>




