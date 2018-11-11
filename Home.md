### Week 1: 25th October 2018 - 5th November 2018
- Reading about [TCP Reno](https://intronetworks.cs.luc.edu/current/html/reno.html). 
- Paper reading of TCP Westwood: Bandwidth Estimation for Enhanced Transport over Wireless Links.
- Understanding how the TCP Westwood code works in linux and ns3. 

### Week 1: 27 October 2018 - 29 October 2018
- Installed ns3 and DCE.

### Week 2: 30 October 2018 - 08 November 2018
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

### Week 2: 9 November 2018 - 12 November 2018
- We tried to plot a graph by changing the value of alpha in NS3 to 0.875 as linux code uses 0.875 as it's alpha value. We got no change in the graph for the topology in ns3. But when we changed the alpha of linux from 0.875 to 0.9 there we got change in the graph for the topology in linux.
- Discussion on paper, We found out that alpha (which is time varying coefficient at a particular tk) is hardcoded in both NS3 and LINUX. But from research paper we concluded that alpha should change dynamically i.e. it should be dependent on delta t. There is a lot of confusion on that.
- Changed value of alpha in linux to 0.9 and build the gfc-dumbell to see changes in graph as ns3 implementation has alpha value set to 0.875 got no difference in graph for 20sec. 
-------------------------- GRPAHS
- Changed value of alpha in ns3 to 0.9 and build the gfc-dumbell to see changes in graph as ns3 implementation has alpha value set to 0.9 got no difference in graph for 20sec. 
-------------------------- GRPAHS
- Changed value of alpha in ns3 to 0.9 and build the gfc-dumbell to see changes in graph as ns3 implementation has alpha value set to 0.875 got some kind of similar pattern in both graphs. 
-------------------------- GRPAHS
 

***
